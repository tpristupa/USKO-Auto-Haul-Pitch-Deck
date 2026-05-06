# Contributing

## Local Setup

```bash
npm install
npm run dev
```

## Editing Slides

Slide content is stored in:

```text
src/data/slides.js
```

Keep each slide concise:

- 4 to 5 bullets maximum
- Customer-facing language
- Operational detail over generic claims
- Clear explanation of how USKO controls risk and why it matters

## Before Opening a Pull Request

Run:

```bash
npm run build
```

Check that:

- The deck has 10 slides or fewer
- Every slide has an image placeholder
- Navigation works with buttons and keyboard arrows
- Desktop and tablet layouts remain readable
