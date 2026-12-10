# Solana Launchpad UI

> **Purpose:** Static UI design template in the style of pump.fun: mock data only, no blockchain integration. Not affiliated with pump.fun.

Solana Launchpad UI is a static Solana token launchpad front end in plain HTML, CSS and ES modules. **No blockchain functionality**: no wallet connection, no RPC calls, no transactions. Every token, price, trade and profile is mock data, and every page says so in a visible notice.

## Pages

| Page | File | Description |
|------|------|-------------|
| Board | `index.html` | Token grid, King of the Hill banner, view buttons, search, pausable activity ticker |
| Create | `create.html` | Token creation form with image picker, social links, option switches and an initial-buy estimate |
| Trade | `token.html` | Token detail with illustrative price chart, buy/sell panel quoting from the bonding curve, thread, trades and holders |
| Profile | `profile.html` | Mock user profile with created, held and favourite tokens and an activity table |

## Live Demo

[nirholas.github.io/solana-launchpad-ui](https://nirholas.github.io/solana-launchpad-ui/) (GitHub Pages, which cannot send the Content-Security-Policy header) and [solana-launchpad-ui.vercel.app](https://solana-launchpad-ui.vercel.app) (Vercel, which applies `vercel.json`). Both load as of 2026-12-10. Source: [github.com/nirholas/solana-launchpad-ui](https://github.com/nirholas/solana-launchpad-ui).

## Running Locally

The pages load ES modules, which browsers block over `file://`, so serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Features

- **Dark theme** with neon green accent (pump.fun style)
- **Responsive layout** desktop-first with breakpoints at 1024/768/480px, checked down to 375px wide
- **Bonding-curve trade quotes**: `curve.js` implements the constant-product curve (30 SOL / 1,073,000,000 token virtual reserves, 1% fee); the trade panel shows tokens or SOL out, minimum after slippage, fee and price impact
- **Consistent mock figures**: card market caps follow each card's curve progress, and the featured token's price, market cap and trades are recomputed from the curve in tests
- **Activity ticker**: randomly generated mock activity, pausable, and still under `prefers-reduced-motion`
- **Token card grid**: bonding curve progress bars, market cap, change %, with each card a single keyboard stop
- **King of the Hill**: highlighted banner for the featured token
- **Search**: the header search filters the board by name or ticker from any page
- **Trading UI**: buy/sell toggle, quick amounts (SOL presets or % of balance), slippage display
- **SVG price chart**: static illustrative line chart with timeframe buttons
- **Thread, trades and holders**: tabbed panel using the WAI-ARIA tabs pattern
- **Accessible**: WCAG AA colour contrast, visible focus, skip links, labelled controls, landmarks and headings
- **CSP-ready**: no inline scripts, handlers or style attributes; `vercel.json` sends a strict Content-Security-Policy
- **Skeleton loading**: shimmer effect CSS class (`.skeleton`) available

## Project layout

| File | Purpose |
|------|---------|
| `index.html`, `create.html`, `token.html`, `profile.html` | The four pages |
| `styles.css` | All styles; theme tokens in `:root` |
| `app.js` | Page behaviour (ES module); picks an init function from `<body data-page>` |
| `curve.js` | Bonding-curve math in BigInt base units |
| `trade-quote.js` | Turns trade-panel input into quote text |
| `format.js` | Decimal parsing and number formatting |
| `mock-data.js` | Mock tokens, creators, featured token and the fixed `MOCK_SOL_USD` rate |
| `test/` | `node:test` suites |
| `docs/` | Documentation site and guides |
| `vercel.json` | Security headers, including the CSP |

## Tests

Node.js `^22.20.0 || >=24.5.0` (the `engines` range in `package.json`); nothing to install.

```bash
npm run check   # node --check on every script
npm test        # curve math, formatting, quotes, page structure, CSP, contrast
```

`.github/workflows/ci.yml` runs both on Node 22 and 24.

## Customization

Edit CSS variables in `styles.css` `:root` to change the color scheme:

```css
--green: #7bff69;       /* Primary accent */
--bg: #0e0e16;          /* Background */
--bg-card: #181825;     /* Card background */
--border: #2a2a3e;      /* Border color */
```

The text tokens (`--text-muted`, `--text-dim` and friends) pass WCAG AA on every background token, and `npm test` checks that they still do.

Replace `mock-data.js` to change the data. If you change `FEATURED`, `npm test` reports each figure in `token.html` and `index.html` that needs updating.

## Deploying

```bash
# Vercel (applies the headers in vercel.json)
vercel

# Netlify (ignores vercel.json; copy the headers into netlify.toml)
netlify deploy --dir=.

# GitHub Pages: enable Pages for this repository (cannot send the CSP header)
```

Keep scripts in files and markup free of inline handlers and `style` attributes, or the Content-Security-Policy will block them.

## License

All rights reserved. See [LICENSE](LICENSE). This is a design template, not an
open-source project: ask before reusing it.

## Documentation

Full documentation site: **https://nirholas.github.io/solana-launchpad-ui/**

- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## FAQ

### Is this a working launchpad? Can I launch a token with it?

No. It is a static front end with mock data. There is no wallet connection, no RPC call and no transaction, and each page carries a visible notice saying so.

### Is it affiliated with pump.fun?

No. It imitates the look and the bonding-curve idea of a pump.fun-style launchpad and is not affiliated with pump.fun.

### What bonding curve does it use?

`curve.js` implements a constant-product curve in BigInt base units: 30 SOL and 1,073,000,000 tokens of virtual reserves and a 1% fee. The trade panel quotes tokens or SOL out, the minimum after slippage, the fee and the price impact. It illustrates the formula and is not a client for any deployed program.

### How do I run it locally?

Serve the folder over HTTP, because browsers block ES modules on `file://`: `npx serve .` or `python3 -m http.server 8000`.

### What does it need to build?

Nothing. There is no build step and there are no dependencies. `npm run check` and `npm test` need Node.js `^22.20.0 || >=24.5.0`.

### How do I connect real data or a wallet?

The template does not do that. Replace `mock-data.js` with your own source and add the wallet and RPC code yourself; the Content-Security-Policy in `vercel.json` only allows scripts and connections from the site itself, so you will need to widen it.

### Can I reuse it?

Not without permission. The [LICENSE](LICENSE) is all rights reserved: this is a design template, not an open-source project.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme)
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
