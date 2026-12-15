# Arjun Subhash — Academic Portfolio

A responsive, multi-page academic portfolio for GitHub Pages, inspired by the layout and visual language of the reference site shared by Arjun. This is a lightweight static site (HTML, CSS, and vanilla JavaScript); it does not require React, Node.js, or a build step.

## Files

- `index.html` — About / home page, journey timeline, interests and hobbies
- `resume.html` — education, research experience, teaching, skills and CV download
- `research.html` — selected research projects
- `contributions.html` — publications, conferences and academic recognition
- `assets/css/style.css` — shared responsive styling and light/dark themes
- `assets/js/site.js` — theme toggle, mobile navigation and scroll reveal
- `assets/profile.jpg` — profile portrait
- `assets/cv.pdf` — latest CV supplied for this update

## Publish on GitHub Pages

1. Open the repository `arjunsubhashmr.github.io`.
2. Upload the contents of this folder to the **root** of the repository, preserving the `assets/css` and `assets/js` folders.
3. Replace the existing `index.html` and keep `assets/profile.jpg` and `assets/cv.pdf` at the exact paths shown above.
4. Remove the old `index.md` so that there is only one homepage source.
5. In **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/ (root)`.
6. Visit `https://arjunsubhashmr.github.io/` after GitHub Pages finishes deploying.

The navigation tabs are separate pages. The About tab returns to `index.html`.

## Updating content

Edit the relevant HTML file directly on GitHub. Keep links relative (for example, `assets/css/style.css`) so the pages work from the repository's root GitHub Pages domain.
