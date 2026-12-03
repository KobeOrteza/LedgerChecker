# Ledger Check

A single-page tool for checking accountancy student worksheets. Upload a spreadsheet (.xlsx, .xls, .ods, .csv), Word file (.docx), text PDF or .txt and it:

- re-adds every row labelled "Total" and flags miscasts (with a divide-by-9 transposition hint)
- tests debit totals against credit totals, and points to items worth half the difference
- flags balances on the wrong side (drawings, discounts, payables and so on)
- flags formula errors, duplicate accounts, negative figures and lines with both a debit and a credit
- compares each account with an answer key (pasted or attached) and gives a score

Everything runs in the browser. Files are never uploaded and no AI service is used. File readers (SheetJS, mammoth, pdf.js) load from cdnjs only when needed.

## Deploy

It's a static site with no build step. In Vercel, import this repository and deploy with the default settings (Framework preset: Other).
