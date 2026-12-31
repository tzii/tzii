<p align="center">
  <a href="https://tzii.github.io/"><img src="./assets/banner.png" alt="Simone - tzii: practical AI, data and software" width="100%" /></a>
</p>

# Simone Perini

AI and software engineer in Padova, Italy. I build document AI and Python backends, and I maintain open-source Android, Windows, and Python apps. In 2026 I graduated in AI & Data (ITS, EQF level 5, 107/110) and interned at InfoCamere, where I built a RAG system for Italian corporate filings.

**I'm looking for a junior AI or backend role.**

[Portfolio](https://tzii.github.io/) · [CV](https://tzii.github.io/cv.html) · [LinkedIn](https://www.linkedin.com/in/simone-perini-964a54157/)

## Work

### [italianRAG](https://tzii.github.io/italianrag.html)

*Python · internship at InfoCamere, code is private*

Document AI for Italian corporate filings. Typed fields such as share capital, governance, and multi-year financials are extracted deterministically with page-level citations; open questions go to Qdrant retrieval. FastAPI service, SQLite fact store, and a 116-case regression benchmark. [Case study](https://tzii.github.io/italianrag.html)

### [ThystTV](https://github.com/tzii/ThystTV)

*Kotlin, Android · [v1.9.2](https://github.com/tzii/ThystTV/releases/latest) · [F-Droid](https://f-droid.org/packages/com.tzii.thysttv/) · [project site](https://tzii.github.io/ThystTV/)*

Twitch client for Android forked from [Xtra](https://github.com/crackededed/Xtra) (AGPL-3.0). Adds floating chat over full-screen video, gesture controls, live stream and synced chat rewind, Twitch Drops tracking, Spoiler Shield, foldable/tablet/Android TV layouts, local viewing stats, signed APK releases, and a reproducible FOSS build for F-Droid.

### [ThystTV Desktop](https://github.com/tzii/ThystTV-Desktop)

*Kotlin, Compose Desktop, mpv, Windows · [v0.9.0](https://github.com/tzii/ThystTV-Desktop/releases/latest) · [project site](https://tzii.github.io/ThystTV-Desktop/)*

Windows x64 Twitch client (AGPL-3.0). Native mpv playback, with an optional WebView2 window for Twitch's own player and chat. Supports floating chat with 7TV/BTTV/FFZ emotes, up to four streams at once, live rewind, VOD chat search and highlights, Spoiler Shield, and offline recordings with saved chat. Works without signing in.

### [Magic Themer](https://github.com/tzii/magic-themer)

*Kotlin, Android · [v0.9.1](https://github.com/tzii/magic-themer/releases/latest) · [F-Droid submission merged](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/64719) · [project site](https://tzii.github.io/magic-themer/)*

Offline Android icon-pack converter and `.hnt` theme editor for HONOR MagicOS (GPL-3.0, no `INTERNET` permission, byte-for-byte reproducible APK). Verified across a 30-pack real corpus (0 crashes, 185,377 exported PNGs) and an HONOR Magic V5, with no force-stop needed on MagicOS 11 and a built-in custom image icon editor.

### [Full Art Spire](https://github.com/tzii/full-art-spire)

*C#, Harmony, Godot shaders, Python · [v1.2.0](https://github.com/tzii/full-art-spire/releases/latest) · [project site](https://tzii.github.io/full-art-spire/)*

Visual-only Slay the Spire 2 mod (MIT code, requires BaseLib) covering 719 cards across 12 packs with 3D parallax depth, four rarity finishes, per-card toggles, Clean Art (`V`), and English + Simplified Chinese settings. Includes a JSON schema and validator for pack authors; extended art is AI-generated from Mega Crit's originals (MIT covers the code, not the artwork).

### [KeeFetch](https://github.com/tzii/KeeFetch)

*C#, .NET Framework · [v1.4.2](https://github.com/tzii/KeeFetch/releases/latest) · [project site](https://tzii.github.io/KeeFetch/)*

KeePass 2.x favicon downloader plugin for Windows (MIT). Seven icon providers, Balanced and Privacy profiles chosen from a 19-configuration benchmark, plus a Custom mode, `androidapp://` icon resolution, hash deduplication, and full run undo. Covered by unit tests and CI.

### [ScrapingStore](https://github.com/tzii/ScrapingStore)

*Python · [v3.1.1](https://github.com/tzii/ScrapingStore/releases/latest) · [live report of itch.io prices](https://tzii.github.io/ScrapingStore/) · [offline demo](https://tzii.github.io/ScrapingStore/demo/)*

Price and stock tracker (MIT) that stores every run and its raw HTML in SQLite for diffs, field blame, and re-parsing. Unreadable prices stay unknown (never `$0`), unseen products stay not seen (never sold out), runs that read too few prices aren't published, and `smells` checks flag data anomalies. Outputs a single-file offline HTML report and CSV export.

### [Pefforza 4](https://github.com/tzii/Pefforza_4)

*Python, C · [v0.7.0](https://github.com/tzii/Pefforza_4/releases/latest) · [play in the browser](https://tzii.github.io/Pefforza_4/)*

Connect Four AI (AGPL-3.0) with five tiers: random, 1-ply heuristic, depth-8 bitboard alpha-beta, an opening book plus compiled C exact solver (507/507 optimal on oracle game lines), and a solver-distilled CNN alongside a PPO training pipeline. Includes an OpenCV webcam board reader and AR overlay (currently tested on rendered scenes).

## Tools I use

Python, FastAPI, Pydantic, pytest, SQL/SQLite, Qdrant, LangChain, scikit-learn, Stable-Baselines3, OpenCV, Docker, GitHub Actions, Kotlin, Compose Desktop, C#, C
