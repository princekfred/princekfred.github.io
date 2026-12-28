# Prince Frederick Kwao — academic website

A seven-page, static academic portfolio for GitHub Pages. The site uses plain HTML, CSS, and JavaScript; no build step or dependencies are required.

## Pages and files

| File | Content |
| --- | --- |
| `index.html` | Glossy profile, moving photo journal, research previews, and professional links |
| `research.html` | Strongly correlated systems, heavy-metal complexes, and excited-state quantum algorithms |
| `publications.html` | Publications and preprints |
| `awards-presentations.html` | Awards and professional development |
| `presentations.html` | Research presentations |
| `teaching.html` | Teaching, mentoring, and volunteer service |
| `gallery.html` | Conference and award photographs |
| `styles.css` | Shared responsive design and themes |
| `script.js` | Theme switch, homepage photo slideshow, copyright year, and gallery lightbox |

All links between pages and assets use relative paths, so the site works at a GitHub Pages account root or project path.

## Edit the content

Change text directly in the relevant HTML page. Awards and professional development are listed in `awards-presentations.html`, and research presentations are listed in `presentations.html`; the gallery contains photographs and captions separately. Add an item by copying a complete `<li>` in the appropriate list and updating its title, source, and date.

The homepage slideshow uses `assets/prince-home.jpg` and selected images from `assets/gallery/`. To change a slide, add your image under `assets/` and update its `<img>` and caption in `index.html`. Gallery images are in `assets/gallery/`; when replacing one, update its filename, alternative text, and caption in `gallery.html`.

Check names, dates, publication details, and links before publishing.

## Publish on GitHub Pages

Upload the contents of this directory to the root of a GitHub repository. In the repository's **Settings → Pages**, choose **Deploy from a branch**, select the default branch and **/(root)**, then save. GitHub Pages serves `index.html` and the linked pages directly. The `.nojekyll` file keeps the files from being processed as a Jekyll site.
