# Sudalaimani M — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS, and vanilla JavaScript. No build step or external JavaScript dependencies are required.

## Files

Keep these files together in the same project root:

- `index.html` — portfolio page
- `style.css` — layout, colors, and responsive styling
- `main.js` — mobile navigation and footer year
- `profile.jpg` — supplied portrait photo
- `resume.pdf` — original uploaded resume PDF

There are no image, assets, or other subfolders. All local file references use relative paths.

## Run locally

Open `index.html` in a browser, or run a local static server from this directory:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Resume

Both resume links point to `./resume.pdf` and use the browser's download attribute. The included `resume.pdf` is the original supplied PDF.

## Deploy

For Vercel, import this project and leave the framework preset as **Other**. Set the project root to this directory; no build command or output directory is needed for this static site. The deployed resume should be available at `/resume.pdf`.

## Content accuracy

Portfolio content is based on the supplied resume. No additional job history, qualifications, project outcomes, dates, or contact details have been added.
