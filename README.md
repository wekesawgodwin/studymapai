# StudyMap AI

A five-page static academic capstone website by Amandeep Amandeep. Built with plain HTML, CSS and JavaScript. No framework, build command, API key, database or hosting subscription required.

## Deploy to GitHub Pages

1. Extract this ZIP. Create a new public GitHub repository (for example, `studymap-ai`).
2. Open the repository, select **Add file → Upload files**, and upload the extracted files and `assets` folder. Keep `index.html` at the repository root, not inside another folder. Commit the changes to `main`.
3. Open **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. When GitHub publishes the site, open the URL displayed in Pages. For a normal project repository it will look like `https://YOUR-USERNAME.github.io/studymap-ai/` (example only). Confirm all five pages are public, then submit your actual URL on Cascade along with the reflection.

The assignment's written instructions permit an alternative website creation platform. GitHub Pages is used instead of WordPress. If your instructor specifically requires WordPress despite that flexibility, confirm before submitting.

## Files

- `index.html` — Home
- `about.html` — About the creator, mission and ethics
- `how-it-works.html` — Topic exploration and interactive study demo
- `case-study.html` — Real-world rural British Columbia connectivity research and interactive design responses
- `resources.html` — Curated articles and filterable research library
- `assets/styles.css` — Responsive design, typography and accessibility styling
- `assets/data.js` — Topic, question, scenario and resource arrays of objects
- `assets/app.js` — Navigation, quiz logic, progress Map/Set, scenario switching, search/filter/sort
- `assets/*.svg` — Original lightweight vector artwork and favicon
- `Reflection.txt` — Separate 200–250-word submission reflection (review and personalize before submitting)
- `.nojekyll` — Enables direct static serving on GitHub Pages

## Preview locally

Open `index.html` in a browser, or run `python -m http.server 8000` from this directory and visit `http://localhost:8000`.

## Requirements mapping

| Requirement | Implementation |
|---|---|
| 5 pages | Five distinct HTML files, shared navigation and footer |
| Responsive layout | CSS grids and mobile breakpoints; responsive navigation |
| Multimedia | Original SVG dashboard illustration, editorial artwork and accessible research chart |
| Consistent design | Shared design tokens, typography, buttons and spacing |
| Digital curation | Annotated academic links, keyword search, category filtering, sort |
| Emerging technology | AI learning workflow and data-driven interactive prototype |
| Real-world case | Rush et al. (2025) rural British Columbia survey, clearly scoped to sample |
| Creativity/engagement | Six recall questions over three topics, feedback, progress, four interactive learner scenarios |
| 8 common design principles | Purpose, simplicity, navigation, hierarchy, consistency, readability, responsiveness, performance |
| 7 common design elements | Colour, typography, layout, imagery, whitespace, content, interactive elements |
| Reflection | Separate Reflection.txt |

The exact eight principles and seven elements named in course lectures were not supplied; verify these against the instructor's list. References are transcribed from the supplied capstone bibliography and have not been independently verified online. External DOI links may require internet access or publisher permissions. All original artwork and interactions are local. The site demonstrates the AI concept using prewritten content; it does not generate AI answers, accept uploads, or use a live backend. Quiz progress is held in memory for the current page session only. The site does not collect personal data; GitHub's normal hosting practices may apply.

## Local QA

All five page layouts were rendered in Chromium at 1440, 390 and 320 pixel widths; no horizontal overflow was detected. Quiz scoring (correct and incorrect answers), retries, progress reset, resource search/category/sort, scenario selection, and mobile menu interactions passed. Internal link targets and asset files were checked. The environment blocked direct browser navigation to localhost and local files, so the browser test used the same HTML with its CSS, JavaScript and SVG assets inlined for testing. GitHub Pages deployment and external DOI destinations still need to be checked after publishing.
