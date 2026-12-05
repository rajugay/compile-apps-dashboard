# Compile Apps — Online Build Dashboard

Static GitHub Pages dashboard for the **public** repo `rajugay/Compile-apps`.
This repo contains **only the UI** — no project source, no APKs, no secrets.

For build triggering, the dashboard optionally asks for a GitHub Personal Access Token in the browser and stores it only in that browser's localStorage. Project/runs/artifact reads work without a token because the target repo is public. It talks directly to `api.github.com`.

Live site: https://rajugay.github.io/compile-apps-dashboard/
