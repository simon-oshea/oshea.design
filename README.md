# Portfolio

Static HTML site styled with Tailwind CSS v4 (standalone CLI, no Node required).

## Structure

```
index.html          Home page
pages/              Other pages (about, projects, contact)
src/css/input.css   Tailwind entry: theme tokens and custom CSS
src/js/main.js      Site JavaScript
assets/             images, icons, fonts, docs (e.g. CV PDF)
dist/css/           Generated CSS (don't edit; git-ignored)
bin/                Tailwind CLI binary (git-ignored)
```

## Setup (once)

Download the Tailwind CLI for Apple Silicon (use `macos-x64` on Intel Macs):

```sh
curl -sLo bin/tailwindcss https://github.com/tailwindlabs/tailwindcss/releases/latest/download/tailwindcss-macos-arm64
chmod +x bin/tailwindcss
```

## Develop

```sh
./bin/tailwindcss -i src/css/input.css -o dist/css/output.css --watch
```

Then open `index.html` in your browser (or use VS Code's Live Server extension).

## Build for production

```sh
./bin/tailwindcss -i src/css/input.css -o dist/css/output.css --minify
```
