# Blood Study & Revision Hub

A static, GitHub Pages-ready learning website built from the three supplied Blood PDFs.

## Files
- `index.html` – website interface
- `style.css` – responsive navy/red medical textbook styling
- `app.js` – chapter quiz and mock exam interactions
- `blood_questions.json` – 258 source-based questions, options, answers and explanations
- `Blood_Complete_Study_Revision_Book.pdf` – complete A4 study book

## Run locally
Open `index.html` in a browser. If your browser blocks local JSON loading, run a simple local server (for example `python -m http.server 8000`) and visit `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a public GitHub repository.
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Source basis
The study content and MCQs are transcribed from the supplied `Blood_Key_Notes`, `Blood_MCQ_Practice`, and `Blood_MCQ_Explanations` PDFs. The website does not replace clinical guidance.
