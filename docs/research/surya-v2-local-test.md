# surya v2 本地實測記錄（Feature 1 表格驗證層選型）

測試日期：2026-08-18
環境：Mac mini M4、16GB RAM、macOS（Darwin 25.5.0）、無 CUDA
依據：`docs/research/watchlist/vlm-ocr-fallback.md` 的候選優先序，surya v2 為首選，本文為實機驗證結果。

## 結論

surya v2 通過三項門檻，建議定為 Feature 1 表格驗證層的驗證模型：

1. **Apple Silicon 可跑**：llama.cpp（Metal 後端）加 surya-ocr Python 套件，開箱即用
2. **記憶體**：llama-server 常駐 RSS 約 2.9GB，與現有 EasyOCR fallback（約 2.6GB）同量級
3. **品質**：在掃描版 ResNet benchmark 的全部 4 個 baseline 失敗點上都辨識正確；TSMC 中文財報實測 19 組關鍵數字的數值全數正確，繁體中文一般文字樣本與原文文字層逐字一致

已知弱點：頁首大字距的裝飾性標題（公司名、報表標題）會被誤讀或幻覺（見中文財報一節）。此弱點與表格數字驗證無關，但排除了把 surya 直接當替代引擎的想法，符合本輪「不更換主 OCR 引擎」的範圍設定。

## 安裝與環境

```bash
brew install llama.cpp          # build 10450
python3 -m venv ~/surya-env
source ~/surya-env/bin/activate
pip install surya-ocr pymupdf   # surya-ocr 0.22.1
```

模型權重（surya-ocr-2-gguf，0.65B）在首次推論時由 llama-server 自動從 HuggingFace 下載。surya 套件會自行 spawn 與管理 llama-server 程序，用完自動回收。

### 已知陷阱：guided decoding 與 brew 版 llama.cpp 不相容

`LayoutPredictor` 預設走 guided JSON decoding，llama-server（build 10450）把 JSON schema 轉 grammar 時報 `Failed to initialize samplers: failed to parse grammar`，版面偵測回傳 0 個區塊。關閉引導解碼即恢復正常：

```bash
export SURYA_GUIDED_LAYOUT=false
```

`RecognitionPredictor` 與 `TableRecPredictor` 不受影響。

## 效能實測（200dpi 渲染頁面，單一串流）

| 項目                                      | 耗時           |
| ----------------------------------------- | -------------- |
| 套件初始化（模型已下載）                  | 約 1 至 8 秒   |
| 全頁文字辨識（英文論文頁）                | 87 至 96 秒/頁 |
| 全頁文字辨識（中文法律文件頁）            | 31 秒/頁       |
| 版面偵測（LayoutPredictor）               | 約 13 秒/頁    |
| 表格結構辨識（TableRecPredictor，裁切區） | 1.5 至 3 秒/表 |
| 表格裁切區文字辨識（含 HTML 輸出）        | 2 至 15 秒/表  |
| llama-server 常駐記憶體                   | 2.9GB RSS      |

對 Feature 1 的含意：驗證層不需要走全頁辨識（90 秒級），只需版面偵測找表格 bbox（13 秒）加逐表裁切辨識（每表數秒）。

### 效能預估修正（2026-08-22 實跑修正）

上表推得的「單頁 15 至 30 秒」在表格稀疏的頁面成立，表格密集的財報附註頁完全不適用。實際完整驗證 TSMC 中文財報 61 頁（120 個表格區域）耗時約 2 小時 20 分，平均 2.3 分鐘一頁。原因是每個表格區域都要各跑一次裁切辨識，成本隨頁面表格數線性成長。

實務結論：互動場景用 `--pages` 限定關鍵報表頁（10 頁約 12 分鐘），整份文件驗證屬深夜批次等級，需背景執行。

## 品質實測

### 掃描版 ResNet（benchmark baseline 12/16 的 4 個失敗點）

baseline（opendataloader-pdf force-OCR 路徑）失敗的 4 項，surya 全數辨識正確：

