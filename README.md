# Assort Tools — Claude Code marketplace

Internal Claude Code plugins for the deployment team.

## Install the `mistag` audit command

In Claude Code, run:

```
/plugin marketplace add <OWNER>/<REPO>
/plugin install mistag@assort-tools
```

Then use it:

```
/mistag <org> <day>     e.g.  /mistag cva     or   /mistag 110 yesterday
```

On first run it creates the org registry and asks you to paste two credentials
(webhook URL + API key) from the 1Password item **"Mistag webhook"** — one time.
The finished spreadsheet opens automatically.

- No credentials are stored in this repo (placeholders only).
- Updates: push a commit here; teammates get it via `/plugin marketplace update assort-tools`.

See `plugins/mistag/` for the command and the bundled 220-org registry.
