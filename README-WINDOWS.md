# gstack on Windows 10+

This fork adds Windows 10+ compatibility for `gstack browse` (Bun + Playwright).

## Installation (new Windows machine)

```bash
# 1. Install Bun (restart terminal after)
curl -fsSL https://bun.sh/install | bash

# 2. Clone this fork
git clone https://github.com/liangzh77/gstack.git ~/.claude/skills/gstack

# 3. Install dependencies
cd ~/.claude/skills/gstack
bun install

# 4. Apply Windows patches (must be before build)
bash scripts/apply-windows-patches.sh

# 5. Build + download Chromium
bash setup
```

Done. `gstack browse` should now work on Windows.

## What was fixed

The upstream gstack uses Playwright internally, which has several incompatibilities with Bun on Windows:

| File | Problem | Fix |
|------|---------|-----|
| `processLauncher.js` | Bun cannot pass fd 3/4 pipe handles to child processes on Windows | Use 3-element stdio instead of 5-element |
| `chromium.js` | `--remote-debugging-pipe` requires fd 3/4; Chrome stderr is block-buffered so readiness log arrives too late | Force CDP-over-port + HTTP polling against `/json/version` |
| `browserType.js` | Race between port=0 assignment and HTTP poller | Pre-allocate free TCP port via `net.createServer()` before Chrome launches |
| `transport.js` | `ws` npm library fails WebSocket upgrade in Bun on Windows | Replace with Bun native `WebSocket` adapter |

Path separator validation in `browse/src/*.ts` also fixed (`/` vs `\`).

## Re-applying patches after gstack update

If you pull upstream changes and node_modules gets refreshed:

```bash
cd ~/.claude/skills/gstack
bun install
bash scripts/apply-windows-patches.sh
bun run build
```

## Upstream PR

These fixes have been submitted upstream: https://github.com/garrytan/gstack/pull/250
