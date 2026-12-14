# Tirumala Sumith — Portfolio

A responsive static portfolio built with HTML, CSS, and JavaScript. Project and profile content lives in `content.json`; the site includes a local editor for changing that content and previewing the result.

## Live site

[sumith9803.github.io/sumithtir-portfolio](https://sumith9803.github.io/sumithtir-portfolio/)

## Featured mobile project

The portfolio features [Nourish AI v3.0.0](https://github.com/SUMITH9803/ai-nutritionist-meal-planner), a cross-platform meal planner and food journal built with Expo, React Native, TypeScript, and Gemini. Its case study explains the motivation, intended audience, architecture, features, privacy decisions, nutrition-data caveats, and includes app screenshots.

- [Read the Nourish AI case study](https://github.com/SUMITH9803/ai-nutritionist-meal-planner#why-it-was-built)
- [Download the arm64 Android APK](https://github.com/SUMITH9803/ai-nutritionist-meal-planner/releases/download/v3.0.0/Nourish-AI-v3.0.0-update.apk)

## Preview locally

From the repository root, run:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/` for the portfolio or `http://localhost:8000/editor.html` for the editor. The editor keeps drafts in that browser. To publish changes, download the updated `content.json`, replace the repository copy, and push the change.

## Publish

GitHub Pages is configured for the `main` branch and repository root. Push changes to `main`; Pages will publish the updated static site.

## Files

- `index.html`, `styles.css`, `script.js` — portfolio shell and presentation.
- `content.json`, `portfolio.js` — profile data and content rendering.
- `editor.html`, `editor.css`, `editor.js` — local content editor and preview.
- `assets/` — portrait and résumé used by the site.

The editor and site do not require a build step or backend service.
