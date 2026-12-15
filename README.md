# Markdown Resume


This repo allows you to build/maintain your resume in a Markdown file, and then publish it into an HTML or PDF file.
Technically, you could output it into any format pandoc supports, but I only care about HTML and PDF, so that's all this repo covers.

The inspiration for this project came from my need to look for a job, my need to update my resume, and my desire not to have to write something in Google docs, or Microsoft Word, so I scoured the web for newer way to build/maintain a resume, while doing so I ran into this [project by Sonya Sawtelle](https://sdsawtelle.github.io/blog/output/simple-markdown-resume-with-pandoc-and-wkhtmltopdf.html).

I modified the CSS for my taste, and noticed that some of the documentation needed to be updated.

Since Sonya's post is nearly five years old, there have been many changes to the command line utilities that she used, so I've updated this README to reflect those changes.

![Alt](https://repobeats.axiom.co/api/embed/1d65836e7d1159ac062987b1a2bde2526d8470fc.svg "Repobeats analytics image")

# Workflow

The workflow is pretty simple.

1. Edit the resume.md file.
1. Run pandoc to convert the Markdown file to HTML. OR
1. Run pandoc to convert the Markdown file into a PDF.

The big difference between Sonya's workflow is that if you want, you can convert from MD -> PDF in one step, rather than two. You can still go from MD -> HTML -> PDF, but if you don't want to have an HTML file, you don't have to.

I also don't feel like supporting/using Microsoft Word, so I'm not even trying to output to .docx.

# Updated instructions for a Mac .. or 2021

A lot has changed since Sonya wrote her blog post and shared her workflow, so here are some updates on how to get started and building/updating your own resume.

# Pre-Requisites

## [Pandoc](https://pandoc.org) a universal document converter

```bash
    brew install pandoc
```

## [WeasyPrint](https://weasyprint.org)

WeasyPrint replaced wkhtmltopdf, which is no longer maintained. Thanks to [Vasilis Giagkoulas (@BiLLGia)](https://github.com/BiLLGia) for the idea in [#5](https://github.com/vidluther/markdown-resume/pull/5).

```
    brew install weasyprint
```

## Markdown to HTML

```
pandoc resume.md -f markdown -t html -c resume-stylesheet.css --embed-resources --standalone -o resume.html
```

## Markdown to PDF

```
pandoc resume.md -f markdown -t pdf --pdf-engine=weasyprint -c resume-stylesheet.css -o resume.pdf
```

## HTML to PDF

If you want to convert from HTML to PDF for some reason, point WeasyPrint at the HTML file.

```
weasyprint resume.html resume.pdf
```

# TODO

- [x] [github action](https://github.com/pandoc/pandoc-action-example) will run and create the HTML and PDF file automatically.
- [ ] make a release or a package?
