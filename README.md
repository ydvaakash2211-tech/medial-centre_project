# Malta International Medical Centre (student demo)
1. Install VS Code and the "Live Server" extension (Ritwick Dey).
2. File > Open Folder > select this folder.
3. Right-click index.html > "Open with Live Server".
No Live Server? Double-click index.html; it still works.
Photos: loaded from Unsplash links in index.html. Sources and photographers are tracked in IMAGE-CREDITS.md.
Image problems? Open image-check.html through Live Server: it shows which image addresses load.
Tests: install jsdom elsewhere, then run: NODE_PATH=path/to/node_modules node tests/run-tests.js (results in tests/TEST-LOG.md).

## Deploying to GitHub Pages
Upload ALL files and folders (index.html, LoginForm.html, css/, js/, images/, robots.txt, sitemap.xml, docs/, tests/) to the repository root on the main branch. The current repository only has index.html, css/, js/ and README.md, so the login link would 404. In Settings > Pages choose "Deploy from a branch", branch main, folder /(root).
