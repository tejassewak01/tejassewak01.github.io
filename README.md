# Tejas Sewak — academic website

This redesign is a buildless static website for GitHub Pages. `.nojekyll` tells GitHub Pages to serve the HTML directly. There are no packages to install.

## Edit content

- `index.html`: homepage and selected work.
- `research/index.html`: research overview.
- `docs/index.html`: posters, reports and awards; existing PDF addresses are preserved.
- `cv/index.html`: embedded CV and download links. Replace `cv.pdf` to update the CV.
- `assets/site.css`: shared design and mobile layouts.
- `assets/portrait.webp`: optimised portrait; the original `dp.jpg` remains available.

The previous Markdown pages, theme configuration and SCSS are retained as reference but are not rendered with `.nojekyll` enabled. Update the HTML pages above for this design.

## Publish

Upload the redesigned files to the existing repository. In GitHub Settings > Pages, use Deploy from a branch, select the intended branch and the root folder. If an existing custom Actions workflow builds Jekyll, change it to deploy these static files instead. This checkout does not modify your live GitHub repository automatically.

The canonical links and sitemap use https://tejassewak01.github.io/. Update them if moving to a custom domain. After publication, verify the site in Google Search Console and submit sitemap.xml. Indexing and ranking are not guaranteed.

## Publications and proposals

Edit the Publications and Observing proposals sections in `index.html`; these appear only on the homepage. The paper is labelled as a preprint submitted to ApJ, as stated in arXiv v1. Proposal titles and PI/Co-I roles were supplied by Tejas; categories and recommended exposures are from the IXPE Cycle 4 target list. ORCID was verified against the author link in the paper. NASA ADS links to an author search, not a claimed personal profile. No Google Scholar profile was verified.
