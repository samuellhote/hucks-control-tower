# Hucks Rollout Control Tower

Auto-refreshing installation dashboard for the Hucks 135-store ESL rollout.

## Live Dashboard

https://samuellhote.github.io/hucks-control-tower/

## Setup

1. Go to **Settings > Secrets and variables > Actions** in this repo
2. Add a secret named `CLICKUP_API_TOKEN` with your ClickUp personal API token
   - Get it from: ClickUp > Settings > Apps > API Token
3. Enable GitHub Pages: **Settings > Pages > Source: Deploy from a branch > main / root**
4. The dashboard auto-refreshes daily at 6 AM CT

## Manual Refresh

Go to **Actions > Refresh Hucks Control Tower > Run workflow** to trigger an immediate update.
