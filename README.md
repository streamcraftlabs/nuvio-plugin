# Global TMDB Nuvio Plugins

![Nuvio](https://img.shields.io/badge/Nuvio-Plugins-3B82F6?style=for-the-badge)
![Quality](https://img.shields.io/badge/Quality-Up%20to%204K-8B5CF6?style=for-the-badge)
![Zero Server](https://img.shields.io/badge/Hosting-GitHub%20Raw-10B981?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/nuvio-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/nuvio-plugin/stargazers)

Multi-provider **Nuvio** webstream plugin repository for streaming global Movies, TV Series, and Anime up to **4K (2160p)** with built-in multi-language subtitles.

---

## Support This Project

If you find these plugins useful, please consider giving this repository a **⭐ Star** on GitHub so more users can discover it!

### Card / Google Pay / Apple Pay / PayPal (Instant)

[![Support via SociaBuzz](https://img.shields.io/badge/Donate-Card%20%2F%20GPay%20%2F%20PayPal-10B981?style=for-the-badge)](https://sociabuzz.com/craftlabdigital/tribe)

Instant checkout via **Google Pay**, **Apple Pay**, **Visa / Mastercard**, **PayPal**, or regional e-wallets *(no account required)*: **[sociabuzz.com/craftlabdigital/tribe](https://sociabuzz.com/craftlabdigital/tribe)**

### Crypto (BTC / USDT)

| Network | Asset | Wallet Address | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |
| **Solana** | `USDT` | `HfRDYtX3VFFBDc2pp4YPX3Pfpd1HeCyisJ2nLe4J6S4P` | <img src="assets/usdt-solana-qr.png" alt="USDT Solana QR Code" width="140"> |

---

## Included Providers

All providers resolve titles automatically using **TMDB & IMDb IDs** and pull their **own independent subtitle tracks** to ensure proper playback synchronization.

| Provider | Media Types | Built-in Subtitles |
|---|---|---|
| **HiAnime** | Anime *(TMDB → AniList)* | Multi-language |
| **VidLink** | Movies, TV Series | Multi-language |
| **VidNest** | Movies, TV Series | Multi-language |
| **VidRock** | Movies, TV Series, Anime | Multi-language |
| **VixSrc** | Movies, TV Series | Multi-language |

---

## Key Features

- **TMDB & IMDb Ready + Anime Support:** Works seamlessly across global Movies, TV Series, and Anime directly from Nuvio's catalog with automatic TMDB → AniList and absolute/seasonal episode mapping.
- **Strict Original-Voice Filtering:** Automatically filters out regional/dubbed mirrors and selects only sources matching the title's original audio language.
- **Smart Quality Filtering & Deduplication:** Prioritizes **2160p (4K)**, **1080p**, and **720p** *(with safe fallback to the highest available resolution when only SD is present)* with zero duplicate sources or resolutions.
- **Independent Built-in Subtitles:** Every provider attaches its own matching multi-language soft subtitles across all available languages — no external SubDL or OpenSubtitles plugin required.

---

## Installation in Nuvio

1. Open the **Nuvio** app (Mobile, TV, or Desktop).
2. Go to **Settings** → **Plugins** (or **Extensions**).
3. Select **Add Repository** / **Install from URL** and paste:

```text
https://cdn.jsdelivr.net/gh/streamcraftlabs/nuvio-plugin@main/manifest.json
```

*(Alternative direct GitHub URL: `https://raw.githubusercontent.com/streamcraftlabs/nuvio-plugin/main/manifest.json`)*

4. Enable the providers (**HiAnime**, **VidLink**, **VidNest**, **VidRock**, **VixSrc**) and save.

---

## Optional Settings

Inside each provider's **Settings** menu in Nuvio, you can optionally configure:
- **Custom Mirror / API URL:** Override the default domain if blocked by your ISP.
- **TMDB API Key:** Optional custom key for metadata lookups.
- **Use Built-in Stream Proxy (VidLink):** Enable only if direct video playback fails on your network.

---

## Troubleshooting & Community

- **Getting Updates:** Open **Settings → Plugins** in Nuvio and hit **Refresh** on the repository to pull the latest provider updates.
- **ISP Domain Blocks:** If a provider returns no streams on your network, set an active mirror domain inside that provider's Settings in Nuvio.
- **Bug Reports & Feedback:** Found an issue or broken source? Open a report on the [Issues page](https://github.com/streamcraftlabs/nuvio-plugin/issues).

