# Ziheng Geng — Academic website

Static academic homepage inspired by [Xunjian Yin's Academic Homepage Template](https://github.com/Arvid-pku/Academic-Homepage-Template). No build step or external JavaScript dependencies.

## Preview and deployment
Open `index.html` in a browser, or run `python -m http.server 8000` and visit `http://localhost:8000`. For GitHub Pages, upload the contents of this folder (including `.nojekyll`) to the root of your public `USERNAME.github.io` repository, then enable Pages from the main branch.

## Editing
- `data.js`: biography, news, publications, selected publication figures, talks, academic service, CV and Misc content. `projects` contains the selected publications, linked by publication ID.
- `main.js`: shared page rendering and interactions.
- `stylesheet.css`: layout, responsive styles and dark/light themes.
- `files/CV.pdf`: public CV. Review before deployment.
- `figures/`: portrait and local publication images. External publication images require internet access; missing thumbnails are hidden automatically.
- `files/materials/`: optional poster and slide PDFs. Set `poster` or `slides` in the relevant publication or talk entry; empty fields do not render.
- `photos/`: optional personal photographs. Add entries to `photos` in `data.js` with `src`, `title` and `caption`.

The portrait is credited to Yunhe Zhao. Publication figures and personal content retain their respective rights. The MIT license applies to original site code and original SVGs only; the upstream template has its own terms.
