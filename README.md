# DOOB Architecture Console

A single-file, static prototype of the DOOB infrastructure architecture
console. It presents the console as a telemetry-style window into DOOB's
orchestration concepts, including queue throughput visualization and an
animated terminal-style interface.

> **Status: prototype.** This repository contains the front-end concept in
> `index.html`. It is not a production operations console and does not connect
> to a live DOOB backend.

## Run locally

There is no build step. Serve the repository directory with any static file
server, for example:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Opening `index.html` directly in a browser may also work, but a local server
is the more reliable way to test browser behaviour.

## Implementation notes

- The interface is implemented in one file: `index.html`.
- Tailwind CSS and Chart.js are loaded from public CDNs.
- Inter and JetBrains Mono are loaded from Google Fonts, and Satoshi is loaded
  from Fontshare.
- Because those assets are loaded at runtime, the prototype needs network
  access for its intended styling, fonts, and charts.
- The page includes keyboard-navigation support, ARIA attributes, and
  `prefers-reduced-motion` handling.

## Security note

Do not put API keys or other secrets in this browser-delivered file. Anything
embedded in `index.html` is visible to anyone who can load the page. Work on
the diagnostics integration and third-party asset hardening is tracked in the
repository issues.

## Known work

See the [open issues](https://github.com/aruntito/doob-architecture-console/issues)
for planned work covering diagnostics, dependency hardening, HTML validation,
accessibility regression tests, workflow maintenance, and branch protection.
