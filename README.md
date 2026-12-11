# Yann Sovanndavin Portfolio

A static portfolio for Yann Sovanndavin, Senior UX/UI Designer. The site includes project filters, cover artwork, the poster gallery, and a PDF viewer.

## Run locally

From the repository root, run `python3 -m http.server 3000 --directory public` and open `http://localhost:3000`.

## Deploy on Vercel

Import this repository in Vercel. The included `vercel.json` serves the `public` directory. There is no build step or required environment variable.

The poster gallery reads `public/posters/index.json`. Its images, project artwork, PDFs, and viewer scripts are all included.
