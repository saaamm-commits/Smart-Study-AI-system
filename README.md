# SmartStudy AI — GitHub Pages demo

This static adaptation runs in the browser. It retains the original dashboard, PDF.js text extraction, document library, TF-IDF/cosine retrieval, extractive summary, quiz, flashcards and retrieval-only Research Lab. It does not include Flask, SQLite, authentication, Ollama, or generative RAG. Browser local storage is device-specific, limited, and not encrypted; avoid sensitive documents. Reset the workspace to clear the saved data.

## Publish
Create a NEW public GitHub repository (recommended name: Smart-Study-AI-Demo). Upload the contents of this folder, including index.html, static/ and .nojekyll, at repository root. Commit to main. In Settings > Pages, select Deploy from a branch, main and / (root). Save and wait for the Pages link. Do not publish the original backend repository, which may contain a previously tracked secret.

## Local test
From this folder run: python -m http.server 8000
Open http://localhost:8000 in a browser.
