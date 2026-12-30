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
4. The generator creates a separate SQL query input for each query.
5. Attach the output screenshot(s) for that question.
6. Use **Add question** to create Question 2, Question 3, and so on.
7. For every new question, enter that question's own number of queries. Each question can have a different query count.
8. Enter the result, review the document, and export it.

In the DBMS document, each question is followed by its own `QUERY 1`, `QUERY 2`, etc. sections and its output screenshot(s).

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
