# USKO Logistics Interactive Pitch Deck

Customer-facing interactive pitch deck for USKO Logistics OEM transport positioning.

Built with React and Vite, with slide content stored separately from the UI so the deck is easy to edit.

## Features

- 10-slide interactive pitch deck
- Dark premium automotive design
- Left and right slide navigation
- Home button and dynamic slide counter
- Keyboard navigation with left arrow, right arrow, and Home
- Responsive layout for desktop and tablet
- Slide data stored in `src/data/slides.js`

## Run Locally

Install Node.js LTS first if `npm` is not available on your computer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, usually:

```text
http://localhost:5173/
```

## Build

```bash
npm run build
```

The production build will be created in `dist`.

### Vercel / CI

Vercel installs production dependencies only (`npm ci --omit=dev`). For local PDF export after a fresh install, run:

```bash
npx playwright install chromium
```

## Project Structure

```text
src/
  App.jsx
  components/
    Navigation.jsx
    Slide.jsx
  data/
    slides.js
  main.jsx
  styles.css
```

## Publish to GitHub

From this project folder:

```bash
git init
git add .
git commit -m "Initial USKO pitch deck"
git branch -M main
git remote add origin https://github.com/YOUR-ORG/usko-logistics-interactive-pitch.git
git push -u origin main
```

Replace `YOUR-ORG` with your GitHub username or organization.
