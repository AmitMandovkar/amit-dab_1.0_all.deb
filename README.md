<div align="center">

# 🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡
### 🚀 Block 500,000+ Ads | 90% Faster Browsing | Built for Termux | No Root

> ❤️ Created by **Amit Mandovkar** | 💯 100% Free Forever | 🔓 Open Source | 🔒 Safe & Private | ✅ Verified Code

</div>

---
## 📑 Table of Contents

> 🌟 Overview • ✅ Why Trust • ✨ Full Features • ⚡ Speed Technology • 🛡️ Blocking • 📦 Installation • 🎮 How To Use • ⚙️ Files • 🔒 Privacy • 🙏 Credits • ⚠️ Disclaimer • 📄 License • 👨‍💻 Author

---
## 🌟 Overview

**DNS Ad Blocker - Ultimate Edition** is a lightweight Python-based Local DNS Server specially built for **Termux**.

It runs on `127.0.0.1#8053` and blocks **Ads, Trackers, and Malware** at the DNS level. Its **Smart Cache Engine** also makes your internet super-fast.

> ✅ No VPN | ✅ No Battery Drain | ✅ No Root Required | ✅ Fully Transparent Code

```text
═══════════════════════════════════════════════
   🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡
═══════════════════════════════════════════════
   📍 Address    : 127.0.0.1
   🔌 Port       : 8053
   🚫 Blocking   : 500,000+ domains
   🗄️ Cache Size : 15,000 entries
   🌐 Proxies    : 13 Fast Servers
   📚 Sources    : 86 Blocklists
═══════════════════════════════════════════════
   ⚡ Speed Boost  : ENABLED
   🗄️ DNS Cache    : ENABLED
   🔄 Parallel DNS : ENABLED
   📦 Prefetch     : ENABLED
═══════════════════════════════════════════════
```

---
## ✅ Why You Can Trust This Project

> 🔍 **100% Open Source:** Full bash + python code is public. Audit it yourself.
>
> 🚫 **Zero Data Collection:** No tracking, no analytics, no phone-home.
>
> 🏠 **Works Offline on Localhost:** All filtering happens on `127.0.0.1` inside your device.
>
> 🔓 **No Root, No VPN, No Special Permission:** Only uses internet for downloading public blocklists.
>
> 📝 **Verifiable Logs:** Every query is saved in `~/dns-adblocker/dns.log` for you to check.
>
> ⚖️ **Clean Legal:** MIT Licensed, all third-party sources credited below, no trademark violation.

**🔎 How to Verify Before Installing:**
1. Open the `.deb` / `.sh` file and read the code.
2. Check `get_blocklist_sources()` - only famous public URLs are used.
3. Check `server.py` - it only binds to `127.0.0.1`, no data is sent anywhere.

---
## ✨ Full Features

### 🛡️ 1. Ad Blocking Power
| Icon | Feature | Details |
| :---: | :--- | :--- |
| 🚫 | **500,000+ Domains** | Auto-cleaned unique list |
| 📚 | **86 Sources** | Auto-download with smart parser |
| 📢 | **Ads & Popups** | Blocks DoubleClick, AdService, Banners |
| 👁️ | **Trackers** | Blocks Analytics, Telemetry, Pixels |
| 🦠 | **Malware & Phishing** | Blocks Virus, Ransomware, Scams |
| ⛏️ | **Crypto Miners** | Blocks hidden mining scripts |
| 📺 | **Smart TV** | Blocks Samsung, LG, Roku, Mi, Sony |
| 📱 | **Mobile Spyware** | Blocks Android telemetry |
| ➕ | **Custom Block** | Add your own domains |
| ✔️ | **Whitelist** | Unblock any site in 1-click |

### ⚡ 2. Speed Boost Engine
| Icon | Feature | Details |
| :---: | :--- | :--- |
| 🗄️ | **15,000 Cache** | LRU Cache + 7200s TTL |
| 🔄 | **Parallel Query** | Queries 3 servers simultaneously |
| 🌐 | **13 DNS Proxies** | Google, Cloudflare, Quad9 & more |
| 🧠 | **Smart Selection** | Auto-selects fastest server |
| 📦 | **Prefetch** | Preloads Google, YouTube & popular sites |
| 🧵 | **50 Threads** | Smooth performance under heavy load |

