# creo-uptime

An outside uptime check for [itscreo.com](https://itscreo.com), run by GitHub Actions every 5 minutes.

Each run checks:

- `/`, `/stock/AAPL`, `/superinvestors`, `/portfolio`, `/pricing` and `/v1/tape` answer 200 with their expected content;
- every component in `/v1/status` is operational, idle or disabled;
- a database-backed read (`/v1/alerts` with a cursor past every alert) answers 200, not 503;
- the site is served through Cloudflare and its TLS certificate has at least 14 days left.

A failing check is retried once after 30 seconds. If it fails again, the run fails and opens an issue labelled `uptime` (or comments on the open one). The next passing run closes it.

To run it by hand: Actions → Uptime → Run workflow. The `origin` input can point at a path that fails (for example `https://itscreo.com/__uptime_drill`) to test the alert.

A second workflow, Keepalive, commits a one-line `HEARTBEAT` file once a month, because GitHub turns off scheduled workflows in a public repository after 60 days without activity.
