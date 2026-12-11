RISKuj Studio launcher – installation and theme management

Extract the update ZIP into your existing repository root. Replace index.html and desktop.js. Upload the entire studios folder. Keep all other files, including app.js, follow.html, freeshow.html and your latest freeshow.js, unchanged.

To add a theme:
1. Upload the new standalone HTML editor into studios/ (e.g. ocean.html).
2. Edit studios/themes.txt in GitHub or any UTF-8 text editor.
3. Replace an unused slot line with:
   3 | Ocean | ocean.html | Blue quiz editor | #1266aa
4. Commit both files. After GitHub Pages deploys, open Riskuj Studio and click Refresh themes.

Fields: slot (1–9) | display name | filename | description | preview colour (#RRGGBB).
Use a unique slot number. Filenames are case-sensitive on GitHub Pages. Use simple filenames without pipes, slashes, or non-ASCII characters. Lines beginning with # are comments. Leave the filename blank to reserve a slot. To update a theme, replace its HTML or change its filename in the text file. No JavaScript editing needed.

The tiles open the original HTML editors in a new browser tab, preserving the desktop. Both supplied editor files are copied byte-for-byte, including their original Czech interface and storage behavior. The thumbnails are theme illustrations, not screenshots.

The launcher uses fetch to read themes.txt, so use GitHub Pages or a local HTTP server (not file://). To test locally, run python -m http.server 8000 from the repository root and visit http://localhost:8000/.
