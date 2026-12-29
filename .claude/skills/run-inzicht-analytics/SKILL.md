---
name: run-inzicht-analytics
description: Run and drive the page in the Inzicht-Analytics profile repository. Use when asked to open, serve or screenshot its index.html, try the "Inzicht Assistant" chat, or check a change to the page in a browser.
---

This repository is the Inzicht-Analytics GitHub profile: `README.md` is what GitHub shows, and `index.html` is one
self-contained page (styles and script inline, no build, no dependencies, no tests). It is not the public portfolio:
that is the separate `inzicht-analytics.github.io` repository. Drive the page with
`.claude/skills/run-inzicht-analytics/driver.cjs`, which serves the folder and opens it in a headless Chromium;
commands go in on stdin, one per line.

All paths are relative to the repository root. Run every command from there. There is nothing to install or build.

## Run (agent path)

```bash
node .claude/skills/run-inzicht-analytics/driver.cjs <<'EOF'
nav /
ss home
errors
click .chip
fill #chat-input | Is she available for remote work?
press Enter
eval new Promise(r => setTimeout(() => r([...document.querySelectorAll('#chat-log > *')].map(d => d.textContent.slice(0, 70))), 900))
ss chat view
size phone
nav /#work
ss work-phone view
errors
EOF
```

Expect five chat lines from the `eval` (the intro, two questions, two answers) and `no errors` twice.
Screenshots land in `screenshots/<name>.png` (in `.gitignore`). **Open each one with the Read tool and look at it.**
The driver exits 1 if any command printed `FAILED`.

| command | what it does |
|---|---|
| `nav <path>` | open `/` or `/#work`, wait for the network to settle |
| `wait-for` / `click <selector>` | Playwright selectors: `text=…`, `role=button[name="…"]`, css |
| `fill <selector> \| <text>` | type into a field; space, bar, space between the two |
| `press <key>` | `Enter`, `Escape`, `Tab` |
| `ss [name] [view]` | screenshot: the full page, or with `view` only the window |
| `text [selector]`, `eval <js>` | read the page |
| `errors` | script errors, console errors, files that failed to load; expect `no errors` |
| `size laptop\|phone` | a fresh 1440×900 window (default) or a Pixel 7 |
| `help`, `quit` | the list; close |

Flags: `--port 4180` (default), `--shots <dir>`.

## Run (human path)

Open `index.html` in a browser.

## Gotchas

- **`README.md` cannot be run.** GitHub renders it on the profile; a change to it is checked by reading the
  Markdown, not with this driver.
- **The chat is scripted** (`FACTS` and `PATTERNS` in the script at the bottom of `index.html`): the first pattern
  that matches wins, and the answer arrives on a timer, so read `#chat-log` after a short wait as the `eval` does.
- **Section ids for `nav /#…`**: `top`, `about`, `work`, `specialisation`, `skills`, `assistant`, `contact`.
- **The driver is the same one as in `inzicht-analytics.github.io`** (its `run-inzicht-analytics-site` skill): the
  port is the same, so run one at a time or pass `--port`.
- **No Playwright in the repository.** The driver uses the machine's (`NODE_PATH`) and falls back to
  `/opt/pw-browsers/chromium` (`CHROMIUM_PATH` overrides it).
