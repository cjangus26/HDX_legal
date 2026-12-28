# HDX legal

Public pages for the **HDX Inspect** app, served via GitHub Pages.

- [`index.html`](index.html) — Privacy Policy.
- [`support.html`](support.html) — Support: where to get help and who can help
  with what.
- [`delete.html`](delete.html) — Delete your account and data: the steps, what
  is removed and what is kept.
- [`site.css`](site.css) — shared styles for the three pages above. No scripts,
  no external resources, no tracking.
- [`manual/index.html`](manual/index.html) — User Manual (one web page with
  section anchors), with the PDF next to it:
  [`manual/HDX_Inspect_User_Manual.pdf`](manual/HDX_Inspect_User_Manual.pdf).

Once GitHub Pages is enabled (Settings → Pages → Deploy from a branch → `main` /
root), the pages are live at the URL shown in that Settings panel (a project
site's path is the repository name in its canonical casing):

| Page | URL |
| --- | --- |
| Privacy policy | `https://cjangus26.github.io/HDX_legal/` |
| Support | `https://cjangus26.github.io/HDX_legal/support.html` |
| Delete account & data | `https://cjangus26.github.io/HDX_legal/delete.html` |
| User manual | `https://cjangus26.github.io/HDX_legal/manual/` |
| User manual (PDF) | `https://cjangus26.github.io/HDX_legal/manual/HDX_Inspect_User_Manual.pdf` |

The privacy policy URL is the app's Privacy Policy URL in the app stores, and
the support page is its Support URL. The app links the privacy policy and the
manual from Settings → Help & about and from the first-run screen.

All links between the pages are relative, so the site works under the
`/HDX_legal/` project path. To check it locally, serve the parent of a folder
named `HDX_legal` that contains these files (for example
`python3 -m http.server` one level up) and open `/HDX_legal/`.

## The user manual is generated, do not edit it here

`manual/index.html` and the PDF are generated from the app's sources and copied
here. Do not edit them by hand: changes are made in the generator and the two
files are replaced together.

The app opens the manual at **section anchors** (for example
`manual/#navigation` from the welcome tour, `manual/#reports` from the Reports
screen's help button). Publish a regenerated manual here **before or together
with** the app release that links to new anchors, otherwise those links land at
the top of the page.
