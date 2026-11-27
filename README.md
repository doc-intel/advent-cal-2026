# Enterprise RAG Advent Calendar 2026: the code

One folder per day, with a notebook you can run and the fictional documents it reads. The code is simple on purpose:
open libraries (PyMuPDF, pandas, Tesseract...), a few lines per step, and the real output under each cell.

| Day | Notebook | What it does |
|---|---|---|
| 1 | [J01_pdf_to_database](J01_pdf_to_database/J01_pdf_to_database.ipynb) | Turn a PDF into a small database: lines with their page and their box, pages, table of contents, images, and a summary of the file. The text layer for a native page, OCR for a scan. |

## Run it

```bash
pip install -r requirements.txt
```

Day 1 also needs the [Tesseract](https://github.com/tesseract-ocr/tesseract) OCR engine installed on your machine.
Then open a notebook and run it from its own folder.

## More advanced code

These notebooks are the simple version. The more advanced code (more readers, more tables, more checks, run on real
long documents) is sold on Ko-fi: [https://ko-fi.com/s/8cb0ae941f](https://ko-fi.com/s/8cb0ae941f).

## The documents

Every document here is fictional, written for the calendar. You can use them freely.