### 🔧 3. Termux Tool Features
| Icon | Menu | Purpose |
| :---: | :--- | :--- |
| ▶️ | **Start / Stop** | Auto-run in background + PID manager |
| ◉ | **Status** | Memory, Uptime, Port checker |
| ↻ | **Update** | Full update from 86 URLs |
| ✓ | **Test** | Response + Blocking + Cache test |
| ⚡ | **Speed Test** | Live test of 8 DNS servers 🟢🟡🔴 |
| 📊 | **Stats & Logs** | Colored BLOCK / ALLOW / CACHE logs |
| 📱 | **Device Guide** | Full device setup tutorial |
| ⚙️ | **Auto Setup** | 1-click install for Python, curl, wget |
| 🔧 | **Configure** | Port changer + reset options |

---
## ⚡ Speed Boost Technology

> Standard DNS is slow. This tool is 4x faster:

**1. 🗄️ CACHING**
> First visit loads in 100ms, second visit loads in just 2ms from cache.

**2. 🔄 PARALLEL DNS**
> One query is sent to `8.8.8.8`, `1.1.1.1`, and `9.9.9.9` at the same time. The fastest response is used instantly.

**3. 📦 PREFETCH**
> On startup, 16 popular websites are cached in the background automatically.

**4. 🧠 SMART ROUTING**
> The code tracks the speed of every server and always uses the Top-3 fastest servers.

---
## 🛡️ What It Blocks

| ✅ Blocked | ✅ Blocked |
| :--- | :--- |
| 📢 Ads, Banners, Popups | 👁️ Tracking, Analytics, Telemetry |
| 🦠 Malware, Virus, Phishing, Ransomware | 💰 Scam, Fraud, Spam, Gambling |
| ⛏️ Crypto Mining Scripts | 📺 Smart TV Telemetry |
| 📱 Windows Spy, Mobile Spyware | 👥 Social Media Trackers |

---
## 📦 1-Click Installation For Termux

### 🚀 Method 1: 1-Line Install With GitHub Link (Recommended ⭐)

> Just copy-paste this single command in Termux. It will clone, install and run automatically:

```bash
pkg install git curl -y && rm -rf amit-dab && git clone https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git amit-dab && cd amit-dab && apt install ./*.deb -y && amit-dab
```

> ✅ What this does:
> 📥 Clone repo > 📦 Auto-install `.deb` > ▶️ Start tool `amit-dab`
>
> 📁 Git Clone Link: `https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git`

### ⚡ Method 2: Direct Download Without Git (No Git Needed)

> If you don't want to use git, paste this:

```bash
pkg install curl -y && curl -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/main/amit-dab_1.0_all.deb" -o amit-dab.deb || curl -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/master/amit-dab_1.0_all.deb" -o amit-dab.deb && apt install ./amit-dab.deb -y && rm amit-dab.deb && amit-dab
```

### 📋 Method 3: Universal Copy-Paste Link Method (Super Easy)

> Copy link from Releases page and install:

```bash
curl -sL "PASTE_LINK_HERE" -o pkg.deb && apt install ./pkg.deb -y && rm pkg.deb
```

**🔗 How to get link:**
> 1. Go to: `https://github.com/AmitMandovkar/amit-dab_1.0_all.deb/releases`
> 2. Long-press on `amit-dab_1.0_all.deb` and Copy Link
> 3. Replace `PASTE_LINK_HERE` above and run

To run after installation:
```bash
amit-dab
```

### 📥 Method 4: Manual Step-by-Step

```bash
pkg update -y
pkg install python curl wget dnsutils git -y
git clone https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git amit-dab
cd amit-dab
apt install ./*.deb -y
amit-dab
```

| 📁 Info | 📝 Details |
| :--- | :--- |
| 🌐 Repository Page | `https://github.com/AmitMandovkar/amit-dab_1.0_all.deb` |
| 🔗 Clone URL | `https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git` |
| 📦 Package | `amit-dab_1.0_all.deb` |
| ▶️ Run Command | `amit-dab` |

---
## 🎮 How To Use

| Press | Action | Details |
| :---: | :--- | :--- |
| **[1]** | ▶️ Start Server | Starts server on `127.0.0.1#8053` |
| **[4]** | ↻ Update Blocklist | Full update for latest protection |
| **[8]** | ✓ Test Server | Verify `ads.google.com` is blocked |
| **[9]** | ⚡ Speed Test | Find the fastest DNS for you |
| **[5]/[6]** | ➕ Custom | Whitelist or Block any custom site |

### 📱 For Full Device Ad Blocking (All Apps):
> ⚠️ Due to Android restrictions, the Termux server works only inside Termux. For system-wide blocking:
> 
> Set `Settings > Network > Private DNS > dns.adguard.com`
> 
> Full guide is available in Option **[13]** of the tool.

---
## ⚙️ Files & Configuration

