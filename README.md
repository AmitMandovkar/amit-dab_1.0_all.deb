<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff9d,100:00d4ff&height=200&section=header&text=DNS%20AD%20BLOCKER&fontSize=42&fontColor=000000&animation=fadeIn&fontAlignY=38&desc=ULTIMATE%20EDITION%20%E2%9A%A1%20No%20Root%20Required&descAlignY=62&descSize=20" alt="DNS Ad Blocker Header"/>

<div align="center">

# 🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡
### High-Performance DNS Sinkhole & Network Accelerator Built for Termux (No Root Required)

> Created by **Amit Mandovkar** | Open Source | MIT License | Privacy-First Architecture

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=18&duration=3000&pause=1000&color=00FF9D&center=true&vCenter=true&width=800&lines=500%2C000%2B+Verified+Unique+Domains;86+Trusted+Global+Blocklists;13+Anycast+DNS+Proxies;15%2C000+Entries+LRU+Cache;100%25+Open+Source+%7C+Privacy-First" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://github.com/AmitMandovkar/amit-dab_1.0_all.deb"><img src="https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge&logo=tag&logoColor=white" alt="Version"/></a>
  <a href="#-license"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge&logo=open-source-initiative&logoColor=white" alt="License"/></a>
  <img src="https://img.shields.io/badge/Termux-Ready-00d4ff?style=for-the-badge&logo=android&logoColor=white" alt="Termux"/>
  <img src="https://img.shields.io/badge/Root-Not_Required-orange?style=for-the-badge&logo=android&logoColor=white" alt="No Root"/>
  <img src="https://img.shields.io/badge/Python-3.x-yellow?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Rules-500K+-red?style=for-the-badge&logo=shield&logoColor=white" alt="Rules"/>
  <img src="https://img.shields.io/badge/Blocklists-86-purple?style=for-the-badge&logo=list&logoColor=white" alt="Blocklists"/>
  <img src="https://img.shields.io/badge/Upstreams-13-cyan?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Upstreams"/>
</p>

<p align="center">
  <a href="https://github.com/AmitMandovkar/amit-dab_1.0_all.deb/stargazers"><img src="https://img.shields.io/github/stars/AmitMandovkar/amit-dab_1.0_all.deb?style=social" alt="Stars"/></a>
  <a href="https://github.com/AmitMandovkar/amit-dab_1.0_all.deb/network/members"><img src="https://img.shields.io/github/forks/AmitMandovkar/amit-dab_1.0_all.deb?style=social" alt="Forks"/></a>
  <a href="https://github.com/AmitMandovkar/amit-dab_1.0_all.deb/watchers"><img src="https://img.shields.io/github/watchers/AmitMandovkar/amit-dab_1.0_all.deb?style=social" alt="Watchers"/></a>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=AmitMandovkar.amit-dab_1.0_all.deb" alt="Visitors"/>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,bash,linux,android,git,github" alt="Tech Stack"/>
