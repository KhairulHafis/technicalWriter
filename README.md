# Technical writing portfolio

Source for the technical writing portfolio of Muhammad Khairul Hafis Bin Hussain.

**Live site:** <https://khairulhafis.github.io/technicalWriter/>

## What's here

| Path | Contents |
|---|---|
| `index.html` | Home page: experience, projects, skills and education |
| `writing/index.html` | Writing samples page |
| `writing/xcode-git-guide.md` | The guide *Use Git and GitHub with Xcode*, written in Markdown |
| `writing/samples/` | PDF exports of the writing samples |
| `_layouts/doc.html` | Page template for Markdown documents |
| `assets/css/` | Shared styles for every page, plus code highlighting |
| `assets/fonts/` | Literata and Public Sans, hosted with the site (SIL Open Font License) |

## How the site is built

GitHub Pages builds the site with Jekyll whenever `main` changes. Plain HTML pages are published as they are. Markdown files with front matter are rendered through `_layouts/doc.html`.

To preview the site on your own machine:

```sh
gem install github-pages
jekyll serve --baseurl /technicalWriter
```

Then open <http://localhost:4000/technicalWriter/>.

## Updating the PDF

The PDF is exported from the rendered guide, so the web page and the PDF always match. After you change the guide, run `jekyll serve`, open the guide in Chrome, and choose **File > Print > Save as PDF**. Save it over `writing/samples/Use_Git_and_GitHub_with_Xcode.pdf`.
