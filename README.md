# Duino-Coin Mini Miner

Ultra-lightweight browser miner built for the **[Duino-Coin](https://duinocoin.com)** project ([GitHub](https://github.com/revoxhere/duino-coin)), targeting legacy and resource-constrained devices (HTML 4.01, CSS2, ES3 compatible back to 1999-era browsers).

## Files

- **[miniminer.html](miniminer.html)** — Standalone single-file Mini Miner (v5.4):
  - **WSS-first with automatic HTTP fallback:** Connects to `wss://server.duinocoin.com/ws` (`Official Mini Miner 5.4 WSS`) when `WebSocket` + TLS are available, and automatically falls back to the HTTP `mini_proxy` (`/legacy_job`, `Official Mini Miner 5.4 HTTP`) on older browsers.
  - **Optimized ES3 SHA-1 engine:** Prefix midstate (skip rounds 0–9), round-76 early-exit filter, incremental XOR schedule deltas, 5-round unrolling, automatic `Int32Array` acceleration when available, adaptive ~40ms chunking.
  - **ChipID & live ping:** Generates a per-session `DUCOID` and measures round-trip WSS ping.
  - **Auto-resume & anti-leak refresh:** Saves state via cookies/`window.name` and periodically reloads to prevent memory leaks on old hardware.
- **[webtest.html](webtest.html)** — Compatibility diagnostic page (HTML 4.01 / CSS2 / ES3):
  - Tests JavaScript init, SHA-1 hashing, XHR vs. same-origin `iframe` fallback, `/legacy_job` fetch, and `wss://` connectivity.
  - Displays a live summary table showing what works and which mining mode to expect, plus a toggleable raw log.

## Deployment

Both files are completely self-contained static HTML pages — copy `miniminer.html` and `webtest.html` to your web root (e.g. `server.duinocoin.com`).

## Related Repositories

- [Duino-Coin](https://github.com/revoxhere/duino-coin) — Official Duino-Coin project
- [DUCO-WSS-Bridge](https://github.com/MrEisberg/DUCO-WSS-Bridge) — WebSocket-to-TCP bridge serving `wss://server.duinocoin.com/ws`

## License

Licensed under the [MIT License](LICENSE).
