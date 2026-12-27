# 變更日誌

本檔案記錄專案的所有重要變更。

格式基於 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)。

## [未發布]

### 變更

- 表格驗證報告會標明驗證了哪些頁，只驗證部分頁面時加上提醒；skill 依 61 頁財報的實測耗時，建議互動使用時以 `--pages` 限定頁面

## [0.6.1] - 2026-08

### 新增

- `benchmark/`：回歸套件，凍結 TSMC 2025 Q3 英文（26/27）、中文 CID 字型（12/26）、ResNet 雙欄（16/16）與其掃描等價版（12/16）ground truth
- `benchmark/run_suite.py`：以 sha256 核對 gitignored fixture PDF，分數低於凍結 baseline 視為回歸
- 選配表格數字驗證（`src/table-verify/verify_tables.py`，skill 步驟 B-3）：surya v2 在本機重讀表格區域並標記不一致，不自動修改
- `EASYOCR_UNLOAD_JOBDONE` 模式：每次辨識完成後立即卸載模型（預設關閉）

### 變更

- 閒置自動卸載改為預設啟用（`EASYOCR_UNLOAD_TIMEOUT` 預設值由 0/停用 改為 300 秒）；格式錯誤的值改為退回預設值，不再靜默停用
- 新增 in-flight 保護：辨識進行中不會卸載模型（先前殘留的閒置計時器可能在長任務中途觸發）
- `/revelio --ocr` 加 `.pdf` 改走 hybrid `--force-ocr`，不再把 PDF 丟給 EasyOCR
- hybrid server 綁定 `127.0.0.1`；skill 只在執行中的 process 旗標與需要的模式一致時才沿用
- 前置偵測把 `has_encoding_issues` 視為 force-OCR；PDF 路徑改由 `sys.argv` 傳入，不再插進 `python3 -c` 字串
- 影像解碼會套用 EXIF 方向，並把透明通道合成到白底再做 OCR
- benchmark 的關鍵數字改為完整 token 比對，不再用子字串
- `ocr_image_url` 拒絕私有／回環／link-local 位址與 HTTP 重新導向
- 空的 `EASYOCR_LANGUAGES` 退回 `ch_tra,en`
- 辨識進行中呼叫 `unload_ocr_models` 會在該次工作結束後卸載
- skill 路徑 A 以 `REVELIO_MCP_DIR` 找 MCP server 目錄（預設 `$HOME/revelio/src/mcp-server`）

### 修正

- 加引號的 `~/...` 圖片路徑與 `REVELIO_OUTPUT_DIR` 會展開，不再把字面 `~` 當成目錄名
- 本地讀圖套用與 URL 相同的 25 MB 上限
- base64 工具接受折行內容與 `data:*;base64,` data URL

### 安全性

- Pillow 最低版本提高到 `>=13.0.0`，lockfile 由 12.1.1 升到 13.0.0，納入上游對已知影像解碼漏洞的修正；不看 `uv.lock` 的安裝方式也受保護
- 升級 lockfile 中其他已有修正版的相依套件（urllib3、certifi、mcp 1.30.0、starlette 等）
- PyTorch 由 2.10.0 升到 2.13.0，torchvision 升到 0.28.0，修正 GHSA-rrmf-rvhw-rf47；比對用圖片的 OCR 輸出沒有改變。Linux 上 lockfile 內的 CUDA 函式庫由 12 換成 13
- 提高 `requests`（`>=2.33.0`）與 `mcp`（`>=1.30.0,<2`，因為 2.x 搬動了 `mcp.server.fastmcp`）的下限，並加入 uv constraints，避免重新鎖定時間接相依退回修正前的版本

## [0.6.0] - 2026-08

### 新增

