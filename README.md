# Compile Apps — Online Build Dashboard

Static GitHub Pages dashboard for the **public** repo `rajugay/Compile-apps`.
This repo contains **only the UI** — no project source, no APKs, no secrets.

For build triggering, the dashboard optionally asks for a GitHub Personal Access Token in the browser and stores it only in that browser's localStorage. Project/runs/artifact reads work without a token because the target repo is public. It talks directly to `api.github.com`.

Live site: https://rajugay.github.io/compile-apps-dashboard/

## Use with your own GitHub account

Click **Login with GitHub → Run build** — it opens GitHub's own login page and the manual workflow page. Each user logs in with their own account; no shared token is used. Users without write access to `rajugay/Compile-apps` can **Fork to my account** and build in their own fork. For triggering directly from the dashboard UI, each user enters their own PAT in the browser (stored only locally).

## Build in the logged-in user's own account

Use **Build in my own account (fork + build)**: after saving your own GitHub token in the browser, the dashboard creates `<your-user>/Compile-apps` if needed and triggers the build in **your** fork. Source and APK artifacts stay in your account. If Actions are disabled in the new fork, enable them in the fork's Settings → Actions and retry.
