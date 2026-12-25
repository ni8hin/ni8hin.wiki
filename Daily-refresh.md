<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/header-daily-refresh.svg" alt="Daily refresh" width="100%" />

[![Refresh profile](https://github.com/ni8hin/ni8hin/actions/workflows/refresh-profile.yml/badge.svg)](https://github.com/ni8hin/ni8hin/actions/workflows/refresh-profile.yml)

The workflow `.github/workflows/refresh-profile.yml` runs every day at **01:37 UTC (07:07 IST)**, and you can run it any time.

## Run it now

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/steps.svg" alt="Open the Actions tab, pick Refresh profile, click Run workflow twice." width="100%" />

It takes about a minute. GitHub caches images for a few minutes, so refresh your profile once if it still looks old.

## What it does

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/pipeline.svg" alt="At 01:37 UTC job 1 updates the video and article lists. Job 2 runs even if a feed fails: it copies the current images, picks 4 repos, draws the Activity and video cards, and publishes to the output branch." width="100%" />

The video, article and project lists live between `<!-- YOUTUBE:START -->`, `<!-- ARTICLES:START -->` and `<!-- PROJECTS:START -->` markers in the README. Don't remove them.

## Notes

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/notes.svg" alt="Permissions: only GitHub's built-in GITHUB_TOKEN with contents: write. If nothing changes, the run simply doesn't commit." width="100%" />
