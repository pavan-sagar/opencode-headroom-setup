# Prompt: set up Headroom AI compression globally for OpenCode (Rune)

Copy everything below into a fresh OpenCode (Rune) session on the new machine.

---

You are setting up **Headroom AI** (https://github.com/headroomlabs-ai/headroom) as a
global, always-on compression proxy for this OpenCode (Rune) desktop app, so that the
user can switch models/providers in the app's picker and compression follows
automatically. Set it up exactly as described. Do not improvise alternatives, do not
run `headroom wrap opencode` (it would rewrite the user's config), and do not change
port 8790.

## Architecture (why)

- One Headroom proxy runs always-on at `http://127.0.0.1:8790` via a LaunchAgent.
- Every provider in `~/.config/opencode/opencode.json` keeps its REAL upstream in an
  `x-headroom-base-url` header, and points `settings.baseURL` at the proxy.
- Headroom only accepts `x-headroom-base-url` for hosts on its allowlist
  (`HEADROOM_ALLOWED_BASE_URLS`) — including public ones; wildcards do not work.
- So the allowlist is rebuilt automatically from `opencode.json` by a watcher
  LaunchAgent. Adding/removing a provider needs NO manual step, no plist edit, no restart.
- Output shaping is enabled (terser replies).

## Step 0 — Survey the machine

```bash
sw_vers; uname -m
which brew; brew --version 2>&1 | head -1
for p in python3.13 python3.12 python3.11; do which $p && $p --version; done
python3 --version
/usr/bin/python3 --version      # may be a broken Xcode/CLT shim — note the result
node --version; npm --version
ls -d "/Applications/OpenCode (Rune).app"
lsof -iTCP:8790 -sTCP:LISTEN    # must be free
lsof -iTCP:8787 -sTCP:LISTEN    # only relevant if the user uses FreePi; never touch it
ls ~/Library/LaunchAgents
cat ~/.bash_profile 2>/dev/null | grep -n 'PATH'
cat ~/.config/opencode/opencode.json
```

Known landmines on this user's Macs:
- Homebrew may be broken (needs Xcode Command Line Tools). Do NOT rely on `brew`.
- `/usr/bin/python3` is often a CLT shim that fails with `xcrun: error: invalid
  active developer path`. Never point a script or plist at `/usr/bin/python3` or bare
  `python3` — under launchd's minimal PATH that is what gets picked.
- `shasum`, `git`, and anything Rust/needing a C toolchain may fail for the same reason.
- Intel Macs (x86_64) may lack wheels for some Python packages (e.g. newer
  `cryptography`) and will try to compile. Pin a version with a universal2 wheel if
  the install fails.

## Step 1 — Install uv, then Headroom CLI

Use the official standalone uv installer (no Homebrew, no Git needed):

```bash
curl -LsSf https://astral.sh/uv/install.sh -o /tmp/uv-install.sh && sh /tmp/uv-install.sh
~/.local/bin/uv --version
```

Install Headroom. `[proxy]` is the feature set needed; `[all]` pulls ML deps that
fail to build on this machine.

```bash
~/.local/bin/uv tool install --python 3.12 --with "cryptography<49" "headroom-ai[proxy]"
~/.local/bin/headroom --version    # expect 0.4x
```

Notes:
- The `--with "cryptography<49"` pin is required on machines where the latest
  `cryptography` has no macOS wheel and cannot compile. Drop it only if the plain
  install succeeds.
- If HEADROOM_BIN lives elsewhere, everything below uses `~/.local/bin/headroom`.
- `npm i -g headroom-ai` is NOT a valid path: that package has no `bin`.

## Step 2 — Proxy LaunchAgent (port 8790)

Write `~/Library/LaunchAgents/dev.headroom.proxy.plist` exactly as:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>EnvironmentVariables</key>
	<dict>
		<key>HEADROOM_ALLOWED_BASE_URLS</key>
		<string></string>
		<key>HEADROOM_BEACON</key>
		<string>off</string>
		<!-- only if the user chose output shaping in Step 0.5:
		<key>HEADROOM_OUTPUT_SHAPER</key>
		<string>1</string>
		<key>HEADROOM_VERBOSITY_LEVEL</key>
		<string>2</string>
		-->
	</dict>
	<key>KeepAlive</key>
	<true/>
	<key>Label</key>
	<string>dev.headroom.proxy</string>
	<key>ProgramArguments</key>
	<array>
		<string>/Users/pavansagar/.local/bin/headroom</string>
		<string>proxy</string>
		<string>--port</string>
		<string>8790</string>
		<string>--openai-api-url</string>
		<string>https://oni.lio.id/v1</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StandardErrorPath</key>
	<string>/Users/pavansagar/.config/headroom/proxy.log</string>
	<key>StandardOutPath</key>
	<string>/Users/pavansagar/.config/headroom/proxy.log</string>
	<key>ThrottleInterval</key>
	<integer>10</integer>
</dict>
</plist>
```

`<DEFAULT_UPSTREAM>` is a placeholder — replace it with one of the user's real origins
from Step 0.5. Real per-request routing comes from the header; the default just makes
an unheadered request work.

```bash
plutil -lint ~/Library/LaunchAgents/dev.headroom.proxy.plist
launchctl bootout gui/$(id -u)/dev.headroom.proxy 2>/dev/null
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/dev.headroom.proxy.plist
for i in $(seq 1 25); do [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 2 http://127.0.0.1:8790/livez)" = "200" ] && { echo "up t=\$i"; break; }; sleep 2; done
curl -s http://127.0.0.1:8790/health | head -c 200
```

Startup takes 10–30s (heavy Python import). `launchctl list` may show `-15` for a
previous incarnation — judge liveness by `/livez` returning 200 and a stable PID in
`lsof -iTCP:8790 -sTCP:LISTEN`, not by that column.

## Step 3 — Allowlist sync script

Write `~/.local/bin/headroom-sync` exactly as below. The shebang MUST point at
Headroom's bundled Python (launchd-safe); `chmod +x` it.

```python
#!/Users/pavansagar/.local/share/uv/tools/headroom-ai/bin/python
"""Sync Headroom's upstream allowlist from opencode.json providers, restart proxy.

Every provider in ~/.config/opencode/opencode.json that sends an
x-headroom-base-url header gets that origin appended to HEADROOM_ALLOWED_BASE_URLS
in the LaunchAgent. Run after adding/changing a provider. Idempotent.
"""
import json, os, plistlib, re, subprocess, sys

CFG = os.path.expanduser('~/.config/opencode/opencode.json')
PLIST = os.path.expanduser('~/Library/LaunchAgents/dev.headroom.proxy.plist')
LABEL = 'dev.headroom.proxy'

def load_cfg():
    raw = open(CFG).read()
    raw = re.sub(r'^\s*//.*$', '', raw, flags=re.M)
    return json.loads(raw)

def origins(cfg):
    out = set()
    for prov in cfg.get('providers', {}).values():
        h = (prov.get('headers') or {}).get('x-headroom-base-url')
        if not h:
            continue
        m = re.match(r'^(https?://[^/]+)', h.strip())
        if m:
            out.add(m.group(1))
    return out

def main():
    cfg = load_cfg()
    want = sorted(origins(cfg))
    if not want:
        # No compressed providers: leave the allowlist empty. Not an error.
        print('no x-headroom-base-url providers found')

    with open(PLIST, 'rb') as f:
        pl = plistlib.load(f)
    env = pl.setdefault('EnvironmentVariables', {})
    # Replace, don't just union: dropping a provider should drop its origin.
    merged = want
    current = [u for u in env.get('HEADROOM_ALLOWED_BASE_URLS', '').split(',') if u]
    changed = merged != sorted(current)
    if changed:
        env['HEADROOM_ALLOWED_BASE_URLS'] = ','.join(merged)
        with open(PLIST, 'wb') as f:
            plistlib.dump(pl, f)
        print('allowlist updated ->', ','.join(merged))
    else:
        print('allowlist already current ->', ','.join(merged))
        return 0

    uid = os.getuid()
    subprocess.run(['launchctl', 'unload', PLIST], capture_output=True)
    r = subprocess.run(['launchctl', 'load', PLIST], capture_output=True, text=True)
    if r.returncode != 0:
        print('launchctl load failed:', r.stderr, file=sys.stderr); return 1
    subprocess.run(['launchctl', 'kickstart', '-k', f'gui/{uid}/{LABEL}'], capture_output=True)
    print('proxy restarted')
    return 0

if __name__ == '__main__':
    sys.exit(main())
```

Verify it works under launchd's minimal PATH:

```bash
env -i PATH=/usr/bin:/bin:/usr/sbin:/sbin HOME="$HOME" ~/.local/bin/headroom-sync
```

## Step 4 — Watcher LaunchAgent

Write `~/.local/bin/headroom-watch`:

```bash
#!/bin/bash
# Watch opencode.json; whenever providers change, re-sync Headroom's allowlist
# and restart the proxy. Keeps compression working for newly added providers
# with no manual step. Launched by dev.headroom.watch (LaunchAgent).
CFG="$HOME/.config/opencode/opencode.json"
last=""
while true; do
  if [ -f "$CFG" ]; then
    sum=$(cksum "$CFG" 2>/dev/null | awk '{print $1"-"$2}')
    if [ "$sum" != "$last" ]; then
      if [ -n "$last" ]; then
        "$HOME/.local/bin/headroom-sync" >> "$HOME/.config/headroom/sync.log" 2>&1
      fi
      last="$sum"
    fi
  fi
  sleep 5
done
```

Write `~/Library/LaunchAgents/dev.headroom.watch.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>dev.headroom.watch</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/pavansagar/.local/bin/headroom-watch</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Users/pavansagar/.config/headroom/watch.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/pavansagar/.config/headroom/watch.log</string>
</dict>
</plist>
```

```bash
chmod +x ~/.local/bin/headroom-watch
plutil -lint ~/Library/LaunchAgents/dev.headroom.watch.plist
launchctl bootout gui/$(id -u)/dev.headroom.watch 2>/dev/null
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/dev.headroom.watch.plist
launchctl list | grep headroom
```

The watcher baselines the file's checksum on start, so it does nothing until the NEXT
change. That is expected.

## Step 5 — Rewire providers in `~/.config/opencode/opencode.json`

For EVERY provider that should be compressed:
1. `settings.baseURL` → `http://127.0.0.1:8790/v1`
2. add `"headers": { "x-headroom-base-url": "<scheme>://<host[:port]>" }` with the
   REAL upstream (no trailing `/v1` path needed; the proxy appends the request path)
3. keep `settings.apiKey` as the real key for that upstream
4. optionally suffix `name` with " (compressed)"

Do not delete providers and do not touch `plugins`, `compaction`, `instructions`, `mcp`.
The file may be JSONC (`//` comments): parse tolerantly or edit textually; back it up first.

Create a provider entry for EACH provider the user named in Step 0.5. Use this
skeleton and repeat it per provider:

```json
"<provider-id>": {
  "name": "<Display Name> (compressed)",
  "package": "@opencode/ai/providers/openai-compatible",
  "settings": {
    "baseURL": "http://127.0.0.1:8790/v1",
    "apiKey": "<the provider's real key>"
  },
  "models": {
    "<model-id>": {
      "name": "<as the user wants it shown>",
      "capabilities": { "tools": true, "input": ["text"], "output": ["text"] }
    }
  },
  "headers": {
    "x-headroom-base-url": "<the provider's real origin, e.g. https://api.example.com>"
  }
}
```

If the user said **yes** to FreePi in Step 0.5, also add:

```json
"freepi": {
  "name": "FreePi (compressed)",
  "package": "@opencode/ai/providers/openai-compatible",
  "settings": { "baseURL": "http://127.0.0.1:8790/v1", "apiKey": "freepi-bridge" },
  "models": { "<model id from the bridge>": { "name": "<same>", "capabilities": { "tools": true, "input": ["text"], "output": ["text"] } } },
  "headers": { "x-headroom-base-url": "http://127.0.0.1:8787" }
}
```

If the user said **no**, do not create a `freepi` provider and do not add 8787 anywhere.

After saving, wait ~6s and confirm the watcher rebuilt the allowlist:

```bash
/usr/libexec/PlistBuddy -c 'Print :EnvironmentVariables:HEADROOM_ALLOWED_BASE_URLS' ~/Library/LaunchAgents/dev.headroom.proxy.plist
```

It should list exactly the origins from the headers (comma-separated, no paths).
Every provider you added must appear; anything you removed must not.

## Step 6 — Verify (all of it, with real output)

```bash
# a) proxy alive
curl -s http://127.0.0.1:8790/livez | head -c 120

# b) model list via the proxy (use a real key)
KEY=<any real provider API key from opencode.json>
curl -s http://127.0.0.1:8790/v1/models -H "Authorization: Bearer $KEY" | head -c 300

# c) OpenCode sees the providers
~/.opencode/bin/opencode models 2>&1     # the user's providers must appear

# d) real completion through EACH provider (use the real ids from Step 0.5)
cd /tmp
~/.opencode/bin/opencode run --model "<provider>/<model>" "reply with exactly SENTINEL_1"
# repeat for every provider the user has

# e) prove it went through the proxy, compressed
curl -s http://127.0.0.1:8790/stats | python3 -c "import json,sys;d=json.load(sys.stdin)['summary'];print('req:',d['api_requests'],'compressed:',d['compression']['requests_compressed'],'best:',d['compression']['best_detail'])"
grep -o 'x-headroom-base-url[^,]*' ~/.config/headroom/proxy.log | tail -5
```

Success = each provider answers, `requests_compressed > 0`, `best_detail` shows a
token reduction, and the log shows the expected `x-headroom-base-url` per request.
Compression is small on chatty prompts (0.5–2%) — that is normal; it is large on tool
output, logs and JSON.

## Step 7 — Dynamic check (the whole point)

1. Add a NEW fake provider to `opencode.json` with
   `"headers": { "x-headroom-base-url": "https://openrouter.ai" }` and
   `baseURL: http://127.0.0.1:8790/v1`.
2. Within ~6s, `HEADROOM_ALLOWED_BASE_URLS` must contain `https://openrouter.ai` with
   no manual action.
3. A request to it should reach OpenRouter (a bogus key returns OpenRouter's own
   auth error — that still proves routing).
4. Remove the provider; within ~6s the origin must be dropped and then rejected with
   `Rejected unsafe upstream base URL`.

## Step 8 — Document it for future agents

Append this section to `~/.config/opencode/AGENTS.md` (create the file if absent):

```markdown
## Headroom compression proxy

A Headroom proxy runs always-on at `http://127.0.0.1:8790` (LaunchAgent
`dev.headroom.proxy`, plus output shaping). Every provider in
`~/.config/opencode/opencode.json` points its `baseURL` at that proxy and sends an
`x-headroom-base-url` header naming its real upstream, so **switching provider or
model in the app's picker is all the user does** — compression follows automatically.

- The allowlist (`HEADROOM_ALLOWED_BASE_URLS`) is generated from the providers' headers;
  do not maintain it by hand.
- Adding a new provider: give it `baseURL: http://127.0.0.1:8790/v1` and
  `headers: { "x-headroom-base-url": "<real upstream>" }`. That is ALL — the
  LaunchAgent `dev.headroom.watch` watches `opencode.json` and runs
  `~/.local/bin/headroom-sync`, which rebuilds `HEADROOM_ALLOWED_BASE_URLS` from the
  providers' headers and restarts the proxy within ~5s. No plist edits, no manual restart.
- Health: `curl -s http://127.0.0.1:8790/health`. Stats: `.../stats`.
- Do not change port 8790.


```

## Rules

- Never touch port 8787 (`dev.freepi.bridge`) or stop that agent. If the user does not
  use FreePi, ignore 8787 entirely.
- Never run `headroom wrap opencode`.
- Never hard-code the upstream in one place only — the header per provider is the source
  of truth, and the watcher derives the allowlist from it.
- If a step fails, show the real command output before changing anything. Prefer
  minimal edits over rewrites; back up any config you modify.