</p>

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Trust & Verification](#-trust--verification)
- [Core Architecture & Speed Engine](#-core-architecture--speed-engine)
- [Comprehensive Features](#-comprehensive-features)
- [What It Blocks](#-what-it-blocks)
- [Installation for Termux](#-installation-for-termux)
  - [Method 1: One-Line Git Installation (Recommended)](#method-1-one-line-git-installation-recommended-)
  - [Method 2: Direct Binary Download (No Git Required)](#method-2-direct-binary-download-no-git-required)
  - [Method 3: GitHub Releases Direct Download](#method-3-github-releases-direct-download)
  - [Method 4: Step-by-Step Manual Setup](#method-4-step-by-step-manual-setup)
- [How To Use](#-how-to-use)
- [Directory Structure & Configuration](#-directory-structure--configuration)
- [Privacy Policy](#-privacy-policy)
- [Third-Party Sources & Attribution](#-third-party-sources--attribution)
- [Disclaimer](#-disclaimer)
- [License](#-license)
- [Author & Contact](#-author--contact)
- [Frequently Asked Questions](#-frequently-asked-questions)

---

## 🌟 Overview

**DNS Ad Blocker - Ultimate Edition** (`amit-dab`) is a lightweight, multithreaded local DNS sinkhole and proxy accelerator engineered natively for the **Termux** environment on Android.

Operating locally on `127.0.0.1#8053`, it intercepts domain lookups and neutralizes advertisements, analytics telemetry, spyware, phishing domains, and crypto-miners before outbound requests leave your device. With an integrated Least-Recently-Used (LRU) cache engine and multi-upstream parallel query routing, it actively reduces network latency and speeds up everyday web browsing.

```text
═════════════════════════════════════════════════════════════════
             🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡
═════════════════════════════════════════════════════════════════
   📍 Bind Address : 127.0.0.1
   🔌 Service Port : 8053 (Configurable)
   🚫 Active Rules : 500,000+ Verified Unique Domains
   🗄️ Cache Size   : 15,000 Entries (7200s Dynamic TTL)
   🌐 Upstreams    : 13 Anycast DNS Proxies
   📚 Rule Sources : 86 Trusted Global Blocklists
═════════════════════════════════════════════════════════════════
   ⚡ Latency Reduction : Multi-Threaded Parallel Racing
   🗄️ In-Memory Cache   : High-Hit-Rate LRU Algorithm
   🔄 Fallback Routing  : Zero-Timeout Auto-Failover
   📦 Smart Prefetch    : Autonomous Background Resolution
═════════════════════════════════════════════════════════════════
```

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## ✅ Trust & Verification

Security, transparency, and user safety are fundamental to this project:

- **100% Open Source:** Both the Bash launcher (`/data/data/com.termux/files/usr/bin/amit-dab`) and the core Python daemon (`server.py`) are unminified, plain-text scripts.
- **Strict Localhost Binding:** The service binds exclusively to loopback address `127.0.0.1`. It is physically unreachable from external networks, cellular gateways, or local Wi-Fi peers.
- **Zero Telemetry:** No user traffic, domain queries, device specs, or telemetry records are collected, stored, or transmitted to any remote server.
- **Independent Package Audit:** You can inspect the complete contents of the package directly in Termux before installing:
  ```bash
  dpkg-deb -c amit-dab_1.0_all.deb
  dpkg-deb -R amit-dab_1.0_all.deb ./extracted_pkg/
  ```

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## ⚡ Core Architecture & Speed Engine

Standard single-threaded DNS lookups introduce latency. `amit-dab` accelerates lookups through four primary mechanisms:

1. **In-Memory LRU Cache Engine:** Repeated queries for cached records resolve locally in approximately **1ms to 2ms**, completely bypassing cellular and Wi-Fi latency.
2. **Parallel Upstream Racing:** Uncached queries are dispatched simultaneously to three randomized high-speed Anycast upstream DNS servers. The fastest response is accepted immediately, discarding slower redundant replies.
3. **Autonomous Domain Prefetching:** High-frequency endpoints (search engines, major CDNs, operating system services) are proactively refreshed upon daemon startup to ensure instant cache hits.
4. **Multi-Threaded Concurrency:** Powered by Python's `concurrent.futures.ThreadPoolExecutor` with up to 50 concurrent worker threads, preventing connection bottlenecks during heavy multi-tab browsing.

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## ✨ Comprehensive Features

### 🛡️ 1. Filtering & Threat Protection
| Feature | Technical Specification |
| :--- | :--- |
| **Active Ruleset** | 500,000+ deduplicated, normalized hostnames |
| **Upstream Curators** | 86 verified public domain lists aggregated on-demand |
| **Commercial Ads** | Blocks display networks, popups, video ads, and banner delivery servers |
| **Telemetry Protection** | Neutralizes tracking endpoints on Android, Windows, Samsung, Xiaomi, and Smart TVs |
| **Threat Defense** | Restricts command-and-control (C2) servers, botnets, malware, and phishing portals |
| **Crypto-Mining Shield** | Blocks in-browser JavaScript miners and unauthorized WebSockets |
| **Custom Rules** | User-managed `/whitelist.txt` and `/blocklist.txt` with instantaneous reload |

### ⚡ 2. Network Performance Specs
| Component | Metric |
| :--- | :--- |
| **Local Cache** | 15,000 entries managed with Least-Recently-Used (LRU) eviction |
| **Cache TTL** | 7,200 seconds dynamic default (customizable via configuration) |
| **Upstream Proxies** | 13 Anycast endpoints (Cloudflare, Google, Quad9, AdGuard, OpenDNS, CleanBrowsing, Verisign) |
| **Thread Capacity** | 50 persistent parallel workers |
| **Port Allocation** | Unprivileged port `8053` default (no root privileges needed) |

### 🔧 3. Terminal Control Interface
| Command Option | Functionality |
| :---: | :--- |
| **[1] / [2]** | Start / Stop background daemon with PID state management |
| **[3]** | Check operational status, memory consumption, port status, and active uptime |
| **[4]** | Perform full live update and normalization from all 86 list sources |
| **[5] / [6]** | Whitelist or block custom hostnames instantly |
| **[8]** | Execute automated resolution diagnostics (verifies block response and cache speed) |
| **[9]** | Live multi-server latency benchmark to discover the fastest DNS for your ISP |
| **[10]** | Real-time ANSI colored query monitor (BLOCK / ALLOW / CACHE) |

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## 🛡️ What It Blocks

| Category | Typical Blocked Targets |
| :--- | :--- |
| **Advertising** | Banner networks, programmatic ad brokers, tracking scripts, ad-delivery APIs |
| **Behavioral Trackers** | Analytics beacons, tracking pixels, user session loggers |
| **Malicious Endpoints** | Ransomware distributors, credential harvesting portals, scam sites |
| **OS Telemetry** | Diagnostic tracking from Android, Windows, iOS, and OEM skins |
| **IoT & Smart TV Trackers** | Background metrics on Samsung, Roku, LG, Sony, and Xiaomi Smart TVs |
| **Cryptojacking** | Unauthorized browser-based mining scripts and WebSockets |

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## 📦 Installation for Termux

Choose any of the verified methods below. Every method uses the native Debian package manager (`dpkg -i`), preventing Termux repository errors.

### Method 1: One-Line Git Installation (Recommended ⭐)

This command installs core prerequisites, clones the verified repository, installs the `.deb` package via `dpkg`, and launches the program:

```bash
pkg update -y && pkg install git python curl dnsutils -y && rm -rf amit-dab && git clone https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git amit-dab && cd amit-dab && dpkg -i ./amit-dab_1.0_all.deb && amit-dab
```

### Method 2: Direct Binary Download (No Git Required)

This method fetches the binary package with verified HTTP status checks (`-f` flag) across branch names and installs it cleanly:

```bash
pkg update -y && pkg install curl python dnsutils -y && (curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/main/amit-dab_1.0_all.deb" -o amit-dab.deb || curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/master/amit-dab_1.0_all.deb" -o amit-dab.deb) && dpkg -i ./amit-dab.deb && rm -f ./amit-dab.deb && amit-dab
```

### Method 3: GitHub Releases Direct Download

If you prefer installing from a specific GitHub Release tag:

```bash
pkg update -y && pkg install curl python dnsutils -y && curl -f -sL "https://github.com/AmitMandovkar/amit-dab_1.0_all.deb/releases/latest/download/amit-dab_1.0_all.deb" -o amit-dab.deb && dpkg -i ./amit-dab.deb && rm -f ./amit-dab.deb && amit-dab
```

### Method 4: Step-by-Step Manual Setup

```bash
# 1. Update Termux package repositories
pkg update -y

# 2. Install runtime dependencies
pkg install git python curl wget dnsutils -y

# 3. Clone the official repository
git clone https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git amit-dab

# 4. Navigate into the cloned directory
cd amit-dab

# 5. Install the package using dpkg
dpkg -i ./amit-dab_1.0_all.deb

# 6. Launch the control center
amit-dab
```

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## 🎮 How To Use

Launch the interactive control terminal at any time by running:

```bash
amit-dab
```

### Quick Navigation
1. Press **`1`** to start the local DNS daemon on `127.0.0.1#8053`.
2. Press **`4`** to download and aggregate the latest rules from all 86 global blocklists.
3. Press **`8`** to run a local loopback diagnostic to verify that advertisement domains resolve to `0.0.0.0`.
4. Press **`9`** to benchmark upstream latency across all 13 integrated Anycast providers.

### System-Wide Android Integration
Because Android enforces process-level security boundaries, background applications in non-root Termux cannot rebind standard port 53 globally without a local VPN loop or root access.

For full-device protection across all installed Android applications:
```text
Android Settings > Network & Internet > Private DNS > Select 'Private DNS provider hostname':
dns.adguard.com  (or  family.cloudflare-dns.com)
```
*Comprehensive configuration guides for various Android skins are documented in menu option **[13]**.*

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## ⚙️ Directory Structure & Configuration

The package manages configuration, rulesets, and log outputs inside `~/dns-adblocker/`:

```text
$HOME/dns-adblocker/
├── blocklist.txt      # Normalized master list of 500,000+ filtered domains
├── whitelist.txt      # User-defined allowlist (overrides sinkhole rules)
├── dns.log            # Operational event and query audit log
├── server.py          # Multithreaded Python DNS engine
├── config.txt         # Runtime engine parameters
└── server.pid         # Active daemon process ID
```

### Default Parameters (`config.txt`)
```text
CACHE_ENABLED=true
CACHE_TTL=7200
CACHE_MAX_ENTRIES=15000
PARALLEL_QUERIES=true
PARALLEL_SERVER_COUNT=3
SPEED_BOOST=true
PREFETCH=true
MAX_WORKERS=50
DNS_BIND_PORT=8053
```

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## 🔒 Privacy Policy

- **Local Processing:** All domain resolution and filtering occurs strictly on your device inside Termux at `127.0.0.1`.
- **Zero Data Collection:** No query records, IP addresses, or hardware signatures are collected, stored, or phoned home.
- **Direct Upstream Queries:** Uncached queries are forwarded directly to standard recursive DNS providers (Google, Cloudflare, Quad9, OpenDNS) with no third-party proxy intercepting traffic.

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## 🙏 Third-Party Sources & Attribution

`amit-dab` is an independent aggregation and performance utility. It does not claim ownership of any third-party blocklist or upstream infrastructure. All domain lists and DNS services remain the intellectual property of their respective maintainers.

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
- [pfBlockerNG Feeds by angelics](https://github.com/angelics/pfblockerng-feeds)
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

### Telemetry, Smart TVs & Mobile Spyware (16 Sources)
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

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## ⚠️ Disclaimer

1. **Educational & Defensive Purpose:** This utility is designed strictly for privacy auditing, latency enhancement, and defensive domain filtering.
2. **First-Party Ads:** DNS sinkholes cannot inspect encrypted HTTPS payload data. Advertisements served directly from the same domain as primary media (such as YouTube in-stream video advertisements) cannot be blocked via DNS without breaking playback functionality.
3. **Application Compatibility:** Certain modern applications may fail to initialize if telemetry endpoints are unreachable. Users should utilize the built-in Whitelist management tool (`amit-dab` -> Option `[5]`) to unblock necessary service domains.
4. **Warranty Notice:** This software is provided **"AS IS"**, without warranty of any kind, express or implied. The author assumes no responsibility for network misconfiguration or operational interruptions.

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## 📄 License

```text
MIT License

Copyright (c) 2026 Amit Mandovkar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## 👨‍💻 Author & Contact

- **Lead Developer:** Amit Mandovkar
- **Origin:** Maharashtra, India 🇮🇳
- **GitHub Profile:** [https://github.com/AmitMandovkar](https://github.com/AmitMandovkar)
- **Project Repository:** [https://github.com/AmitMandovkar/amit-dab_1.0_all.deb](https://github.com/AmitMandovkar/amit-dab_1.0_all.deb)

<p align="center">
  <a href="https://github.com/AmitMandovkar"><img src="https://img.shields.io/badge/GitHub-AmitMandovkar-black?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <img src="https://img.shields.io/badge/Made_in-Maharashtra,_India-orange?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2Zz4=" alt="India"/>
</p>

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

## ❓ Frequently Asked Questions

**Q: Does `amit-dab` require root access on Android?**  
A: No. It operates on an unprivileged high port (`8053`) entirely within user space in Termux.

**Q: Does running this tool drain phone battery?**  
A: No. Unlike local VPN-based blocking applications which constantly process all device IP traffic through a virtual network interface, `amit-dab` is an event-driven Python daemon that remains idle between DNS queries.

**Q: How do I verify that the service is actively intercepting?**  
A: Run `amit-dab`, press `[8]` for automated diagnostics, or execute this command in a separate Termux session:
```bash
dig @127.0.0.1 -p 8053 doubleclick.net
```
If the output answers with `0.0.0.0`, the sinkhole is working as intended.

**Q: How can I update the local blocklist?**  
A: Open `amit-dab` and press `[4]`. The script will download, deduplicate, and reload rules from all 86 upstream sources automatically.

<p align="right"><a href="#readme">⬆ Back to Top</a></p>

---

<div align="center">

**Copyright © 2026 Amit Mandovkar | Released under the MIT License**

<p align="center">
  <img src="https://img.shields.io/badge/100%25-Open_Source-brightgreen?style=flat-square&logo=opensourceinitiative&logoColor=white" alt="Open Source"/>
  <img src="https://img.shields.io/badge/Privacy-First-blue?style=flat-square&logo=shield&logoColor=white" alt="Privacy"/>
  <img src="https://img.shields.io/badge/No_Telemetry-red?style=flat-square&logo=eyeoff&logoColor=white" alt="No Telemetry"/>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,100:00ff9d&height=140&section=footer" alt="Footer"/>

</div>