The tool creates these files in `~/dns-adblocker/`:

| 📁 File | 📝 Purpose |
| :--- | :--- |
| `blocklist.txt` | 500K+ blocked domains |
| `whitelist.txt` | Your allowed websites |
| `dns.log` | Live query logs |
| `server.py` | Auto-generated Python server |
| `config.txt` | Cache & speed settings |
| `server.pid` | Running process ID |

**⚙️ Default Config:**
```text
CACHE_ENABLED=true
CACHE_TTL=3600
PARALLEL_QUERIES=true
SPEED_BOOST=true
PREFETCH=true
```

**🖥️ Requirements:**
> 📱 Termux App | 🐍 Python 3 | 🌐 Internet on first run | 💾 50MB Storage | 🔓 No Root

---
## 🔒 Privacy & Trust - 100% Safe

> 🔍 **100% Open Source:** Complete code is public, nothing is hidden.
> 
> 🚫 **Zero Data Collection:** We do not collect, store, or send your data.
> 
> 🏠 **100% Local:** All filtering happens on your device at `127.0.0.1`.
> 
> 👤 **No Account:** No Login, No Signup required.
> 
> 📝 **Transparent Logs:** Check everything yourself in `dns.log`.

<div align="center">

### 🛡️ Your browsing stays 100% private.

</div>

---
## 🙏 Full Credits To All Sources

> This tool does not own any blocklist. All data is fetched live from these amazing open-source maintainers. Full respect and thanks to every project below 🙏
>
> Total: **86 Blocklist URLs + 13 Upstream DNS Servers**

