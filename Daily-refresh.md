<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/header-daily-refresh.svg" alt="Daily refresh" width="100%" />

[![Refresh profile](https://github.com/ni8hin/ni8hin/actions/workflows/refresh-profile.yml/badge.svg)](https://github.com/ni8hin/ni8hin/actions/workflows/refresh-profile.yml)

The workflow `.github/workflows/refresh-profile.yml` runs every day at **01:37 UTC (07:07 IST)**. You can also run it any time.

## Run it now

1. Open the repo's **Actions** tab.
2. Pick **Refresh profile**.
3. Click **Run workflow**, then **Run workflow** again.

It takes about a minute. GitHub caches images for a few minutes, so refresh your profile once if it still looks old.

## What it does

```mermaid
flowchart TB
  A([01:37 UTC or Run workflow]) --> J1
  subgraph J1 [Job 1: Videos and articles]
    Y[YouTube feed to YOUTUBE block] --> AR[RSS feed to ARTICLES block]
  end
  J1 --> J2
  subgraph J2 [Job 2: Stats, video and project cards]
    direction TB
    K[Copy current images as fallback] --> PR[Pick 4 repos, draw tiles, update PROJECTS block]
    PR --> ST[Draw Activity card] --> VC[Draw video cards] --> PUB[Publish to output branch]
  end
```

Job 2 runs even if a feed in job 1 fails, so one unreachable source never stops the rest.

**Job 1: Videos and articles**

1. Reads your long-form uploads feed and writes the 3 newest videos into the README between `<!-- YOUTUBE:START -->` and `<!-- YOUTUBE:END -->`.
2. Reads `ni8hin.com/rss.xml` and writes the 3 newest posts between `<!-- ARTICLES:START -->` and `<!-- ARTICLES:END -->`.

**Job 2: Stats, video and project cards** (runs after job 1, even if a feed failed)

1. Copies today's `output` images as a starting point, so anything that can't be refreshed keeps its last good version.
2. Picks your 4 most recently updated public repos, skipping forks, archived repos and this repo. It draws a tile for each and rewrites the links between `<!-- PROJECTS:START -->` and `<!-- PROJECTS:END -->`.
3. Draws the Activity card from your public GitHub contributions.
4. Draws the 3 video cards from the same YouTube feed.
5. Publishes everything to the `output` branch.

## Permissions

The workflow only uses GitHub's built-in `GITHUB_TOKEN` with `contents: write`. There are no personal tokens or secrets.

## If nothing changes

A run only commits when something is new. A successful run with no commit just means there were no new videos, posts or project changes that day.
