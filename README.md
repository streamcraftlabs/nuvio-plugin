# Global TMDB Nuvio Plugins

![Nuvio](https://img.shields.io/badge/Nuvio-Plugin-3B82F6?style=for-the-badge)
![Quality](https://img.shields.io/badge/Quality-Up%20to%204K-8B5CF6?style=for-the-badge)
![Zero Server](https://img.shields.io/badge/Hosting-jsDelivr%20CDN-10B981?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/nuvio-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/nuvio-plugin/stargazers)
[![Issues & Requests](https://img.shields.io/badge/Issues%20%26-Requests-EC4899?style=for-the-badge)](https://github.com/streamcraftlabs/nuvio-plugin/issues/new/choose)

Multi-provider **Global TMDB & IMDb** webstream plugins for **Nuvio** — **VidRock**, **VidNest**, **VidLink**, **VixSrc**, and **HiAnime** up to **4K (2160p)** with built-in multi-language subtitles and **1-provider auto Cloud-Sync** for supporters.

---

## Support This Project

If you find these plugins useful, please consider giving this repository a **⭐ Star** on GitHub so more users can discover it!

### Card / Google Pay / Apple Pay / PayPal (Instant)

[![Support via SociaBuzz](https://img.shields.io/badge/Donate-Card%20%2F%20GPay%20%2F%20PayPal-10B981?style=for-the-badge)](https://sociabuzz.com/craftlabdigital/support)

Instant checkout via **Google Pay**, **Apple Pay**, **Visa / Mastercard**, **PayPal**, or regional e-wallets *(no account required)*: **[sociabuzz.com/craftlabdigital/support](https://sociabuzz.com/craftlabdigital/support)**

> **Supporter Code (1-Provider Auto Cloud-Sync):** Get your code at **[craftsync.craftsync-worker.workers.dev/support](https://craftsync.craftsync-worker.workers.dev/support)**, paste it into the Message box on SociaBuzz, then enter the same `CL-XXXXXX` code in **ANY 1 provider's Settings → Supporter Code** — it automatically hides the weekly reminder for **30 days** across all other providers on your connection.

### Crypto (BTC / USDT)

| Network | Asset | Wallet Address | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |

---

## Included Providers (5 Isolated Sources)

Each provider runs independently so a blocked or slow site never delays the others.

| Provider | Media Types | Built-in Subtitles |
|---|---|---|
| **HiAnime** | Anime *(TMDB → AniList)* | Multi-language |
| **VidLink** | Movies, TV Series | Multi-language |
| **VidNest** | Movies, TV Series | Multi-language |
| **VidRock** | Movies, TV Series, Anime | Multi-language |
| **VixSrc** | Movies, TV Series | Multi-language |

---

## Key Features

- **Isolated Multi-Provider Reliability:** 5 independent scrapers — if one domain is slow or blocked by your ISP, the other 4 still return streams immediately.
- **TMDB & IMDb Ready + Anime Support:** Works across global Movies, TV Series, and Anime directly from Nuvio's catalog with automatic TMDB → AniList and absolute/seasonal episode mapping.
- **Strict Original-Voice Filtering:** Automatically filters out regional/dubbed mirrors and selects only sources matching the title's original audio language.
- **Smart Quality Filtering & Deduplication:** Prioritizes **2160p (4K)**, **1080p**, and **720p** *(with safe fallback when only SD is available)* with zero duplicate URLs.
- **Independent Built-in Subtitles:** Multi-language soft subtitles are attached automatically across all available languages — no external subtitle plugin required.
- **1-Provider Auto Cloud-Sync:** Supporters only need to enter their `CL-XXXXXX` code in **1 provider** to hide the weekly support reminder for 30 days across all providers.

---

## Installation in Nuvio

1. Open the **Nuvio** app (Mobile, TV, or Desktop).
2. Go to **Settings** → **Plugins** (or **Extensions**).
3. Select **Add Repository** / **Install from URL** and paste:

```text
https://cdn.jsdelivr.net/gh/streamcraftlabs/nuvio-plugin@main/manifest.json
```

*(Alternative direct GitHub URL: `https://raw.githubusercontent.com/streamcraftlabs/nuvio-plugin/main/manifest.json`)*

4. Enable the providers you want and save.

---

## Optional Settings

Inside any provider's **Settings** in Nuvio, you can configure:
- **Supporter Code (`CL-XXXXXX`):** Enter in **ANY 1 provider** to automatically hide the weekly support reminder for 30 days across all providers.
- **Custom Mirror / API URL:** Override the default domain if blocked by your ISP.
- **TMDB API Key:** Optional custom key for metadata lookups.
- **Use Built-in Stream Proxy (VidLink):** Enable only if direct playback fails on your network.

---

## Troubleshooting & Community

- **Getting Updates:** Open **Settings → Plugins** in Nuvio and hit **Refresh** on the repository to pull the latest version.
- **ISP Domain Blocks:** If a provider returns no streams on your network, set an active mirror domain inside that provider's **Settings**.
- **Bug Reports & Feedback:** Found an issue or broken provider? Open a report on the [Issues page](https://github.com/streamcraftlabs/nuvio-plugin/issues).
