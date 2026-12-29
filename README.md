<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./brand/svg/osmund-wordmark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./brand/svg/osmund-wordmark-light.svg">
  <img src="./brand/svg/osmund-wordmark-light.svg" alt="OSmund" height="60">
</picture>

### No ads. No telemetry. Local AI.
**Built for you. Approved for work.** — Shared delta-layer core for **Ubuntu 26.04 LTS**, **Explorer-free Windows 11**, and **Headless AI nodes**.

<img src="./brand/social/og-card-1280x640.png" alt="OSmund — Admiralty Dark & White Cliffs Light" width="100%">

**[osmund.uk](https://osmund.uk)** · **[osmund.dev](https://osmund.dev)** · **[@OSmundDev](https://x.com/OSmundDev)** · **[github.com/osmund-os](https://github.com/osmund-os)**

---

## Why `osmund-os/core` exists

OSmund started as Obuntu (an Ubuntu optimisation layer). Today the same philosophy runs across **Ubuntu 26.04 LTS**, **Windows 11**, and upcoming **Headless AI** nodes. `osmund-os/core` is the single shared source of truth consumed by every host OS delta so themes, branding, MCP contracts, security policies, and CLI grammar never drift:

| Directory | Contents | Consumed By |
| :--- | :--- | :--- |
| [`brand/`](./brand/) | Master SVGs (`svg/`), dark/light squircle icons + Windows `osmund.ico` (`icons/`), social banners/avatars (`social/`), 4K wallpapers (`wallpapers/`) | Linux, Windows, Web, Docs, Releases |
| [`themes/`](./themes/) | Canonical [`manifest.json`](./themes/manifest.json) + generated Linux TOML (`osmund-admiralty`, `osmund-dover-chalk`), Windows JSON, and Web `tokens.css` | `osmund-os/obuntu`, `osmund-os/obuntu-windows`, Web |
| [`mcp-spec/`](./mcp-spec/) | Canonical `osmund-local` & `osmund-computer` JSON-RPC tool contract + human-first safety gates (`takeover_grace_ms: 2500`, mouse-yank override, lock-screen pause, PII redaction) | Linux & Windows MCP servers |
| [`security/ce-plus/`](./security/ce-plus/) | Declarative Cyber Essentials Plus v3.3.1 controls mapped across Linux, Windows, and Headless | `osmund audit --ce-plus` |
| [`cli-spec/`](./cli-spec/) | Unified `osmund` CLI grammar with `obuntu` / `obuntu-win` compatibility aliases | All OSmund editions |

---

## Out-of-the-Box Themes

Both themes ship as first-class defaults across Linux, Windows, and Web:

- **OSmund Admiralty (Dark):** Abyssal `#040B1C`, Admiralty `#06132E`, Pantone 280C Royal Navy `#012169`, Chalk `#F8FAFC`, Pantone 186C Scarlet `#C8102E`
- **OSmund White Cliffs of Dover (Light):** Warm Chalk Limestone `#F7F5F0`, Dover Stone `#EFECE4`, Coastal Flint `#D8D2C5`, Channel Ink `#0D1B2A` (16.0:1 AAA), Downland Turf `#2E5E4E`, Pantone 186C Scarlet `#C8102E`

Regenerate and validate all platform theme targets from [`themes/manifest.json`](./themes/manifest.json):

```bash
python3 scripts/generate-themes.py
python3 scripts/generate-themes.py --check
```

---

## License

MIT License — see [LICENSE](./LICENSE).
