# Table verification

Optional post-conversion check (PRD Feature 1). Independently re-reads table
regions of the source PDF with surya v2 and flags numbers that disagree with
the converted markdown. It never rewrites the conversion output.

Runs inside `~/surya-env` (see `docs/research/surya-v2-local-test.md`):

```bash
source ~/surya-env/bin/activate
SURYA_GUIDED_LAYOUT=false python3 verify_tables.py doc.pdf doc.md --pages 4-9 -o report.md
```

`--pages` is a 1-based inclusive range; omit it to verify the whole document.
Table-dense pages take about 1 to 2.5 minutes each (a 61-page financial report
took about 2 h 20 min), so run full documents in the background. The report
states which pages were covered. With a partial run, numbers from pages that
were not read may still be listed as suspect or unverifiable.

The `/revelio` skill offers this as step B-3 after a PDF conversion.
