# Klaytic for Claude Code

One install gives Claude Code the Klaytic Hub connector and two small hooks.

## Install

In Claude Code (desktop app or terminal):

```
/plugin marketplace add KLAYTIC-CORP/klaytic-plugin
/plugin install klaytic@klaytic
```

Or from a shell: `claude plugin marketplace add KLAYTIC-CORP/klaytic-plugin` then `claude plugin install klaytic@klaytic`.
Then type `/mcp`, pick `plugin:klaytic:hub` and sign in with the address your invite went to. Claude Code shows
"Plugins can run code on your computer" first: this plugin runs only the two hooks described below.

Updates: `/plugin marketplace update klaytic`. If you added the connector by hand before, remove that copy
(`claude mcp remove klaytic`) so Claude doesn't see the Hub twice.

Without the plugin (connector only, no hooks): `claude mcp add --transport http klaytic https://harness.klaytic.com/mcp`.
The full setup steps are at https://harness.klaytic.com/setup.

## What it does

- **The connector** (`hub`): Claude reads your style pages, posts takes, reads your marks and builds finals on your
  Hub at harness.klaytic.com. You sign in once with `/mcp` → `plugin:klaytic:hub`.
- **The turn-start line**: when someone marks, notes or replies on the Hub, Claude's next turn starts with one line
  saying so. Nothing is said when nothing changed.
- **The three-stops gate**: before Claude runs a `curl` command, the Hub looks at it. When it would start a paid
  video render at a provider (Pika, Kie, Higgsfield, fal, Replicate) for your open batch, and the images or voices
  stop isn't approved yet, or the sample video isn't approved and the batch already has its sample clips, Claude Code
  asks you first and shows why. Images, voices and music are never stopped: they are what the stops approve.

## What goes to our server, and nothing else

- At the start of each turn: a call asking what's new. Nothing from your chat is sent.
- Before each `curl` command: the command text, so the Hub can tell whether it starts a video render. The Hub reads it
  once and does not keep it. Provider keys live in environment variables, so a command names `$PIKA_API_KEY`, not the
  key; never paste a key into a command.

## Turning it off

`/plugin` → klaytic → disable or uninstall. Nothing else on your computer is changed.

## Licence

For members of Klaytic, for their own projects. Not for copying, sharing or resale.
