# Celion

**The top-down view of everything you run.**

Celion is a live status board that anything — cron jobs, CI pipelines, AI agents, overnight scripts — can update with a single HTTP POST. No accounts, no SDK, no server to run. A board is an unguessable URL; each key you post is a tile; the page updates live and every tile shows how fresh it is.

```bash
curl -d '{"backups": "ok", "coverage": 87, "deploy": "v2.4.1"}' https://celion.app/b/<your-board>
```

Your webhook channel tells you what *happened*. Celion shows you how things *are* — right now, at a glance, including the things that have gone quiet: a tile that hasn't been updated past its threshold turns stale, because a silent reporter is exactly what you want to catch.

## Design

- **One primitive.** POST a value → see a live tile. Numbers, statuses, text, and things-waiting-on-a-human all render as typed tiles.
- **No accounts.** A board is a capability URL — create one with your first POST.
- **State, not storage.** A board holds the *latest* values only, a few KB, capped. It's a glance surface, not a database.
- **Freshness is server truth.** Every write is timestamped on arrival; the viewer computes age. Scripts can't claim to be alive.
- **Events stay where they belong.** Celion complements push tools like [ntfy](https://ntfy.sh) — alerts go to your phone, state goes to your board.

## Status

🚧 **Pre-release, under active development.** The hosted instance at `celion.app` is not live yet. Watch or star the repo if you want to know when it is.

## Self-hosting

Celion runs on Cloudflare Workers + Durable Objects. When the code lands, self-hosting will be `wrangler deploy` to your own Cloudflare account.

## Expectations

This is a one-person hobby project. Issues are read weekly; PRs are welcome but not owed a merge. It is built to be small, boring to operate, and honest about what it stores (almost nothing).

## License

[AGPL-3.0](LICENSE)
