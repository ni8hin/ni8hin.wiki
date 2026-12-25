<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/header-how-it-works.svg" alt="How it works" width="100%" />

Your profile is built from two branches. `main` holds what you edit; `output` holds the images the workflow draws every morning.

## Files

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/tree.svg" alt="Repository files: README.md; assets with banners, stack, links and wiki images; .github with the workflow and three scripts." width="100%" />

## Branches

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/branches.svg" alt="main holds the README, assets and workflow and changes through pull requests. output holds the images the workflow draws each morning; never delete it." width="100%" />

## How it fits together

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/pieces.svg" alt="The workflow in .github on main draws the images on the output branch each day, and README.md loads them." width="100%" />

The README points at files on the `output` branch, for example:

```
https://raw.githubusercontent.com/ni8hin/ni8hin/output/stats-dark.svg
```

Project tile links end in `?v=<date>-<repo>` so GitHub never shows yesterday's tile next to today's link.

## GitHub quirks

These four behaviours shaped how the README is built.

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/quirks.svg" alt="No picture element inside links; images with both a pixel width and height get a grey placeholder; tables shrink to fit their text; dark and light mode use picture with prefers-color-scheme." width="100%" />
