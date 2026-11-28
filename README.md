# Inventors Frontend Lab 2026/2027

Static HTML/CSS/JS learning website. No dependencies, account, backend, API key or build step.

## Run locally
Open `index.html` in a modern browser, or run `python3 -m http.server 8000` in this directory and visit `http://localhost:8000`. The HTTP option is recommended for consistent local storage behavior.

## Host
Upload the **contents** of this directory to a static web host (e.g. GitHub Pages or Netlify). For GitHub Pages, publish the repository root from the chosen branch. For Netlify, upload the extracted directory. No build command is needed. `index.html` must be at the publish root.

## Branding
`logo.png` is the official supplied Inventors logo. The interface uses its teal, red, orange, golden yellow and black palette. Both leads are credited in the footer. The founder's website is linked.

## Content and maintenance
Lessons are defined in the `lessons` array in `app.js`, styling in `style.css`. Add new lesson objects to extend the curriculum and update the progress element maximum in `index.html` (or derive it in `nav()`).
Progress and editor drafts use localStorage on the student's device/browser. There is no central reporting. Challenge validation checks the specific layout and relevant computed properties. Flexbox Froggy is an external website. The preview sandbox disables scripts, network resources and forms.

Previous lessons are reconstructed from the confirmed curriculum and class recap, not exact slide transcripts. Flexbox is the main Week 3 lesson. Optional advanced Flexbox properties are listed in the assignment.

Resource library and contextual lesson links added. External resources require internet access.
