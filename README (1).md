# Lab Record Generator

A browser-based lab record generator for **DAA & Python** and **DBMS**. It creates a formatted lab-record preview and exports the completed record as a Word document or page images.

## Subject options

When the website opens, choose one of the two subjects:

- **DAA & Python**
- **DBMS**

Use **Change subject** to return to the subject-selection screen.

## DAA & Python workflow

The DAA & Python option keeps the original question-based workflow:

1. Enter register number, exercise number, date, topic, and aim.
2. Enter the total number of questions.
3. For each question, enter the question statement and program.
4. Attach one or more output screenshots.
5. Enter the result and review the document.
6. Export the record as a Word document or page images.

Questions can also be added or removed using the question controls.

## DBMS workflow

DBMS does **not** ask for one overall number of questions at the beginning.

1. Enter register number, exercise number, date, topic, and aim.
2. Start with Question 1 and enter its question statement.
3. Enter the **number of SQL queries for Question 1**.
4. For each query, enter its **Program / SQL statements**.
5. Immediately after that program, attach the **Output screenshot(s) for that specific query**.
6. Repeat the Program and Output steps for every query in the question.
7. Use **Add question** to create Question 2, Question 3, and so on.
8. For every new question, enter that question's own number of queries. Each question can have a different query count.
9. Enter the result, review the document, and export it.

In the DBMS document, each question contains repeating `QUERY 1 — PROGRAM`, `QUERY 1 — OUTPUT`, `QUERY 2 — PROGRAM`, `QUERY 2 — OUTPUT` sections, and so on. Each query has its own separate output screenshots.

## Features

- Step-by-step form and live document preview.
- Add or remove questions (up to 20 questions).
- DBMS query count is set separately for each question (up to 20 queries per question).
- Multiple PNG or JPG output screenshots can be attached to a question.
- Edit text directly in the document preview.
- Download the completed record as a `.docx` file.
- Export document preview pages as PNG images in a ZIP file.
- Formatted header table, aim, question sections, result, and page border.

## How to run locally

No installation or build process is required.

1. Keep the main HTML file named `index.html`.
2. Open `index.html` in a modern browser such as Chrome, Edge, or Firefox.
3. Select the subject and complete the form.

An internet connection is required for the external JavaScript and font libraries loaded by the page.

## Libraries used

- [JSZip 3.10.1](https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js) — generates downloadable Word and ZIP files.
- [html2canvas 1.4.1](https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js) — renders the preview into images.
- [Google Fonts](https://fonts.google.com/) — page typography.

## Deploy using GitHub and Vercel

1. Add `index.html` and `README.md` to the root of your GitHub repository.
2. Commit and push the updated files.
3. Connect the repository to your Vercel project, or allow the existing Vercel Git integration to deploy the commit.
4. Open the deployed website and test both subject options, DBMS query counts, screenshot uploads, and both export options.

## Notes

- Maximum 20 questions.
- Maximum 20 SQL queries per DBMS question.
- Output screenshots must be PNG or JPG.
- Word and image files are generated in the browser; no backend database is required.

## Word document page formatting

The Word (`.docx`) export applies automatic page layout rules:

- Every **QUESTION:** heading starts on a new page.
- The question heading is kept together with its question statement, so the heading is not left alone at the bottom of the previous page.
- Uploaded output screenshots are automatically scaled to fit the usable page width and height. Their aspect ratio is preserved, so images are not stretched or distorted.
- Screenshots are inserted in the output section belonging to the correct question or DBMS query.
- The **RESULT** section is generated after all question and output content, at the end of the document.

A long question, program, or set of screenshots may continue onto additional pages when needed. Word handles that pagination based on the amount of content and the available page space.
