# Desktop 98 / PDF Tools

Upload `index.html` and `app.js` to the same folder in your GitHub Pages repository. If this is your homepage, use the repository root (or your configured Pages publishing directory). No build or server required. Click the PDF Tools desktop icon to open the application.

Uses pinned CDN versions of pdf-lib, PDF.js and JSZip. Internet access required for libraries; files are processed locally. No custom font. The CSS requests light mode, but browser extensions can override it.

Merge and page operations copy PDF pages. Resize, booklet, poster and sheet duplication embed PDF page content as vectors. Crop changes page boxes (not secure redaction). Raster compression, grayscale, invert and image export render pages at the chosen DPI; these lose searchable text and vector detail. Optimization may not reduce size. Encrypted PDFs, interactive forms, signatures and complex annotations may not survive editing. For booklet printing use duplex short-edge flip and actual size; test one sheet first. Poster tiles are in row-major order. Multi-file independent outputs are packaged in a ZIP. Page selections are per file unless thumbnails are loaded and the range is blank.

Development check: JavaScript syntax checked with Node; full browser/PDF integration tests not performed.

https://cbhradek.github.io/98