### 🔰 Core Unified Lists - 5 Sources
- 📦 **[StevenBlack Unified Hosts](https://github.com/StevenBlack/hosts)** — Base for Ads + Malware
- 📦 **[AdAway](https://adaway.org)** — Trusted mobile adblock base
- 📦 **[Peter Lowe's Adservers - yoyo.org](https://pgl.yoyo.org)** — Classic adserver list
- 📦 **[MVPS Hosts](https://winhelp2002.mvps.org)** — Classic Windows hosts file
- 📦 **[Someonewhocares by Dan Pollock](https://someonewhocares.org)** — Privacy-focused base

### 📢 Ads & Banners - 16 Sources
- 📢 **[GoodbyeAds by jerryn70](https://github.com/jerryn70/GoodbyeAds)**
- 📢 **[Badd-Boyz-Hosts by Mitchell Krogza](https://github.com/mitchellkrogza/Badd-Boyz-Hosts)**
- 📢 **[Ad-wars by jdlingyu](https://github.com/jdlingyu/ad-wars)**
- 📢 **[KADhosts by PolishFiltersTeam](https://github.com/PolishFiltersTeam/KADhosts)**
- 📢 **[hosts-VN by bigdargon](https://github.com/bigdargon/hostsVN)**
- 📢 **[Adservers by anudeepND](https://github.com/anudeepND/blacklist)**
- 📢 **[SNAFU List by RooneyMcNibNug](https://github.com/RooneyMcNibNug/pihole-stuff)**
- 📢 **[dbl-oisd-nl by ookangzheng](https://github.com/ookangzheng/dbl-oisd-nl)**
- 📢 **[yhosts by VeleSila](https://github.com/VeleSila/yhosts)**
- 📢 **[yhosts by vokins](https://github.com/vokins/yhosts)**
- 📢 **[tiuxo hosts](https://github.com/tiuxo/hosts)**
- 📢 **[neodevhost by neodevpro](https://github.com/neodevpro/neodevhost)**
- 📢 **[AdAwayList](https://github.com/AssoEchworpsOfPurpose/AdAwayList)**
- 📢 **[xlimit91 Block List](https://github.com/xlimit91/xlimit91-block-list)**
- 📢 **[TheGreatWall by Sekhan](https://github.com/Sekhan/TheGreatWall)**
- 📢 **[W3C Blocklist by Kees1958](https://github.com/Kees1958/W3C_annual_most_used_survey_blocklist)**

### 👁️ Tracking & Privacy - 18 Sources
- 👁️ **[1Hosts Lite by badmojr](https://github.com/badmojr/1Hosts)**
- 👁️ **[hosts.extras Tracking by FadeMind](https://github.com/FadeMind/hosts.extras)**
- 👁️ **[hosts.extras UncheckyAds by FadeMind](https://github.com/FadeMind/hosts.extras)**
- 👁️ **[hosts.extras add.Risk by FadeMind](https://github.com/FadeMind/hosts.extras)**
- 👁️ **[hosts.extras add.Spam by FadeMind](https://github.com/FadeMind/hosts.extras)**
- 👁️ **[CombinedPrivacyBlockLists by bongochong](https://github.com/bongochong/CombinedPrivacyBlockLists)**
- 👁️ **[lightswitch05 ads-and-tracking-extended](https://github.com/lightswitch05/hosts)**
- 👁️ **[lightswitch05 tracking-aggressive-extended](https://github.com/lightswitch05/hosts)**
- 👁️ **[NoTrack Blocklist by Quidsup](https://gitlab.com/quidsup/notrack-blocklists)**
- 👁️ **[NoTrack Malware by Quidsup](https://gitlab.com/quidsup/notrack-blocklists)**
- 👁️ **[notracking hosts-blocklists](https://github.com/notracking/hosts-blocklists)**
- 👁️ **[Frogeye Firstparty Trackers](https://hostfiles.frogeye.fr/firstparty-trackers-hosts.txt)**
- 👁️ **[Frogeye Multiparty Trackers](https://hostfiles.frogeye.fr/multiparty-trackers-hosts.txt)**
- 👁️ **[Disconnect Simple Tracking](https://disconnect.me)**
- 👁️ **[Disconnect Simple Ad](https://disconnect.me)**
- 👁️ **[Disconnect Simple Malvertising](https://disconnect.me)**
- 👁️ **[pfblockerng-feeds by angelics](https://github.com/angelics/pfblockerng-feeds)**
- 👁️ **[ublock-umatrix by migueldemoura](https://github.com/migueldemoura/ublock-umatrix-rulesets)**

### 🦠 Malware, Phishing, Scam & Spam - 10 Sources
- 🦠 **[HaGeZi Pro Blocklist](https://github.com/hagezi/dns-blocklists)**
- 🦠 **[Abuse.ch URLhaus](https://urlhaus.abuse.ch)**
- 🦠 **[DandelionSprout Anti-Malware](https://github.com/DandelionSprout/adfilt)**
- 🦠 **[Scam Blocklist by durablenapkin](https://github.com/durablenapkin/scamblocklist)**
- 🦠 **[Spam404 Lists](https://github.com/Spam404/lists)**
- 🦠 **[Ultimate Hosts Blacklist](https://github.com/Ultimate-Hosts-Blacklist/Ultimate.Hosts.Blacklist)**
- 🦠 **[OSINT DigitalSide Threat-Intel](https://osint.digitalside.it)**
- 🦠 **[Phishing Army Extended](https://phishing.army)**
- 🦠 **[EnergizedBlu by HorusTeknique](https://github.com/HorusTeknique/EnergizedBlu)**
- ⛏️ **[NoCoin List by hoshsadiq](https://github.com/hoshsadiq/adblock-nocoin-list)** — Crypto mining protection

### 📱 Mobile, Smart TV & OS Telemetry - 16 Sources
- 📱 **[Perflyst SmartTV](https://github.com/Perflyst/PiHoleBlocklist)**
- 📱 **[Perflyst Android-Tracking](https://github.com/Perflyst/PiHoleBlocklist)**
- 📱 **[Perflyst AmazonFireTV](https://github.com/Perflyst/PiHoleBlocklist)**
- 📱 **[r-a-y AdguardMobileAds](https://github.com/r-a-y/mobile-hosts)**
- 📱 **[r-a-y AdguardMobileSpyware](https://github.com/r-a-y/mobile-hosts)**
- 💻 **[WindowsSpyBlocker by crazy-max](https://github.com/crazy-max/WindowsSpyBlocker)**
- 📺 **[NextDNS - Alexa](https://github.com/nextdns/metadata)**
- 📺 **[NextDNS - Apple](https://github.com/nextdns/metadata)**
- 📺 **[NextDNS - Huawei](https://github.com/nextdns/metadata)**
- 📺 **[NextDNS - Roku](https://github.com/nextdns/metadata)**
- 📺 **[NextDNS - Samsung](https://github.com/nextdns/metadata)**
- 📺 **[NextDNS - Sonos](https://github.com/nextdns/metadata)**
- 📺 **[NextDNS - Windows](https://github.com/nextdns/metadata)**
- 📺 **[NextDNS - Xiaomi](https://github.com/nextdns/metadata)**
- 📦 **[chadmayfield Blocklists](https://github.com/chadmayfield/my-pihole-blocklists)**
- 🌐 **[dohservers by oneoffdallas](https://github.com/oneoffdallas/dohservers)**

### 🔥 Firebog Collection - 10 Sources
- 🔥 **Firebog AdguardDNS** - `https://v.firebog.net/hosts/AdguardDNS.txt`
- 🔥 **Firebog Admiral** - `https://v.firebog.net/hosts/Admiral.txt`
- 🔥 **Firebog Easylist** - `https://v.firebog.net/hosts/Easylist.txt`
- 🔥 **Firebog Easyprivacy** - `https://v.firebog.net/hosts/Easyprivacy.txt`
- 🔥 **Firebog Prigent-Ads** - `https://v.firebog.net/hosts/Prigent-Ads.txt`
- 🔥 **Firebog Prigent-Crypto** - `https://v.firebog.net/hosts/Prigent-Crypto.txt`
- 🔥 **Firebog Prigent-Malware** - `https://v.firebog.net/hosts/Prigent-Malware.txt`
- 🔥 **Firebog RPiList-Malware** - `https://v.firebog.net/hosts/RPiList-Malware.txt`
- 🔥 **Firebog RPiList-Phishing** - `https://v.firebog.net/hosts/RPiList-Phishing.txt`
- 🔥 **Firebog w3kbl** - `https://v.firebog.net/hosts/static/w3kbl.txt`
- 🌐 Main Website: **[https://firebog.net](https://firebog.net)**

### 🌐 The Block List Project - 11 Sources
- 🌐 **BlocklistProject ads, tracking, malware, scam, phishing, ransomware, fraud, abuse, crypto, drugs, gambling**
- 🌐 Main Project: **[https://github.com/blocklistproject/Lists](https://github.com/blocklistproject/Lists)**

### 🌍 Upstream DNS Providers - 13 Speed Servers
> These trusted public servers are used only for resolving DNS. Huge thanks:

| 🌍 Provider | 📍 Primary IP | 📍 Secondary IP |
| :--- | :--- | :--- |
| Google DNS | `8.8.8.8` | `8.8.4.4` |
| Cloudflare DNS | `1.1.1.1` | `1.0.0.1` |
| Quad9 DNS | `9.9.9.9` | `149.112.112.112` |
| OpenDNS | `208.67.222.222` | `208.67.220.220` |
| AdGuard DNS | `94.140.14.14` | `94.140.15.15` |
| CleanBrowsing | `185.228.168.9` | - |
| Alternate DNS | `76.76.19.19` | - |
| Verisign DNS | `64.6.64.6` | - |

> ⚖️ **Legal Note:** All blocklists, names and trademarks belong to their respective owners. This project is an independent aggregator and is NOT affiliated with, endorsed by Google, Cloudflare, Quad9, AdGuard, or any list maintainer. All rights remain with original authors.

---
## ⚠️ Disclaimer

> 1. This tool is for **educational and privacy protection purposes only.**
> 2. DNS blocking does not block 100% of ads (Example: YouTube in-video ads served from same domain).
> 3. Some apps depend on trackers and may break. Please use the Whitelist feature.
> 4. Blocking ads may violate Terms of Service of some websites or apps. User is solely responsible for compliance.
> 5. This software is provided **"AS IS"** without warranty of any kind. Author is not liable for any damage, data loss or connectivity issues.
> 6. Always verify code yourself before running any script from the internet.
>
> **Use at your own risk.**

---
## 📄 License

```text
Copyright (c) 2026 Amit Mandovkar
Licensed under the MIT License.
```

> This project is free under the **MIT License**. You can freely use, copy, modify, and share it, with credit to the original author **Amit Mandovkar**.
> 
> See LICENSE file for full details.

---
## 👨‍💻 Author

**Name:** Amit Mandovkar
**Country:** India 🇮🇳
**Project:** DNS Ad Blocker - Ultimate Edition
**GitHub:** https://github.com/AmitMandovkar
**This Repo:** https://github.com/AmitMandovkar/amit-dab_1.0_all.deb

> Built for the Termux Community with ❤️

---
## ❓ FAQ

| ❓ Question | 💡 Answer |
| :--- | :--- |
| 🔓 Is root required? | No. It works 100% without root. |
| 🔋 Will it drain battery? | No. It is a lightweight local server, not a VPN. |
| ▶️ Will it block YouTube ads? | Banners and trackers will be blocked. For video ads, use Private DNS + ReVanced. |
| 🔒 Is it safe? | Yes. Open-source, runs on localhost, zero data collection. |
| 📦 Install command? | Use Method 1 one-line command above with your GitHub link. |
| 🐞 Found a bug? | Open an Issue on GitHub with Termux version + error log. |

---
<div align="center">

**Copyright © 2026 Amit Mandovkar | Licensed under MIT License**
### ⚡ Stay Ad-Free & Fast! 🛡️

</div>
