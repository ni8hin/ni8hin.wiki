<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/header-how-it-works.svg" alt="How it works" width="100%" />

## Files

```
README.md                         the profile page
assets/
  banner-dark.svg, banner-light.svg              desktop banner
  banner-mobile-dark.svg, banner-mobile-light.svg  phone banner (screens up to 600px)
  stack/                          tech stack icons (48px tiles)
  links/                          footer icons (40px tiles)
  wiki/                           images used by this wiki
.github/
  workflows/refresh-profile.yml   the daily refresh
  scripts/render_stats.py         Activity card
  scripts/render_videos.py        video cards
  scripts/render_projects.py      project tiles and their README links
```

## Branches

- **`main`**: the README and everything above. Changes go through a pull request.
- **`output`**: images the workflow generates each day (`stats-*.svg`, `video-1..3.svg`, `project-1..4.svg`). The workflow rebuilds this branch from scratch on every run, so it has no history and is never merged. The README loads images from it.

Don't delete the `output` branch. If it does get deleted, run the workflow once to recreate it.

## The pieces together

```mermaid
flowchart TB
  subgraph main [main branch]
    R[README.md]
    AS[assets/: banners, stack and link icons]
    WFF[.github/: workflow and scripts]
  end
  subgraph output [output branch, rebuilt daily]
    S[stats-dark.svg / stats-light.svg]
    V[video-1..3.svg]
    PJ[project-1..4.svg]
  end
  WFF -->|runs daily| output
  WFF -->|rewrites link blocks| R
  R -->|loads| AS
  R -->|loads| output
```

## How the README shows generated images

The README points at files on the `output` branch, for example:

```
https://raw.githubusercontent.com/ni8hin/ni8hin/output/stats-dark.svg
```

Project tile links end in `?v=<date>-<repo>` so GitHub can't show yesterday's tile next to today's link.

## Things GitHub does that shaped the design

- **`<picture>` can't sit inside a link.** GitHub rewrites it, the link is lost, and clicking opens the image. Clickable images use a plain `<a><img></a>`.
- **Generated images given both a pixel `width` and `height` get a grey placeholder background.** The project tiles set neither and size themselves from the SVG.
- **Tables shrink to fit their text**, which squashes icons. The stack and footer rows are plain paragraphs.
- **Dark and light mode** use `<picture>` with `prefers-color-scheme`. Tiles and cards use a dark panel that works on both.
