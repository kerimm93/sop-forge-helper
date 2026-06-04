# SOP Forge Helper – Coding Rules

## Project type
This is a single-file HTML app.

## Main file
All application code lives in `index.html`.

## Do not add
- no framework
- no React
- no Vite
- no backend
- no OpenAI API unless explicitly requested
- no GitHub Gist sync unless explicitly requested
- no localStorage persistence unless explicitly requested

## Scope
The app is a temporary helper for:
- importing/pasting ChatGPT JSON exports
- generating an analysis prompt
- importing analysis handoff JSON
- selecting SOP candidates
- generating a SOP prompt
- clearing the workspace

## Coding style
Use minimal invasive patches.
Keep the app single-file.
Keep user-facing text in German.
Do not rewrite the whole app unless explicitly requested.
