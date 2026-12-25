<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/header-customising.svg" alt="Customising" width="100%" />

Make changes on a branch and open a pull request. Don't commit straight to `main`.

## Quick reference

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/customise-ref.svg" alt="Where to make common changes: stack icons, footer links, video count, Shorts, articles feed, project count, hiding a repo, banner text." width="100%" />

## Stack icons

1. Add a 48px tile to `assets/stack/`, for example `assets/stack/helm.svg`. Copy an existing tile and swap the logo path.
2. Add it to the stack row in `README.md`, linked to the tool's docs:
   ```html
   <a href="https://helm.sh/docs/"><img src="assets/stack/helm.svg" width="38" height="38" alt="Helm" title="Helm" /></a>
   ```

## Footer links

Footer icons live in `assets/links/` (40px tiles in brand colours). Add a tile, then add a link to the footer row in `README.md`.

If an icon change doesn't show, rename the file. GitHub caches images by name.

## Videos

- **How many:** change `max_post_count` in the YouTube step and `--count` in the *Render video cards* step. Keep them equal.
- **Include Shorts:** in both places, replace the `playlist_id=UULF…` feed with the channel feed:
  `https://www.youtube.com/feeds/videos.xml?channel_id=UCxyFLwNkmDEi4dkEWE6VyFA`

## Articles

Change `feed_list` in the *Latest articles* step if the site's feed URL changes. `max_post_count` sets how many are shown.

## Projects

- **How many:** change `--count 4` in the *Pick and render featured projects* step.
- **Hide a repo:** add its name to `SKIP` in `.github/scripts/render_projects.py`.
- **Better tiles:** give each repo a one-line description in its **About** section. Tiles show it on the next run; repos without one show "Updated <date>".

## Colours

The Monsoon palette:

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/palette.svg" alt="Monsoon palette: background #06101a, panel #0c1c2a, aqua #4fe3d0, green #8bd17c, amber #f2c36b." width="100%" />

The scripts set colours near the top of each file (`THEMES` in `render_stats.py`). The banner colours are inside the four `assets/banner-*.svg` files.

## Banner text

The tagline and role appear in all four banner files (desktop and phone, dark and light). Edit the same text in each.
