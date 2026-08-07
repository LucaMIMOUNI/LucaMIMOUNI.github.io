# Portfolio

Static personal site — plain HTML, CSS and JavaScript. No build step, no framework,
nothing loaded from a CDN.

Audience: professors recruiting PhD students in robot learning. The site leads with
the work and the open questions it raises, not with a job title or a job search.

```
index.html               home: hero, About, Projects, CV, Contact
research/index.html      the position piece — what is open, and where I disagree
blog/index.html          machine learning blog index
blog/*.html              one post per write-up
projects/*.html          one write-up per project
freelance/index.html     freelance work, linked from the footer only
assets/css/style.css     the whole design system
assets/js/main.js        theme toggle, scroll reveal, active nav link
assets/js/mathjax/       vendored MathJax (tex-chtml + web fonts), see its README
assets/img/work/         figures
assets/files/            project reports and the CV
```

There are no includes: the nav and footer are copied into every page by hand, so a
navigation change touches all thirteen HTML files at once. Two page templates exist —
the home (`section.section` + `article.project`) and the write-up
(`article.post` → `.post-head` / `.post-body` / `.post-foot`). Everything else is a
variation on those.

## Adding a project

In `index.html`, copy an existing `<article class="project">` and repoint its
`<a class="project-media">` and title link. Then copy the closest file in `projects/`
and rewrite its `post-head` and `post-body`. Remember the `<head>`: title, description,
`og:*` and `twitter:*` are per-page and none of it is generated.

Cards in the **Other work** tier sit inside `.projects--secondary` and use `h4` titles,
because they are subordinate to the `h3` group heading above them. Cards in the main
tier use `h3`.

Figures that are plots or screenshots need `class="project-media project-media--fig"`
so they sit on a white plate and are never cropped or upscaled. Photographs use plain
`project-media`, which crops to fill. A card with no figure yet uses
`project-media project-media--placeholder`.

## The CV is served, and it carries personal details

`assets/files/luca-mimouni-cv.pdf` is linked from the CV section and from
`/research/`. **It contains a home address and a mobile number.** An earlier version
of this site deliberately served no CV for that exact reason. Anything under
`assets/` is fetchable by URL once the site is public, linked or not — so if those
details should not be public, strip them from the PDF before pushing, or remove the
file and the two links to it.

## Redirects

GitHub Pages has no server-side redirects. A moved page leaves a stub at the old path
with `<meta http-equiv="refresh">` and a `<link rel="canonical">` —
`projects/metropolis-hastings.html` is the working example.

## Viewing it

```console
python3 -m http.server 8000 --directory .
# → http://localhost:8000
```

Use the server rather than opening files directly: MathJax on the maths post loads its
web fonts over HTTP and behaves differently under `file://`.

## Still to fill in

- **The projects section no longer leads with robot learning.** The two pages that did
  (`bimanual-deformable`, `lerobot-so101`) were pulled before release — they are in
  history at `4193cad` and `e5b8d8c` if they come back. Until then the section opens on
  older academic work, which is not what the rest of the site is arguing.
- `research/index.html` carries TODOs where NDA material was cut, and four entries in
  its reading list have no link because the source deck cites them without one.
- Are the project repos public? A private one 404s for visitors while looking fine to
  you. Check in a private window.

## Deploying

Live at **https://lucamimouni.github.io**, served by GitHub Pages from `main` of
`LucaMIMOUNI/LucaMIMOUNI.github.io`. Because the repo is named `<user>.github.io`,
Pages is on by default — no Settings step, nothing to build.

```console
git add . && git commit -m "what changed" && git push
```

Live within a minute. The remote uses SSH.
