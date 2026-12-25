<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/banner-mobile-dark.svg" />
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/banner-mobile-light.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/banner-light.svg" />
  <img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/banner-dark.svg" alt="ni8hin: Code. Cloud. Create. Conquer." width="100%" />
</picture>

[![Refresh profile](https://github.com/ni8hin/ni8hin/actions/workflows/refresh-profile.yml/badge.svg)](https://github.com/ni8hin/ni8hin/actions/workflows/refresh-profile.yml)

This wiki documents [github.com/ni8hin](https://github.com/ni8hin): the profile page and the automation behind it. Most of the page updates itself every morning. The rest is a handful of files edited by hand, always through a pull request.

## Start here

<table>
<tr>
<td width="50%" valign="top">

**[How it works](How-it-works)**<br/>
Files, branches, and how the generated images reach the page.

</td>
<td width="50%" valign="top">

**[Daily refresh](Daily-refresh)**<br/>
What runs every morning, and how to run it right now.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Customising](Customising)**<br/>
Icons, links, feeds, counts and the Monsoon colours.

</td>
<td width="50%" valign="top">

**[Troubleshooting](Troubleshooting)**<br/>
Broken images, stale sections and failed runs.

</td>
</tr>
</table>

## What's on the profile

| Section | Comes from | Updates |
|---|---|---|
| Banner | `assets/banner-*.svg` | By hand |
| Intro and stack icons | `README.md`, `assets/stack/` | By hand |
| Latest videos | YouTube uploads feed (long-form only) | Daily |
| Latest writing | [ni8hin.com/rss.xml](https://ni8hin.com/rss.xml) | Daily |
| Projects | The 4 most recently updated public repos | Daily |
| Activity | GitHub contribution data (public activity) | Daily |
| Footer links | `README.md`, `assets/links/` | By hand |

## At a glance

```mermaid
flowchart LR
  YT[YouTube feed] --> WF
  RSS[ni8hin.com RSS] --> WF
  GH[GitHub API] --> WF
  WF[Daily workflow<br/>07:07 IST] -->|links and lists| MAIN[main: README.md]
  WF -->|SVG images| OUT[output branch]
  MAIN --> P[github.com/ni8hin]
  OUT --> P
```
