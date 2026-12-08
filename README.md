# Dr. Nitesh Kumar Sahu — academic website

A responsive static academic website, with real CFD animations and an offline content editor. No build step, server, database, paid theme, analytics or subscription is required.

## View locally
1. Extract the ZIP into a normal folder on your computer. Do not open index.html inside the compressed ZIP.
2. Open `index.html` in Chrome, Edge or Firefox. Local MP4 files should play; the Zenodo animation and official portrait require internet access. If a remote video fails, follow its DOI link.
3. Open `editor.html` to edit your content, add/remove/reorder entries, or import previously exported content. Export `content.js` and replace the existing file in this folder. Refresh the home page. The editor does not write to the repository directly. Its browser draft is best-effort; export before closing.

## Publish for free with GitHub Pages
1. Create a free GitHub account at https://github.com/ if needed. Create a public repository named `YOUR-USERNAME.github.io` (replace YOUR-USERNAME with your GitHub username). Alternatively choose a project repository such as `academic-website`.
2. In the repository, select Add file → Upload files. Upload **the extracted site's contents**, not the ZIP or enclosing folder. Keep `assets` together as a folder. If web upload cannot preserve the folder, use GitHub Desktop (https://desktop.github.com/) to clone the repository, copy the contents, commit, and push. Individual files are below 25 MB.
3. In Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, and Save. The site should be served after GitHub builds it at `https://YOUR-USERNAME.github.io/` (or `https://YOUR-USERNAME.github.io/academic-website/`). No paid custom domain is necessary. See https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site and https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site.
4. For future edits: use `editor.html` locally, export `content.js`, replace the corresponding file locally and push it or upload the replacement to GitHub. For new figures or videos, add them to `assets/` and enter their relative paths in the editor. The editor is not an authenticated CMS; it changes only local drafts and exported files. Visitors cannot alter the live site via it. You can omit editor.html/editor.js from the public repository if desired (also remove the editor link in index.html).

## Files
- `index.html`: layout, section headings and navigation.
- `style.css`: design, responsive layout, typography and print styles.
- `site.js`: rendering, publication search/filter, image enlargement, mobile navigation, video controls.
- `content.js`: editable content, publication records, links and captions.
- `editor.html` and `editor.js`: standalone form editor for content.js.
- `assets/`: three local CFD videos, their posters and seven extracted article figures, with source attribution in the page.

## Content & rights review before publishing
- Merged the supplied PDF and external DOCX CVs with the public IIT (ISM) faculty page (checked 7 Dec 2026). The older CV supplied teaching history; newer CV supplied recent manuscripts, updated project and scholar entries. The profile uses the article's printed 2027 volume year for EJM B/Fluids, noting online publication on 3 Oct 2026. The application is explicitly labelled published, not granted. No employee IDs, student admission numbers, private CV files or paywalled paper PDFs are published. Citation counts, h-index, and impact factors are intentionally omitted (Google Scholar could not be read and CV impact-factor values differ).
- Confirm that all students and collaborators are comfortable with the public listing; verify manuscript status and the public release of supplied unpublished animations. Remove any confidential data before publishing.
- Seven figures were extracted from author-supplied publications with original caption context and DOI attribution. The Results in Engineering paper is CC BY; other publication figures may require publisher permission for reuse on a public website. Review the agreements and obtain permission where necessary, or replace them with author-owned figures / accepted-manuscript versions before publishing. Do not assume author ownership of publisher-formatted figures. The editor allows removing image paths (and corresponding captions) or replacing the images. The ZIP is an offline draft; nothing has been deployed.
- Zenodo record: https://zenodo.org/records/22165314, DOI 10.5281/zenodo.22165314. Remote video is referenced rather than downloaded; if direct playback is blocked, follow the source record. To make it fully local, download final_labeled.mp4 from Zenodo manually (subject to its license) into assets/, then change the video URL in the editor. The official portrait is linked to the IIT (ISM) page; save an approved local copy to assets/portrait.jpg and change the portrait path if you wish. Neither could be downloaded in the creation environment.
- The hero video is the supplied `Swirler1@95.avi` converted to browser-compatible H.264 MP4. G45d/G45dCB are the supplied 50-second MP4 files, preserved as delivered. Their modal labels and case identification come from the video frames and filenames; verify publication readiness and scientific interpretations. No raw simulation dataset was in the ZIP; it contained two animations, so this site does not assert additional quantitative results from them.
- The two awarded amounts sum to ₹41.62 lakh; this excludes the pending SAMARTH proposal, the LOTUS collaboration (amount unspecified), and consultancy. The homepage reports the count of granted or objectives-achieved projects; individual awarded amounts appear in the project cards.

## Source records
Official faculty page: https://www.iitism.ac.in/faculty-details?faculty=nitesh
Google Scholar: https://scholar.google.com/citations?user=ag-exLQAAAAJ&hl=en
ORCID: https://orcid.org/0000-0001-9941-215X
Zenodo: https://doi.org/10.5281/zenodo.22165314
Individual paper DOIs are linked beside the publication entries. All original data/figure credit belongs to their respective authors and rights holders.
