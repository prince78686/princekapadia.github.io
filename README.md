# Prince Kapadia — Developer Portfolio

A responsive, single-page portfolio website for GitHub Pages.

## Preview locally
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Sign in to GitHub and create a **public** repository named `YOUR_GITHUB_USERNAME.github.io`.
2. Upload `index.html`, `style.css`, and `script.js` to the repository root.
3. Open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish. Your site will be at `https://YOUR_GITHUB_USERNAME.github.io/`.

## Before sharing with recruiters
- Replace `YOUR_EMAIL@example.com` in `index.html` with your professional email.
- Update LinkedIn and GitHub links to your own profiles.
- Verify your exact job title, dates and responsibilities at Viaviwebtech.
- Add real screenshots and public demo / Play Store links for each project. The current project panels are CSS illustrations, not actual product screenshots.
- Keep only skills and project features you personally worked on.

## Add project screenshots
Create an `images` folder, add files such as `jyotish-guide-1.png`, then replace a project's illustrative preview `<div class="project-preview ...">` with an image, for example:
`<img class="project-screenshot" src="images/jyotish-guide-1.png" alt="Jyotish Guide app screenshot">`
Add this CSS:
`.project-screenshot { width:100%; height:100%; min-height:225px; object-fit:cover; display:block; }`
