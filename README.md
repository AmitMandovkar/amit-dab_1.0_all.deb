<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff9d,100:00d4ff&height=200&section=header&text=DNS%20AD%20BLOCKER&fontSize=42&fontColor=000000&animation=sliding&fontAlignY=38&desc=ULTIMATE%20EDITION%20%E2%9A%A1%20No%20Root%20Required&descAlignY=62&descSize=20" alt="DNS Ad Blocker Header"/>

<div align="center">

# 🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡
### High-Performance DNS + Proxy Ad Blocker & Network Accelerator for Termux (No Root)

> Created by **Amit Mandovkar** | Free to Use & Share | Privacy-First

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=24&duration=4000&pause=1200&color=00FF9D&center=true&vCenter=true&width=520&height=50&lines=500%2C000%2B+Verified+Unique+Domains;80%2B+Trusted+Global+Blocklists;13+Anycast+DNS+Proxies;10%2C000+Entries+LRU+Cache;100%25+Verified+Safe+%7C+Privacy-First" alt="Typing SVG" />
</p>

</div>

---

## 📑 Table of Contents
- [About](#about)
- [Overview](#overview)
- [Trust & Verification](#trust--verification)
- [Core Features](#core-features)
- [What It Blocks](#what-it-blocks)
- [Installation for Termux](#installation-for-termux)
- [How To Use](#how-to-use)
- [Menu Options](#menu-options)
- [Directory Structure & Configuration](#directory-structure)
- [Privacy Policy](#privacy-policy)
- [Third-Party Sources & Attribution](#third-party-sources--attribution)
- [Disclaimer](#disclaimer)
- [License](#license)
- [Frequently Asked Questions](#frequently-asked-questions)

---

<a id="about"></a>
## ⚡ About

**🛡️ DNS Ad Blocker Ultimate for Termux** — a complete, no-root ad blocker and network accelerator built to keep your Android browsing **clean, private and fast**.

> 🚫 **No Ads** &nbsp;|&nbsp; 👁️ **No Tracking** &nbsp;|&nbsp; 🦠 **No Malware** &nbsp;|&nbsp; 🚀 **Super-Fast Speed**
> 📦 **1-Click .deb Install** &nbsp;|&nbsp; 🔓 **No Root Needed** &nbsp;|&nbsp; ⭐ **by Amit Mandovkar**

This tool does one job, and does it well: it sits quietly on your device, stops advertisements, trackers and malicious domains before they ever load, and speeds up every website and video by answering DNS queries locally. You set your phone's proxy to it once, and from that moment the internet is ad-free, tracker-free and noticeably faster — all without root, without complicated setup, and without giving up a single piece of your privacy.

It is designed to be **lightweight and dependable**: it uses very little memory, runs reliably on every Android device, keeps working in the background even when Termux is closed, and never drops your internet — even when you change the proxy port. Free, dependable, and built with a privacy-first philosophy, it is everything you need to take back a cleaner, faster web experience.

---

<a id="overview"></a>
## 🌟 Overview

**DNS Ad Blocker - Ultimate Edition** (`amit-dab`) is a lightweight, fast ad blocker and network speed booster made to run inside **Termux** on Android — **no root needed**.

It runs a small local service on your device at port **8053**. You point your phone's **WiFi / APN proxy** setting to it, and from that moment it quietly works in the background:

- **Blocks ads, popups, trackers, spyware, phishing and crypto-miners** before they load.
- **Speeds up browsing and streaming** by keeping answers locally and racing the fastest DNS for you.
- **Stays alive in the background** even if you close Termux, so your internet never drops.

It works as a **two-in-one** service on a single port: it answers **DNS lookups** (UDP) **and** acts as an **HTTP/HTTPS proxy** (TCP). That dual mode is exactly what makes the WiFi/APN proxy field work — the phone sends its web traffic to the port, and the tool filters it on the spot.

```text
═════════════════════════════════════════════════════════════════
             🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡
═════════════════════════════════════════════════════════════════
   📍 Bind Address : Local device (0.0.0.0)
   🔌 Service Port : 8053 (Configurable)
   🚫 Active Rules : Up to 400,000 Verified Domains
   🗄️ Cache Size   : 10,000 Entries (3600s TTL)
   🌐 Upstreams    : 13 Anycast DNS Proxies
   📚 Rule Sources : 80+ Trusted Global Blocklists
   🔀 Mode         : DNS (UDP) + HTTP Proxy (TCP)
═════════════════════════════════════════════════════════════════
   ⚡ Latency Cut    : Parallel Racing + Smart Cache
   🗄️ In-Memory Cache: High-Hit-Rate LRU Algorithm
   🔄 Zero-Drop      : Watchdog + Zero-Downtime Restart
   📦 Smart Prefetch : Auto Background Resolution
═════════════════════════════════════════════════════════════════
```

---

<a id="trust--verification"></a>
## ✅ Trust & Verification

Your safety and trust come first:

- **Protected & honest:** The packaged `.deb` protects the core engine with obfuscation to prevent unauthorised copying and tampering. This protects the author's work — it does not change what the tool does. The tool's full behaviour is openly described in this README, and every action it takes (blocking, caching, logging) is visible to you through the on-device menu and logs.
- **Local device only:** The service listens on your own device at port `8053`. It is not exposed to the outside world unless you manually forward the port yourself.
- **No spying:** No browsing history, domain queries, device info or activity logs are ever collected, stored, or sent to any remote server. Everything stays on your phone.
- **You stay in control:** You can start, stop, whitelist, block, view logs, and uninstall the tool at any time from the in-app menu. Nothing runs without your action, and removing it is one click away.

---

<a id="core-features"></a>
## ✨ Core Features

### 🛡️ 1. Filtering & Protection
| Feature | Description |
| :--- | :--- |
| **Active Ruleset** | Up to **400,000** deduplicated, verified domains |
| **Rule Sources** | **80+** trusted public blocklists, fetched on demand |
| **Ads Blocked** | Display ads, popups, video ads, banner servers |
| **Tracker Shield** | Blocks tracking on Android, Windows, Samsung, Xiaomi and Smart TVs |
| **Threat Defense** | Stops malware, phishing, scam and command-and-control (C2) servers |
| **Crypto Mining Block** | Blocks in-browser miners and rogue WebSockets |
| **Custom Rules** | Your own `blocklist.txt` and `whitelist.txt`, reloaded instantly |

### ⚡ 2. Speed & Performance
| Component | Detail |
| :--- | :--- |
| **Dual Mode** | DNS (UDP) **+** HTTP/HTTPS Proxy (TCP) on the same port |
| **Local Cache** | **10,000** entries, Least-Recently-Used (LRU) eviction |
| **Cache TTL** | 3600s default (configurable) |
| **Upstream DNS** | **13** Anycast proxies — Google, Cloudflare, Quad9, AdGuard, OpenDNS, CleanBrowsing, Alternate, Verisign |
| **Concurrency** | **24** parallel workers — no lag during heavy multi-tab browsing |
| **Smart Prefetch** | Popular sites resolved in the background so they open instantly |
| **Zero Drop** | Watchdog restarts the service automatically; port changes are zero-downtime |

### 🔧 3. Terminal Control Menu
Full on-device control right from Termux — see the [Menu Options](#menu-options) section below.

---

<a id="what-it-blocks"></a>
## 🛡️ What It Blocks

| Category | What Gets Stopped |
| :--- | :--- |
| **Advertising** | Banner networks, ad brokers, tracking scripts, ad-delivery APIs |
| **Behavioural Tracking** | Analytics beacons, tracking pixels, session loggers |
| **Malicious Sites** | Malware, ransomware, credential-harvesting and scam portals |
| **OS Telemetry** | Background tracking from Android, Windows, iOS and OEM skins |
| **Smart TV / IoT Trackers** | Hidden telemetry on Samsung, Roku, LG, Sony and Xiaomi devices |
| **Cryptojacking** | Unauthorised in-browser mining scripts and WebSockets |

---

<a id="installation-for-termux"></a>
## 📦 Installation for Termux

All methods pull the package **directly from GitHub** and install it with the native `dpkg` package manager, so you avoid Termux repository errors. Choose any method that suits you.

> 🔗 Official repository: **https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git**

### Method 1: One-Line Git Install (Recommended ⭐)
Installs dependencies, clones the repo, installs the `.deb`, and launches the tool:

```bash
pkg update -y && pkg install git python curl dnsutils -y && rm -rf amit-dab && git clone https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git amit-dab && cd amit-dab && dpkg -i ./amit-dab_1.0_all.deb && amit-dab
```

### Method 2: Direct Download (No Git Needed)
Downloads the `.deb` straight from GitHub with a verified status check (`-f`) and installs it:

```bash
pkg update -y && pkg install curl python dnsutils -y && (curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/main/amit-dab_1.0_all.deb" -o amit-dab.deb || curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/master/amit-dab_1.0_all.deb" -o amit-dab.deb) && dpkg -i ./amit-dab.deb && rm -f ./amit-dab.deb && amit-dab
```

### Method 3: Step-by-Step

```bash
# 1. Update Termux package repositories
pkg update -y

# 2. Install runtime dependencies
pkg install git python curl wget dnsutils -y

# 3. Clone the official GitHub repository
git clone https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git amit-dab

# 4. Go into the cloned folder
cd amit-dab

# 5. Install the package
dpkg -i ./amit-dab_1.0_all.deb

# 6. Launch the control menu
amit-dab
```

---

<a id="how-to-use"></a>
## 🎮 How To Use

Once installed, just run:

```bash
amit-dab
```

The menu appears. Follow these simple steps:

1. Press **[1] Start Server** — the service starts on port `8053`.
2. In your phone's **WiFi / APN settings**, set the **Proxy** to **`127.0.0.1:8053`**.
3. That's it — ads are now blocked and browsing is faster.
4. If any real website ever stops working, press **[6] Whitelist** and add that one domain.
5. Press **[2] Stop** when you want to stop.

### For Full-Device Blocking (Optional)
To block ads across **all** apps on Android (not just traffic routed through the proxy), set a **Private DNS** provider:

```text
Android Settings → Network & Internet → Private DNS
→ "Private DNS provider hostname" → dns.adguard.com
```

You can also set your **carrier DNS** from the in-app **[13] Configure** option. Detailed per-device guides are available in menu **[11] Device Setup Guide**.

> **Tip:** If you change the proxy port and the internet still shows "no internet", turn **Private DNS off**, confirm the internet works, then turn **Private DNS back on**.

---

<a id="menu-options"></a>
## 🧭 Menu Options

| Option | Name | What It Does |
| :---: | :--- | :--- |
| **[1]** | Start Server | Start the DNS + Proxy service in the background |
| **[2]** | Stop Server | Stop the running service |
| **[3]** | Server Status | Show running state, port, PID and speed-boost status |
| **[4]** | Update Blocklist | Download & refresh rules from all 80+ sources |
| **[5]** | Add Custom Block | Add a domain to your personal block list |
| **[6]** | Whitelist Domain | Add a domain so it is never blocked |
| **[7]** | View Blocked | View your custom blocked domains |
| **[8]** | Test Server | Quick self-check — confirms blocking and cache work |
| **[9]** | Speed Test | Benchmark all upstream DNS and find the fastest for you |
| **[10]** | Statistics | Show cache hit-rate and query statistics |
| **[11]** | Device Setup Guide | Step-by-step guide to set proxy / Private DNS on your phone |
| **[12]** | Install Dependencies | Install/verify required packages |
| **[13]** | Configure | Change port, cache size, TTL and other settings |
| **[14]** | About | About this tool |
| **[15]** | Disclaimer | Terms of use and data-source credits |
| **[16]** | Uninstall | Remove the tool from your device |
| **[17]** | Keep-alive Watchdog | Start/stop the background watchdog that keeps the service alive |
| **[0]** | Exit | Leave the menu |

---

<a id="directory-structure"></a>
## ⚙️ Directory Structure & Configuration

The tool keeps its files inside `~/dns-adblocker/`:

```text
$HOME/dns-adblocker/
├── blocklist.txt      # Master list of blocked domains
├── whitelist.txt      # Your personal allowlist (never blocked)
├── dns.log            # Operational event and query log
├── server.py          # Core DNS + Proxy engine
├── config.txt         # Runtime settings (port, cache, etc.)
├── CREDITS.txt        # Full list of all data sources (auto-saved)
├── server.pid         # Running service process ID
├── watchdog.pid       # Watchdog process ID
└── output.log         # Service output log
```

### Default Parameters (`config.txt`)

```text
CACHE_ENABLED=true
CACHE_TTL=3600
CACHE_MAX_ENTRIES=10000
PARALLEL_QUERIES=true
PARALLEL_SERVER_COUNT=3
SPEED_BOOST=true
PREFETCH=true
MAX_WORKERS=24
DNS_BIND_PORT=8053
```

---

<a id="privacy-policy"></a>
## 🔒 Privacy Policy

- **Local Processing:** All filtering and DNS resolution happen on your own device inside Termux.
- **Zero Data Collection:** No query history, IP addresses or device signatures are collected, stored, or sent anywhere.
- **Direct Upstream Queries:** Uncached lookups go straight to standard public DNS providers (Google, Cloudflare, Quad9, OpenDNS) — no third party intercepts your traffic.

---

<a id="third-party-sources--attribution"></a>
## 🙏 Third-Party Sources & Attribution

`amit-dab` is an independent tool that **uses** public data from many community blocklists and DNS services. It does not claim ownership of any third-party list or service. All domain lists and DNS infrastructure remain the property of their respective maintainers. Full attribution is also saved automatically to **`CREDITS.txt`** in your `dns-adblocker` folder.

### Core Unified Rulesets (5 Sources)
- [StevenBlack Unified Hosts](https://github.com/StevenBlack/hosts) — Base list for broad ad and malware defense
- [AdAway Official Hosts](https://adaway.org) — Open-source mobile advertisement blocklist
- [Peter Lowe's Adservers (Yoyo.org)](https://pgl.yoyo.org/adservers/) — Foundational advertisement database
- [MVPS Hosts](https://winhelp2002.mvps.org/hosts.htm) — Classic hostname filtering project
- [Someonewhocares Hosts](https://someonewhocares.org/hosts/) — Maintained by Dan Pollock

### Advertisements & Popups (16 Sources)
- [GoodbyeAds by jerryn70](https://github.com/jerryn70/GoodbyeAds)
- [Badd-Boyz-Hosts by Mitchell Krogza](https://github.com/mitchellkrogza/Badd-Boyz-Hosts)
- [Ad-wars by jdlingyu](https://github.com/jdlingyu/ad-wars)
- [KADhosts by PolishFiltersTeam](https://github.com/PolishFiltersTeam/KADhosts)
- [hosts-VN by bigdargon](https://github.com/bigdargon/hostsVN)
- [Adservers List by anudeepND](https://github.com/anudeepND/blacklist)
- [SNAFU List by RooneyMcNibNug](https://github.com/RooneyMcNibNug/pihole-stuff)
- [dbl-oisd-nl by ookangzheng](https://github.com/ookangzheng/dbl-oisd-nl)
- [yhosts by VeleSila](https://github.com/VeleSila/yhosts)
- [yhosts by vokins](https://github.com/vokins/yhosts)
- [Tiuxo Host List](https://github.com/tiuxo/hosts)
- [NeoDevHost by neodevpro](https://github.com/neodevpro/neodevhost)
- [AdAwayList by AssoEchworpsOfPurpose](https://github.com/AssoEchworpsOfPurpose/AdAwayList)
- [xlimit91 Block List](https://github.com/xlimit91/xlimit91-block-list)
- [TheGreatWall by Sekhan](https://github.com/Sekhan/TheGreatWall)
- [W3C Survey Blocklist by Kees1958](https://github.com/Kees1958/W3C_annual_most_used_survey_blocklist)

### Tracking & Privacy (18 Sources)
- [1Hosts Lite by badmojr](https://github.com/badmojr/1Hosts)
- [hosts.extras Tracking by FadeMind](https://github.com/FadeMind/hosts.extras)
- [hosts.extras UncheckyAds by FadeMind](https://github.com/FadeMind/hosts.extras)
- [hosts.extras add.Risk by FadeMind](https://github.com/FadeMind/hosts.extras)
- [hosts.extras add.Spam by FadeMind](https://github.com/FadeMind/hosts.extras)
- [CombinedPrivacyBlockLists by bongochong](https://github.com/bongochong/CombinedPrivacyBlockLists)
- [Lightswitch05 Ads & Tracking Extended](https://github.com/lightswitch05/hosts)
- [Lightswitch05 Tracking Aggressive Extended](https://github.com/lightswitch05/hosts)
- [NoTrack Blocklist by Quidsup](https://gitlab.com/quidsup/notrack-blocklists)
- [NoTrack Malware by Quidsup](https://gitlab.com/quidsup/notrack-blocklists)
- [NoTracking Blocklists](https://github.com/notracking/hosts-blocklists)
- [Frogeye First-Party Trackers](https://hostfiles.frogeye.fr)
- [Frogeye Multi-Party Trackers](https://hostfiles.frogeye.fr)
- [Disconnect.me Simple Tracking](https://disconnect.me)
- [Disconnect.me Simple Advertising](https://disconnect.me)
- [Disconnect.me Malvertising](https://disconnect.me)
- [pfBlockerNG Feeds by angelicas](https://github.com/angelics/pfblockerng-feeds)
- [uBlock-uMatrix Rulesets by migueldemoura](https://github.com/migueldemoura/ublock-umatrix-rulesets)

### Malware, Phishing & Fraud (10 Sources)
- [HaGeZi Multi PRO DNS Blocklist](https://github.com/hagezi/dns-blocklists)
- [abuse.ch URLhaus Database](https://urlhaus.abuse.ch)
- [DandelionSprout Anti-Malware](https://github.com/DandelionSprout/adfilt)
- [Scam Blocklist by durablenapkin](https://github.com/durablenapkin/scamblocklist)
- [Spam404 Verified Database](https://github.com/Spam404/lists)
- [Ultimate Hosts Blacklist](https://github.com/Ultimate-Hosts-Blacklist/Ultimate.Hosts.Blacklist)
- [OSINT DigitalSide Threat-Intel](https://osint.digitalside.it)
- [Phishing Army Extended Feed](https://phishing.army)
- [Energized Protection Blu List](https://github.com/HorusTeknique/EnergizedBlu)
- [NoCoin Crypto Miner Blocklist by hoshsadiq](https://github.com/hoshsadiq/adblock-nocoin-list)

### Telemetry, Smart TVs & Mobile Spyware (9 Sources)
- [Perflyst SmartTV Telemetry Blocklist](https://github.com/Perflyst/PiHoleBlocklist)
- [Perflyst Android Telemetry Filter](https://github.com/Perflyst/PiHoleBlocklist)
- [Perflyst Amazon FireTV Filter](https://github.com/Perflyst/PiHoleBlocklist)
- [AdguardMobileSpyware by r-a-y](https://github.com/r-a-y/mobile-hosts)
- [AdguardMobileAds by r-a-y](https://github.com/r-a-y/mobile-hosts)
- [WindowsSpyBlocker by crazy-max](https://github.com/crazy-max/WindowsSpyBlocker)
- [NextDNS Metadata Tracking Rulesets](https://github.com/nextdns/metadata) (Alexa, Apple, Huawei, Roku, Samsung, Sonos, Windows, Xiaomi)
- [ChadMayfield Pi-hole Blocklists](https://github.com/chadmayfield/my-pihole-blocklists)
- [DoH Servers Blocklist by oneoffdallas](https://github.com/oneoffdallas/dohservers)

### The Firebog Collection (10 Sources)
- [The Firebog Lists](https://firebog.net): AdguardDNS, Admiral, Easylist, Easyprivacy, Prigent-Ads, Prigent-Crypto, Prigent-Malware, RPiList-Malware, RPiList-Phishing, w3kbl.

### The Block List Project (11 Categories)
- [The Block List Project](https://github.com/blocklistproject/Lists): Ads, Tracking, Malware, Phishing, Scam, Ransomware, Fraud, Abuse, Crypto, Drugs, Gambling.

### Upstream DNS Resolvers (13 Anycast Proxies)
| Provider | Primary IP | Secondary IP |
| :--- | :--- | :--- |
| **Google Public DNS** | `8.8.8.8` | `8.8.4.4` |
| **Cloudflare DNS** | `1.1.1.1` | `1.0.0.1` |
| **Quad9 Threat-Blocking DNS** | `9.9.9.9` | `149.112.112.112` |
| **Cisco OpenDNS** | `208.67.222.222` | `208.67.220.220` |
| **AdGuard Default DNS** | `94.140.14.14` | `94.140.15.15` |
| **CleanBrowsing Security** | `185.228.168.9` | — |
| **Alternate DNS** | `76.76.19.19` | — |
| **Verisign Public DNS** | `64.6.64.6` | — |

*A full, machine-readable list of every source is saved to `CREDITS.txt` in your `dns-adblocker` folder.*

---

<a id="disclaimer"></a>
## ⚠️ Disclaimer

1. **Educational & Defensive Purpose:** This tool is for privacy protection, speed improvement and defensive domain filtering.
2. **First-Party Ads:** DNS-level blocking cannot read encrypted HTTPS content. Ads served from the same domain as the main content (such as YouTube in-stream ads) cannot be blocked this way without breaking playback.
3. **Application Compatibility:** Some apps may misbehave if their tracking endpoints are blocked. Use the Whitelist (menu **[6]**) to unblock any site you need.
4. **No Guarantee:** This software is provided **"AS IS"**, without warranty of any kind. The author is not responsible for network misconfiguration or service interruptions. No ad-blocking or DNS tool works perfectly on every device or network.

---

<a id="license"></a>
## 📄 License

```text
Copyright (c) 2026-2027 Amit Mandovkar

This software is free to use and free to share.

- Source code is NOT provided.
- Do not reverse-engineer, decompile, rebrand or resell it.
- Provided "AS IS", without warranty.
```

---

<p align="center">
  <a href="https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git"><img src="https://img.shields.io/badge/GitHub-AmitMandovkar-black?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <img src="https://img.shields.io/badge/Made_in-Madhya_Pradesh,_India-orange?style=for-the-badge" alt="India"/>
</p>

---

<a id="frequently-asked-questions"></a>
## ❓ Frequently Asked Questions

**Q: Does `amit-dab` need root on Android?**<br>
A: No. It runs on a normal port (`8053`) entirely within Termux, with no root required.

**Q: Does it drain the battery?**<br>
A: No. It is an event-driven service that stays quiet between requests, so it barely uses any power. Unlike VPN-based blockers that process all traffic constantly, this tool only acts when a domain needs checking.

**Q: How do I update the blocklist?**<br>
A: Open `amit-dab` and press **[4]**. It downloads, deduplicates and reloads rules from all 80+ sources automatically.

**Q: I changed the proxy port but now it shows "no internet". What do I do?**<br>
A: Turn **Private DNS off**, check the internet works, then turn **Private DNS back on**. (The tool's port change is zero-downtime, so this should rarely be needed — it only clears a stale cache on the phone.)

**Q: A website stopped working. How do I fix it?**<br>
A: Press **[6] Whitelist** and add that domain. It will load normally again immediately.

**Q: Is the code safe — can I trust an obfuscated tool?**<br>
A: Yes. The `.deb` uses obfuscation only to protect the author's work from copying and tampering — it does not change what the tool does. The tool runs **only on your device**, sends **no data anywhere**, and you can stop or uninstall it at any time, so you are always in full control.

---

<div align="center">

**Copyright © 2026-2027 Amit Mandovkar | Free to Use & Share**

<p align="center">
  <img src="https://img.shields.io/badge/Verified-Safe_%26_Clean-brightgreen?style=flat-square&logo=shield&logoColor=white" alt="Verified Safe"/>
  <img src="https://img.shields.io/badge/Privacy-First-blue?style=flat-square&logo=shield&logoColor=white" alt="Privacy"/>
  <img src="https://img.shields.io/badge/No_Telemetry-red?style=flat-square" alt="No Telemetry"/>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,100:00ff9d&height=140&section=footer&animation=sliding" alt="Footer"/>

</div>
