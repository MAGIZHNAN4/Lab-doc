# Lab Record Generator

A browser-based lab record generator for **DAA & Python** and **DBMS**. It creates a formatted lab-record preview and exports the completed record as a Word document or page images.

## Features

- Subject selection screen with two options:
  - **DAA & Python**
  - **DBMS**
- Step-by-step form for register number, exercise number, date, topic, aim, questions, program/query content, output screenshots, and result.
- Add or remove questions (between 1 and 20).
- Attach multiple PNG or JPG screenshots to each question.
- Live document preview with an option to edit text directly in the preview.
- Download the record as a `.docx` file.
- Export the preview as PNG page images packaged in a ZIP file.
- Change the selected subject and return to the subject-selection screen.

## Subject behaviour

### DAA & Python
Selecting **DAA & Python** opens the original generator workflow with two questions initially. The question count can be changed in the form, and questions can be added or removed.

### DBMS
Selecting **DBMS** opens the same generator workflow with one question initially. The **Number of Questions** step lets you specify how many questions are required. You can also use the add/remove question controls.

Both subject options use the same record layout and export functions.

## How to use

1. Open `index.html` in a modern web browser.
2. Select **DAA & Python** or **DBMS**.
3. Enter the register number, exercise number, date, topic, and aim.
4. Set the required number of questions.
5. For each question:
   - Enter the question.
   - Enter the program or SQL query.
   - Attach one or more output screenshots (PNG/JPG).
6. Enter the result.
7. Review the generated document. Use **Edit preview** if you need to make direct text edits.
8. Select **Download Word (.docx)** to save a Word document, or **Download Pictures** to export page images in a ZIP file.
9. Use **Change subject** to return to the opening screen.

## Run locally

No installation or build process is required.

- Download or clone the project.
- Keep the main HTML file named `index.html` if you are deploying it as a simple static website.
- Open `index.html` in Chrome, Edge, Firefox, or another modern browser.

An internet connection is required for the external JavaScript and font libraries loaded by the page.

## Libraries used

The page loads these libraries from public CDNs:

- [JSZip 3.10.1](https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js) — creates the downloadable Word and ZIP files.
- [html2canvas 1.4.1](https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js) — renders the document preview into images.
- [Google Fonts](https://fonts.google.com/) — provides the page typography.

## Deployment on Vercel

1. Place the updated HTML file in your project.
2. Rename it to `index.html` if it is the homepage.
3. Push the file to your GitHub repository.
4. Import or connect the repository in Vercel, or let the existing Vercel project deploy the updated commit.
5. Open the deployed website and test both subject options and both export buttons.

## Notes

- The question count is limited to **1–20**.
- Output screenshots should be PNG or JPG files.
- The Word and image exports are generated in the browser; the page does not require a server-side database.
- Keep an internet connection available so the CDN-hosted libraries can load.
