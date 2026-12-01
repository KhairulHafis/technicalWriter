# Technical writing portfolio

Source for the technical writing portfolio of Muhammad Khairul Hafis Bin Hussain.

**Live site:** <https://khairulhafis.github.io/technicalWriter/>

## What's here

| Path | Contents |
|---|---|
| `index.html` | Home page |
| `writing/index.html` | Writing samples page |
| `experience/index.html` | Experience and education |
| `about/index.html` | About, skills and current project |
| `writing/xcode-git-guide.md` | The guide *Use Git and GitHub with Xcode*, written in Markdown |
| `writing/samples/` | PDF exports of the writing samples |
| `_layouts/` | Page templates: `default.html` for every page, `doc.html` for Markdown documents |
| `_includes/` | The header with navigation and the footer, shared by every page |
| `assets/css/site.css` | Styles for the whole site |
| `assets/fonts/` | Literata and Public Sans, hosted with the site (SIL Open Font License) |
| `assets/img/` | Preview images of each writing sample |

## How the site is built

GitHub Pages builds the site with Jekyll whenever `main` changes. Every page uses `_layouts/default.html`, which adds the shared header and footer. Markdown documents use `_layouts/doc.html`, which adds a contents list built from the page's headings.

To preview the site on your own machine:

```sh
gem install github-pages
jekyll serve --baseurl /technicalWriter
```

Then open <http://localhost:4000/technicalWriter/>.

## Updating the PDF

The PDF is exported from the rendered guide, so the web page and the PDF always match. After you change the guide, run `jekyll serve`, open the guide in Chrome, and choose **File > Print > Save as PDF**. Save it over `writing/samples/Use_Git_and_GitHub_with_Xcode.pdf`.
