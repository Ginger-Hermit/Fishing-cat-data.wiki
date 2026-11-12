# Tests (for developers, optional)

`tests/excel-math.test.js` checks the sheet maths: points like "1.2M" turn into numbers, and Change, % Change, Trend and the Clan Summary box add up correctly. The page doesn't need it to run.

To run it from the repo folder:

1. `npm install exceljs@4.4.0` (test tool only, the page doesn't use it)
2. `node tests/excel-math.test.js`

It prints an error if a check fails. If LibreOffice isn't installed, the formula checks are skipped and only the points parsing is tested.

**Run by GitHub automatically (free, no tokens):**
- Every push: `tests/check.py` (syntax, risky code, no inline code or styles), row, bill and fuzz tests, the page in Chrome, Firefox and Safari's engine, `tests/a11y.test.js` (readability in every theme), `tools/attack.py` (break test with a pretend Discord), and a size watch on `index.html`.
- Every push to main and weekly: CodeQL security scan (results under Security, Code scanning).
- Weekly: live-site check, written to `developer/LIVE_CHECK_LOG.md`.
