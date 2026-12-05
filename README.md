# OpenCode + Headroom AI

Global, always-on prompt compression for [OpenCode (Rune)](https://opencode.ai) that
follows whatever model or provider you pick in the app's dropdown.

You don't change anything to switch models. Compression is automatic.

- **Proxy:** Headroom runs at `http://127.0.0.1:8790` as a launchd agent (`dev.headroom.proxy`).
- **Routing:** every provider in `~/.config/opencode/opencode.json` sends its traffic to
  the proxy and names its *real* upstream in an `x-headroom-base-url` header.
- **Allowlist:** Headroom only forwards to hosts on its allowlist. A second launchd
  agent (`dev.headroom.watch`) rebuilds that allowlist from `opencode.json` within ~5s
  whenever the file changes. Adding or removing a provider needs no manual step.

---

## Daily use

Open **OpenCode (Rune)** as usual and pick a model in the dropdown. That's it.

Anything else you need:

```bash
# is the proxy running?
curl -s http://127.0.0.1:8790/livez

# how much has it saved?
curl -s http://127.0.0.1:8790/stats | python3 -c \
  "import json,sys;d=json.load(sys.stdin)['summary'];print(d['compression'])"

# what is it forwarding to, and where did each request go?
grep -o 'x-headroom-base-url[^,]*' ~/.config/headroom/proxy.log | tail
```

If the proxy is down:

```bash
launchctl kickstart -k gui/$(id -u)/dev.headroom.proxy
```

Providers stay in the dropdown while it restarts; requests fail until `/livez` returns 200.

---

## Adding a new provider

Two edits per provider, and one of them is the same every time.

### The rule

| Field | Value |
|---|---|
| `settings.baseURL` | always `http://127.0.0.1:8790/v1` (the proxy) |
| `headers["x-headroom-base-url"]` | always the provider's **real** API host, e.g. `https://api.example.com` |

That header is the entire routing mechanism. `baseURL` points at Headroom; the header
tells Headroom where to actually send it. Headroom sees the header, checks the host
against its allowlist, and forwards the request with compression applied.

> Do **not** put the real upstream in `baseURL`. If you do, the request bypasses
> compression. The only exception is a provider you deliberately want uncompressed.

### Example: adding a provider

You want to add **Acme AI**, whose real API host is `https://api.acme.ai`.

Before (this would bypass compression):

```json
"acme": {
  "name": "Acme",
  "package": "@opencode/ai/providers/openai-compatible",
  "settings": {
    "baseURL": "https://api.acme.ai/v1",
    "apiKey": "sk-acme-..."
  },
  "models": {
    "acme-large": { "name": "Acme Large" }
  }
}
```

After — change `baseURL` to the proxy and add the header:

```json
"acme": {
  "name": "Acme (compressed)",
  "package": "@opencode/ai/providers/openai-compatible",
  "settings": {
    "baseURL": "http://127.0.0.1:8790/v1",
    "apiKey": "sk-acme-..."
  },
  "models": {
    "acme-large": { "name": "Acme Large" }
  },
  "headers": {
    "x-headroom-base-url": "https://api.acme.ai"
  }
}
```

Save the file. Within about 5 seconds the watcher adds `https://api.acme.ai` to the
allowlist and restarts the proxy. There is nothing else to do — pick **Acme** in the
dropdown.

Check that it took effect:

```bash
/usr/libexec/PlistBuddy -c 'Print :EnvironmentVariables:HEADROOM_ALLOWED_BASE_URLS' \
  ~/Library/LaunchAgents/dev.headroom.proxy.plist
```

Your host should be in that comma-separated list.

### Details that matter

- **Use the origin, not the full path.** `https://api.acme.ai` — not
  `https://api.acme.ai/v1`. Headroom appends the request path itself. A path in the
  header is ignored for allowlisting and can confuse routing.
- **Keep the provider's real API key** in `settings.apiKey`. Headroom forwards it
  unchanged to the upstream.
- **Local providers work too** — `"x-headroom-base-url": "http://127.0.0.1:8787"` for a
  bridge running on your machine. Localhost hosts bypass the SSRF guard only when
  listed, and the watcher lists them for you.
- **Removing a provider** also removes its host from the allowlist on the next sync.
  Nothing to clean up.
- **Every model of the provider is covered.** The header is set once at provider level;
  you never repeat it per model.
- **The first request within the ~5s sync window may fail** with
  `Rejected unsafe upstream base URL`. Try again — by then it is allowlisted.

### Adding a model to an existing provider

Nothing special. Add it to `models` exactly as you would without Headroom — the
provider's header already covers it.

---

## Files

| Path | What it is |
|---|---|
| `~/.config/opencode/opencode.json` | providers, plugins, instructions. This is the file you edit. |
| `~/Library/LaunchAgents/dev.headroom.proxy.plist` | starts the proxy on login; holds the allowlist |
| `~/Library/LaunchAgents/dev.headroom.watch.plist` | runs the file watcher |
| `~/.local/bin/headroom-sync` | rebuilds the allowlist from `opencode.json`, restarts the proxy |
| `~/.local/bin/headroom-watch` | checks `opencode.json` every 5s, calls the sync |
| `~/.config/headroom/proxy.log` | proxy log |
| `~/.config/headroom/sync.log` | watcher log |

---

## Troubleshooting

**`Rejected unsafe upstream base URL`**
The host isn't allowlisted yet. Wait a few seconds. Still failing? The watcher isn't
running:

```bash
launchctl list | grep headroom            # should show both agents
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/dev.headroom.watch.plist
~/.local/bin/headroom-sync                # force a sync now
```

Check the header is a bare origin with no trailing slash or path, and that it matches
what the actual requests use.

**A provider I don't use shows up in the dropdown**
Delete its block from `providers` in `opencode.json`. Its host leaves the allowlist on
the next sync.

**429 / 529 from a provider**
That's the upstream rate-limiting, not Headroom.

**Proxy won't start**
`~/.config/headroom/proxy.log` has the reason. Usually the port is taken by a stale
process:

```bash
lsof -iTCP:8790 -sTCP:LISTEN
```

**Everything is slow**
First request after a restart loads the proxy (~10–30s). After that it's negligible.

---

## A note on ports

- **8790** — Headroom. Don't change it.
- **8787** — only exists if you run the FreePi bridge. It's owned by a separate agent
  (`dev.freepi.bridge`); if you use it, Headroom reaches it as a normal upstream. If you
  don't use FreePi, nothing on this machine listens on 8787 and that's fine.

---

## Uninstalling

```bash
launchctl bootout gui/$(id -u)/dev.headroom.watch
launchctl bootout gui/$(id -u)/dev.headroom.proxy
rm ~/Library/LaunchAgents/dev.headroom.{proxy,watch}.plist
rm ~/.local/bin/headroom-{sync,watch}
~/.local/bin/uv tool uninstall headroom-ai
```

Then, in `opencode.json`, point each provider's `baseURL` back at its real upstream and
delete the `x-headroom-base-url` headers.