| baseline 失敗點                        | surya 結果                  |
| -------------------------------------- | --------------------------- |
| 標題「4.2. CIFAR-10 and Analysis」遺失 | 正確辨識（第 8 頁）         |
| ResNet-101 列缺 21.75                  | 正確辨識（第 6 頁 Table 4） |
| ResNet-152 列缺 4.49                   | 正確辨識（第 7 頁 Table 5） |
| 標籤「ResNet (ILSVRC'15)」遺失         | 正確辨識                    |

另驗證 baseline 最具代表性的缺陷「3.57 被讀成 357（小數點丟失）」：surya 讀出 `3.57`，全文無 `357` 誤讀。

### 表格結構與 cell 文字

第 5 頁雙表測試，流程為 layout 找 bbox、裁切、RecognitionPredictor 輸出 HTML：

- 小表（3 列 3 欄，plain/ResNet 錯誤率）：HTML 表格結構正確，四個數值 27.94、27.88、28.54、25.03 全對（論文公開值）
- 架構表（9 列 7 欄）：結構正確，連 cell 內的卷積設定都以 LaTeX 矩陣（`<math>` 標籤）正確恢復
- `TableRecPredictor` 只回結構（row_id、col_id、bbox），cell 文字需由裁切區辨識取得；驗證層可直接用 RecognitionPredictor 的 HTML 表格輸出

### 繁體中文（一般文字）

以本機一份繁體中文法律文件（有完好文字層可對照）第 4 頁測試：surya 輸出與原文文字層逐字一致，並正確重排欄內斷行、標出粗體標題。

### TSMC 中文財報（零文字層報表頁，2026-08-18 補測）

源 PDF 自 IR 網站重新下載（直接 URL 與 sha256 已記入 ground truth）。新檔 61 頁，報表頁完全沒有文字層（整頁掃描圖），與 4 月版描述的「CID 字型亂碼文字層」不同，但同樣必須走視覺 OCR 路徑。

對第 4 至 9 頁（合併資產負債表、合併綜合損益表）跑全頁辨識（6 頁共 215 秒），對照中文 ground truth：

- **19 組關鍵數字的數值全部正確**（含千分位逗號還原後逐值比對），沒有任何小數點或位數錯誤
- 表格結構正確：欄位跨列合併（rowspan/colspan）、雙欄期間表頭都恢復
- 失敗 3 項全在文字層：兩個報表標題（頁首大字距排版被讀壞或跳過）、「資產總計」標籤（讀出「資 產 總 計」帶字間空格，屬比對正規化問題，非辨識錯誤）
- 頁首裝飾性文字有幻覺案例：公司名被讀成「台灣積體電腦交通信訊電訊公司」、日期後多出「(星期日)」、「現金流量表」讀成「現金流匯表」

對照組：baseline（opendataloader-pdf force-OCR）在同一份 ground truth 為 12/26。粗略換算到本次 21 項檢核（2 標題加 19 關鍵數字），surya 為 18/21，且所有失分都與數字無關。結論：surya 適合做表格數字驗證層，不適合直接當全文轉換引擎。

## 驗證層實跑結果（2026-08-22，`src/table-verify/verify_tables.py`）

同一份 TSMC 中文財報，比較「只驗報表頁」與「完整 61 頁」兩種覆蓋：

| 指標                       | 完整 61 頁 | 只驗第 1 至 10 頁 |
| -------------------------- | ---------- | ----------------- |
| surya 讀到的表格區域       | 120        | 8                 |
| surya 相異數字             | 2027       | 644               |
| 逐筆可疑數字               | 120        | 271               |
| 無法交叉驗證表格（表級）   | 1          | 49                |
| ground truth 68 個關鍵數值 | 68/68 確認 | 68/68 確認        |

三點結論：

1. **關鍵數字零漏報零誤報**：ground truth 的 68 個數值在轉換輸出與 surya 兩側都在場，達成 PRD 的驗收標準
2. **覆蓋率決定雜訊量**：部分驗證的 49 個表級標記幾乎都是「頁面沒讀到」的覆蓋缺口，全驗後縮到 1 個；逐筆可疑也從 271 降到 120（佔全部 3382 個表格數字的 3.5%），且集中在轉換已明顯損毀的碎片列
3. 報告因此需標註驗證範圍，避免把未驗證頁面誤讀為有問題（已實作）

掃描版 ResNet 的驗收案例（`357` 小數點丟失）也被正確標記，線索欄直接指出 surya 讀到 `3.57`。

## 授權注意

surya 模型權重為 openrail 授權：研究、個人使用免費，年營收或募資 500 萬美元以上的商用需另洽 datalab 授權。Revelio 目前定位為個人開源工具，落在免費範圍；若未來商業化需重新評估。llama.cpp（MIT）與 surya-ocr 套件本體（GPL 相容範圍見其 repo）不受此限。

## 後續

1. 解 PRD Feature 1 兩個待決問題（驗證範圍、驗收標準）後開始實作驗證層
2. deepseek-ocr.rs 與 Qwen2-VL-OCR-2B 不需實測，surya 在中英文表格數字上均已達標
3. 驗證層比對時需正規化 CJK 字間空格（「資 產 總 計」），避免標籤比對誤報
