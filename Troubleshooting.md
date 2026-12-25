<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/header-troubleshooting.svg" alt="Troubleshooting" width="100%" />

## Quick fixes

<img src="https://raw.githubusercontent.com/ni8hin/ni8hin/main/assets/wiki/trouble.svg" alt="Quick fixes: broken image after a run, videos not updating, stale stats, stopped workflow, base branch modified, deleted output branch." width="100%" />

## Details

### An image is broken right after a run

GitHub's file server can serve the previous version, or nothing, for a few minutes after the `output` branch changes. Wait a moment and refresh.

A hard refresh (Ctrl+Shift+R, or Cmd+Shift+R on Mac) skips your browser's copy.

### Videos stopped updating

YouTube sometimes refuses requests from GitHub's servers with **HTTP 503**. When that happens the run still succeeds: the video step logs a warning, and the cards keep the previous day's videos. It usually clears on a later run. To check, open the latest run in **Actions** and look for a warning on *Latest YouTube videos* or *Render video cards*.

### Stats or projects look old

Open **Actions** and check the latest **Refresh profile** run. If it failed, open the failed step to see why, then use **Run workflow** to try again.

### The workflow stopped running on its own

GitHub pauses scheduled workflows in repos with no activity for 60 days. The video step makes a small keep-alive commit to prevent that. If it does get paused, open **Actions**, select **Refresh profile** and click **Enable workflow**.

### A PR won't merge: "Base branch was modified"

The refresh bot committed to `main` at the same moment. Try the merge again.

### The `output` branch was deleted

Run the workflow once. It recreates the branch and all the images.
