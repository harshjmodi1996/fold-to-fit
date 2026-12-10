# Fold to Fit: project page

Project page for *Fold to Fit: Geometry-Aware Hierarchical Model Predictive Control for Morphing Quadrotors* (Harsh Modi, Xiao Liang, Minghui Zheng, Texas A&M University).

The page is plain HTML, CSS and JavaScript. It does not need a build step, and the fonts and KaTeX are included under `assets/vendor/`, so it works without any CDN.

## Publish on GitHub Pages

1. Create a repository, for example `fold-to-fit`, and push the contents of this folder to its root.
2. In the repository, open **Settings → Pages**, set **Source** to *Deploy from a branch*, and choose `main` / `(root)`.
3. The page appears at `https://<your-username>.github.io/fold-to-fit/` after a minute or two.

The `.nojekyll` file tells GitHub Pages to serve the files as they are.

## Things to edit

| What | Where |
|---|---|
| Paper, arXiv and Code links, and the MorphoCopter DOI | the `LINKS` object near the top of the `<script>` in `index.html`. An empty link shows the button as "soon". |
| Venue line under the authors | `<p class="venue" id="venue">` in `index.html` |
| BibTeX | `<pre class="bib" id="bib">` in `index.html` |
| Overview figure (Fig. 1) | replace `assets/img/overview.jpg` |
| Supplementary video | replace `assets/video/fold_to_fit.mp4` (and `poster.jpg`) |
| Video chapters | the `CH` array in the script (times in seconds) |

## Files

```
index.html                 the page
assets/video/              supplementary video and its poster frame
assets/clips/              short muted loops (simulation, failure, hardware, cost maps)
assets/img/                figures and the hero mosaic
assets/vendor/             KaTeX and the Inter / Inter Tight / JetBrains Mono fonts (SIL OFL)
```

GitHub rejects files over 100 MB, and the largest file here is the 18-MB video.

To preview locally, run `python3 -m http.server` in this folder and open `http://localhost:8000`. This simple server cannot seek inside the video; GitHub Pages can.
