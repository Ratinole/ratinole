<div align="center">

<img src="assets/logo.png" alt="Ratinole" width="120" height="120">

# Ratinole

**Your GPU. Your clear rewards.**

Track NVIDIA GPU compute rewards, estimate real operating costs, and read node records. Built on Elysium.

[![Website](https://img.shields.io/badge/website-ratinole.co-2ee6b8?style=for-the-badge&labelColor=00070a)](https://ratinole.co)
[![X](https://img.shields.io/badge/X-@RatinoleHQ-2ee6b8?style=for-the-badge&labelColor=00070a)](https://x.com/RatinoleHQ)
[![Network](https://img.shields.io/badge/network-Elysium%20·%2099901-2ee6b8?style=for-the-badge&labelColor=00070a)](https://elysium.kinetiq.xyz)
[![Token](https://img.shields.io/badge/$RAT-coming%20soon-1fb894?style=for-the-badge&labelColor=00070a)](#rat-token)

<img src="assets/banner.png" alt="Ratinole banner" width="100%">

</div>

---

## Contents

- [What is Ratinole](#what-is-ratinole)
- [Features](#features)
- [How the estimate works](#how-the-estimate-works)
- [Wallets and Elysium](#wallets-and-elysium)
- [$RAT token](#rat-token)
- [Architecture](#architecture)
- [Data sources](#data-sources)
- [Project structure](#project-structure)
- [Run it locally](#run-it-locally)
- [Deploy](#deploy)
- [Configuration](#configuration)
- [Privacy and security](#privacy-and-security)
- [Limits](#limits)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Disclaimer](#disclaimer)
- [License](#license)

## What is Ratinole

Ratinole is a single-page analytics interface for people who earn from NVIDIA GPU compute. GPU work runs on an external compute network ([Nosana](https://nosana.com)); the network pays in its own token. Ratinole reads what the network reports, estimates what a GPU actually keeps after costs, and shows every assumption next to every number.

```
NVIDIA GPU  →  external compute jobs  →  network rewards  →  cost planning  →  your own decision
```

It is **not** a GPU network, a broker, a custodian, or a yield product. It holds no funds and no keys. Connecting a wallet shares your public address and nothing else.

## Features

| Feature | What it does |
|---|---|
| **GPU earnings calculator** | Pick a GPU, set count, utilization, electricity price and overhead. See daily and monthly net, with every assumption listed. |
| **Scenarios** | Save scenarios in your browser, compare three at a time, copy as CSV. |
| **Node tracker** | Look up a Nosana host address and read its public record, rewards and uptime. Read-only, no wallet needed. |
| **NOS price** | Live NOS price and network figures, through a small proxy with CoinGecko as a fallback. |
| **Host reward rates** | Median per-GPU host rates from Nosana's public market list, when reachable. Labelled example values otherwise. |
| **Wallet connect** | Browser wallets (EIP-1193 and EIP-6963), mobile deep links, and WalletConnect. Adds or switches to Elysium when you allow it. |
| **HYPE balance** | Reads the connected wallet's native HYPE balance on Elysium. |
| **$RAT record** | Reads the token's name, symbol, supply and owner from chain once an address is published. |
| **Integration status** | Every data source shows Live, Unavailable or Not configured, with the time of its last answer. |
| **Docs, Privacy, Terms** | Built into the page. The docs list every formula and every source. |
| **Settings** | Export everything stored as JSON, or clear it. |

Swap tools are planned for Elysium and are **not available yet**.

## How the estimate works

The calculator is plain arithmetic on inputs you can see. Nothing is fetched to produce the result, except the optional host rate.

```
activeHours        = scheduledHours × utilization
idleHours          = scheduledHours − activeHours
dailyEnergyKWh     = gpuCount × (activeWatts × activeHours + idleWatts × idleHours) ÷ 1000
dailyElectricity   = dailyEnergyKWh × electricityPrice
dailyRewards       = gpuCount × activeHours × hourlyRate
dailyNetworkFees   = dailyRewards × feeRate        (only when the rate is gross)
dailyNet           = dailyRewards − dailyNetworkFees − dailyElectricity − dailyOverhead
monthly            = daily × 30
```

Where the hourly rate comes from:

- **Provider rate**: median host reward per GPU-hour from Nosana's market list, or a labelled example value if it cannot be read.
- **Manual rate**: a number you type, marked gross (a fee is deducted) or net.
- **No rate**: the result reads "Not available". A missing rate is never treated as zero.

## Wallets and Elysium

Ratinole's home network is **Elysium**:

| | |
|---|---|
| Chain ID | `99901` (`0x1863d`) |
| Gas token | HYPE |
| RPC | `https://rpc.elysium.kinetiq.xyz` |
| Explorer | https://elysium.kinetiq.xyz |

When you connect, Ratinole asks your wallet to add or switch to Elysium. You can decline and still use the calculator and node tracker. Supported connection paths: injected browser wallets, MetaMask, Trust Wallet and Coinbase Wallet deep links on mobile, and WalletConnect (wallet search).

## $RAT token

**Coming soon on Elysium.** No contract address has been published yet.

- Until an address appears on [ratinole.co](https://ratinole.co) **and** on [@RatinoleHQ](https://x.com/RatinoleHQ), any address you see is not ours.
- Ratinole will never DM you an address.
- The app does not need the token: no fee is paid in it and holding it changes nothing.
- It gives no claim on anyone's compute rewards. Nothing here is an offer to sell it or investment advice.

Once an address is set (`LIVE.ratinole.addr` in `index.html`), the page reads name, symbol, decimals, supply and owner from Elysium instead of showing plans.

## Architecture

A static page plus four tiny read-only functions. No database, no accounts, no build step.

```
Browser (index.html)
 ├── Elysium RPC ─────────── /api/rpc  ──►  rpc.elysium.kinetiq.xyz   (fallback: direct)
 ├── NOS price ───────────── /api/price ──►  Nosana stats / CoinGecko
 ├── GPU market rates ────── /api/markets ─► Nosana market list
 ├── Node lookup ─────────── /api/node  ──►  Nosana host record, rewards, uptime
 └── Wallet (EIP-1193 / EIP-6963 / WalletConnect)
```

- `api/rpc.js` only forwards an allow-list of read methods. It cannot send transactions.
- `api/node.js` validates the host address format before calling Nosana.
- If a function is missing (for example on a plain static host), the page falls back to calling the public source directly where the browser allows it.

## Data sources

| Source | Used for | Access |
|---|---|---|
| Elysium RPC | Chain status, HYPE balance, $RAT record once published | Public endpoint, read-only |
| Nosana public API | NOS price, GPU market rates, host record, rewards, uptime | Public endpoints, through the proxy |
| CoinGecko | NOS price fallback | Public endpoint |

A failing source is labelled **Unavailable** with the time of the attempt. It is never replaced with demonstration data, except the example host rates in the calculator, which are marked as examples.

## Project structure

```
.
├── index.html         the whole site: landing, app, docs, privacy, terms
├── api/
│   ├── rpc.js         read-only Elysium JSON-RPC proxy
│   ├── price.js       NOS price and network figures
│   ├── markets.js     Nosana GPU market list (trimmed)
│   └── node.js        Nosana host lookup
├── logos/             wallet logos used in the connect list
├── assets/            logo, banner, social preview
├── LICENSE
├── SECURITY.md
└── README.md
```

## Run it locally

You only need Python or Node for a static server.

```bash
git clone https://github.com/Ratinole/ratinole.git
cd ratinole
python3 -m http.server 8000
# open http://localhost:8000
```

The `api/` functions do not run under a plain file server. Locally the page falls back to the public sources directly, which some browsers block. To run the functions too, use the Vercel CLI:

```bash
npm i -g vercel
vercel dev
```

## Deploy

1. Push the repo to GitHub.
2. Import it in [Vercel](https://vercel.com). No framework, no build command, output is the repo root.
3. Add your domain (`ratinole.co`, `www.ratinole.co`) in the project settings.

Every push to `main` deploys automatically.

## Configuration

Everything is in the `LIVE` object near the top of the script in `index.html`.

| Name | What it controls |
|---|---|
| `LIVE.rpc`, `LIVE.chainId` | Elysium RPC URL and chain ID |
| `LIVE.ely` | Chain details used to add Elysium to a wallet |
| `LIVE.wcId` | WalletConnect project ID |
| `LIVE.nosana` | Nosana dashboard base URL |
| `LIVE.ratinole.addr` | $RAT contract address. Leave empty until deployed. |

## Privacy and security

- No account, no database, no analytics, no advertising scripts. The only third-party load is web fonts.
- Everything Ratinole remembers lives in your browser's local storage: calculator inputs, scenarios, saved node addresses, and the name of the last wallet. Export or clear it in **Settings**.
- A wallet connection shares your **public address** only. Never a key, a seed phrase, or permission to spend.
- The host may keep request addresses in its logs, like any website. The functions keep no database.
- Found a vulnerability? See [SECURITY.md](SECURITY.md).

## Limits

- Estimates are not guarantees. Real results depend on job availability, utilization, costs and token prices, and can be negative.
- No profit or loss is shown: without a reliable cost basis it would be a guess.
- A wallet balance carries no record of where it came from. Ratinole never claims a balance came from GPU rewards.
- One compute network (Nosana) is supported.
- Only the native HYPE balance on Elysium is read.
- The software has not been audited.

## FAQ

**Does connecting my wallet start GPU work?**
No. Running a node needs your own hardware and the compute network's software. Ratinole cannot start, stop or configure a node.

**Does Ratinole hold my funds?**
No. There are no accounts and no custody.

**Where do rewards come from?**
From the external compute network, paid in its own token (NOS on Nosana).

**Will there be swaps?**
Planned for Elysium, not available yet. When they arrive, every transaction will be approved in your own wallet, one at a time, with no automatic execution.

**Is there a Ratinole token?**
$RAT is coming soon on Elysium. See [$RAT token](#rat-token).

## Roadmap

- [x] GPU earnings calculator with saved scenarios
- [x] Nosana node tracker (read-only)
- [x] Wallet connect on Elysium
- [x] Docs, privacy and terms inside the app
- [ ] $RAT contract on Elysium
- [ ] Swap tools on Elysium, user-approved only
- [ ] More compute networks

## Disclaimer

Ratinole is an independent analytics interface. It is not affiliated with NVIDIA or Nosana. Nothing here is investment, legal or tax advice. Estimates are not guarantees. The software is provided as is and has not been audited.

## License

See [LICENSE](LICENSE).

<div align="center">

<sub>Built on Elysium · [ratinole.co](https://ratinole.co) · [@RatinoleHQ](https://x.com/RatinoleHQ)</sub>

</div>
