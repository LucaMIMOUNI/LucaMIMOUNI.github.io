# Portfolio

Static personal site — plain HTML, CSS and JavaScript. No build step, no dependencies.

```
index.html              landing page: hero, About, Projects, CV, Contact
projects/*.html         one write-up per project, linked from the project cards
assets/css/style.css    design system (colours, layout, dark mode, write-up styles)
assets/js/main.js       theme toggle, scroll reveal, active nav link
assets/img/work/        project images (Notion page + smart_immo/plots)
assets/files/*-report.pdf  one report per project that has one, named after its page
```

## Adding a project

Two edits. In `index.html`, copy an existing `<article class="project">` and point
its `<a class="project-media">` and `<h3><a>` at the new page. Then copy the
closest-matching file in `projects/` and rewrite its `post-head` and `post-body`.
The write-ups were first generated from a script kept outside the repo — they are
plain files now, so edit them directly.

## Viewing it

Open `index.html` in a browser, or serve the folder:

```console
python3 -m http.server 8000 --directory .
# → http://localhost:8000
```

## Editing

All content lives in `index.html`, top to bottom in reading order: hero, About,
Projects, CV, Contact. Colours and spacing are CSS variables at the top of
`style.css` — change `--accent` and the whole site follows.

**Projects** are one `<article class="project">` each, newest first. The pattern is:
image, title, `<span class="when">` date, keywords (`ul.tags`, keep it to two or
three — language plus the mathematics, plus ROS 2 where it applies), a short
paragraph, then a `<details class="more">` block holding the longer explanation
and any extra figures. Where a repo exists, the GitHub link sits in a
`p.project-links` above the fold, not inside the disclosure.

Figures that are plots or screenshots need `class="project-media project-media--fig"`
so they sit on a white plate and are never cropped or upscaled. Photographs use
plain `project-media`, which crops to fill.

**No CV file is served.** The downloadable CV was removed deliberately — the PDF
carries a home address, and anything under `assets/` is fetchable by URL once the
site is public, linked or not. The copy now lives at `../cv.pdf`, outside this
folder. Section 03 is the CV, in HTML, with no contact details in it.

## Still to fill in

- **Are the five project repos public?** A private one 404s for visitors while
  looking fine to you, since you're logged in. Check in a private window.
- **Emails**: PhD enquiries go to `luca.mimouni.phd@gmail.com`, freelance to
  `luca.findjob@gmail.com`. The Notion page also lists
  `luca.mimouni.Recherche.emploi@gmail.com` and `luca.mimouni@gmail.com`.

## Deploying

Live at **https://lucamimouni.github.io**, served by GitHub Pages from `main` of
`LucaMIMOUNI/LucaMIMOUNI.github.io`. Because the repo is named `<user>.github.io`,
Pages is on by default — there is no Settings step and nothing to build.

Publishing an update is just:

```console
git add . && git commit -m "what changed" && git push
```

It goes live within a minute. The remote uses SSH (`git@github.com:...`); HTTPS
would ask for a password, which GitHub no longer accepts.
