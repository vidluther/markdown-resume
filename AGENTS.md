# Agent instructions

`resume.md` is a template other people copy. Keep its content as obvious placeholders; never put a real person's details in it.

`resume-stylesheet.css` styles both the HTML and the PDF. After changing it, build both and look at the PDF:

```
pandoc resume.md -f markdown -t html -c resume-stylesheet.css --embed-resources --standalone -o resume.html
weasyprint resume.html resume.pdf
```

WeasyPrint prints 4 known warnings: three browser-only selectors and `word-break: break-word`. Treat any other warning as a bug.

The build steps live in two places: `README.md` and `.github/workflows/create-pdf.yml`. Change them together.