- **PDF 前置偵測**（透過 [pdf-inspector](https://github.com/firecrawl/pdf-inspector)）— `/revelio` skill 在啟動 hybrid server 前先以毫秒級結構分析偵測掃描件與不可解碼的文字層（CID 字型缺 ToUnicode CMap、向量描邊文字），事先決定 `--force-ocr` 模式，取代原本的檔名猜測／試錯流程與 30–40 秒的 server 重啟成本 — 見 [ADR-004](docs/decisions/004-pdf-preflight-detection.md)

### 變更

- 啟發式 force-OCR 判斷（檔名猜測、輸出亂碼後重試）降級為 pdf-inspector 不可用時的後備方案

### 修正

- CI 的 ruff 釘選至 `uv.lock` 鎖定的版本 — 原本未釘版本會抓到 ruff 0.16.x，其新規則讓 CI 在沒有任何程式碼變更的情況下轉紅

## [0.5.0] - 2026-04

### 新增

- **PDF 處理**（透過 [opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf)）— 解析表格、標題與閱讀順序，掃描件／CID 字型 PDF 可啟用 hybrid OCR
- `unload_ocr_models` MCP 工具與 `EASYOCR_UNLOAD_TIMEOUT` 閒置自動卸載，釋放 EasyOCR/PyTorch 記憶體（~2.6 GB）— 見 [ADR-002](docs/decisions/002-memory-management-strategy.md)
- `EASYOCR_GPU` 環境變數控制 GPU/MPS 使用，MCP server 與獨立腳本共用（預設 CPU）
- 共用模組 `ocr_common.py`（語言/GPU 設定、影像驗證），由 `server.py` 與 `ocr_to_file.py` 共用
- [ADR-003](docs/decisions/003-pdf-processing-architecture.md) 記錄雙引擎 PDF 架構
- 單元測試、ruff 設定與 GitHub Actions CI 流程

### 變更

- **改名**：skill `/ocr-local` → `/revelio`，MCP server `easyocr` → `revelio`；server 改為就地引用自 `~/revelio/src/mcp-server/`（不再複製到 `~/.claude/`）
- PDF 處理改以 hybrid mode 為預設
- EasyOCR 改為首次使用時延遲載入，而非啟動時載入
- 將 `server.py` 中三個 OCR 工具重構為共用 helper

### 修復

- 強化 `ocr_image_url` 以防範 SSRF／過大下載（僅限 http/https，含大小上限）
- 更新文件（`architecture.md`、`setup.md`、各元件 README）以符合現行雙引擎設計與安裝路徑
- 修正 changelog／ADR 的年份（2025 → 2026）

## [0.4.1] - 2026-02-02

### 修復

- 修正 README 中 skill 安裝路徑（`src/skill` 而非 `skills/ocr-local`）
- 統一 Python 版本需求（>=3.11）於 pyproject.toml 與文件
- 更新文件中過時的 `~/.claude/ocr_results/` 路徑為 `~/revelio/ocr_results/`

### 新增

- LICENSE 授權檔案（MIT）
- CONTRIBUTING.md 貢獻指南
- `ocr_to_file.py` 錯誤處理：
  - 驗證圖片檔案存在
  - 處理 EasyOCR 初始化錯誤
  - 處理檔案寫入錯誤

### 變更

- 更新 pyproject.toml 中繼資料（名稱、版本、描述）
- 更新最低依賴版本（pillow、requests、numpy、mcp）

## [0.4.0] - 2026-02-02

### 新增

- 原始碼現已納入版本庫
  - `src/mcp-server/`：EasyOCR MCP Server 實作
  - `src/skill/`：Claude Code Skill 定義
- 各原始碼元件的 README 安裝說明
- 雙語文件（英文 + 繁體中文）
  - `README.md` / `README.zh-TW.md`
  - `CHANGELOG.md` / `CHANGELOG.zh-TW.md`

### 變更

- 更新專案結構文件

## [0.3.0] - 2026-02-02

### 變更

- OCR 結果改存至 `~/revelio/ocr_results/`（原為 `~/.claude/ocr_results/`）
- 輸出目錄可透過 `REVELIO_OUTPUT_DIR` 環境變數自訂
- 設定優先順序：CLI 參數 > 環境變數 > 預設值

### 新增

- 專案內新增 `ocr_results/` 目錄（含 `.gitkeep`）
- `.gitignore` 規則排除 OCR 結果檔案（可能包含敏感資料）

## [0.2.0] - 2026-02-02

### 新增

- `/ocr-local` Skill，提供隱私優先的 OCR 工作流程
  - 結果存至本地檔案，而非回傳給 Claude
  - 使用者必須明確同意，Claude 才會讀取內容
  - 位於 `~/.claude/skills/ocr-local/SKILL.md`

### 變更

- 確立雙模式架構：MCP（快速）vs Skill（隱私）

## [0.1.0] - 2026-02-02

### 新增

- 初始 EasyOCR MCP Server 設定
  - `ocr_image_file`：從本地檔案路徑辨識
  - `ocr_image_base64`：從 base64 編碼辨識
  - `ocr_image_url`：從 URL 辨識
- 支援繁體中文（`ch_tra`）+ 英文（`en`）
- 本地 Python 腳本 `ocr_to_file.py` 供獨立使用
- 結果目錄位於 `~/.claude/ocr_results/`

### 技術細節

- MCP Server 位置：`~/.claude/easyocr-mcp/`
- 使用 `uv` 管理 Python 依賴
- EasyOCR 在本機執行，不呼叫任何雲端 API

---

## 版本歷程摘要

| 版本  | 日期       | 重點                              |
| ----- | ---------- | --------------------------------- |
| 0.6.1 | 2026-08    | 回歸套件、表格驗證、OCR 硬化          |
| 0.6.0 | 2026-08    | PDF 前置偵測（pdf-inspector）       |
| 0.5.0 | 2026-04    | PDF 支援、/revelio 改名、記憶體管理 |
| 0.4.1 | 2026-02-02 | 錯誤修復與錯誤處理                |
| 0.4.0 | 2026-02-02 | 原始碼與雙語文件                  |
| 0.3.0 | 2026-02-02 | 可自訂輸出目錄                    |
| 0.2.0 | 2026-02-02 | 隱私優先 Skill 模式               |
| 0.1.0 | 2026-02-02 | 初始 MCP Server                   |
