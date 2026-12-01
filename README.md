# creo-uptime

An outside uptime check for [itscreo.com](https://itscreo.com), run by GitHub Actions every 5 minutes. The site's edge Worker has a daily request allowance, so most runs make 3 Worker requests and the full runs 5.

Each run checks:

- `/` and `/stock/AAPL` answer 200 with their expected content (every run), and so do `/superinvestors`, `/portfolio`, `/pricing` and `/v1/tape` (the :00 and :30 runs and hand runs);
- every component in `/v1/status` is operational, idle or disabled;
- a database-backed read (`/v1/alerts` with a cursor past every alert) answers 200, not 503;
- the site is served through Cloudflare and its TLS certificate has at least 14 days left.

A failing check is retried once after 30 seconds. If it fails again, the run fails (which emails the repository's watchers) and comments on the open issue labelled `uptime`. Only a separate 1-minute probe opens that issue, after two failed probes in a row, so an outage never gets two. Whichever check sees recovery first closes it.

To run it by hand: Actions → Uptime → Run workflow. The `origin` input can point at a path that fails (for example `https://itscreo.com/__uptime_drill`) to test the alert.

A second workflow, Keepalive, commits a one-line `HEARTBEAT` file once a month, because GitHub turns off scheduled workflows in a public repository after 60 days without activity.

Schedules: light runs at 5–25 and 35–55 past the hour (every 5 minutes), full runs at :00 and :30, Keepalive on the 1st of each month.
