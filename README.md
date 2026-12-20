<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#070d1a">
<title>🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡ | Amit Mandovkar</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{
--bg:#070d1a; --bg2:#0d152b; --card:#101a33; --card2:#131f3d;
--border:#1e2e5a; --text:#e6edf3; --muted:#8b9bb4;
--green:#00ff9d; --blue:#00d4ff; --purple:#7c3aed; --yellow:#ffcc00; --red:#ff4d6d;
}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{font-family:system-ui,-apple-system,Inter,Segoe UI,Roboto,Arial,sans-serif;background:radial-gradient(1000px 500px at 50% -100px,#1a2a5a 0%,var(--bg) 60%),var(--bg);color:var(--text);line-height:1.7;overflow-x:hidden}
a{color:var(--blue);text-decoration:none;word-break:break-word}
a:hover{color:var(--green);text-decoration:underline}
img{max-width:100%}
/* NAVBAR */
nav{position:sticky;top:0;z-index:1000;background:rgba(7,13,26,.85);backdrop-filter:blur(15px);-webkit-backdrop-filter:blur(15px);border-bottom:1px solid var(--border)}
.nav-inner{max-width:1150px;margin:auto;display:flex;align-items:center;justify-content:space-between;padding:12px 18px}
.logo{font-weight:800;font-size:1.05rem;display:flex;align-items:center;gap:10px;color:#fff;white-space:nowrap}
.logo i{background:linear-gradient(135deg,var(--green),var(--blue));-webkit-background-clip:text;-webkit-text-fill-color:transparent;font-size:1.4rem}
.nav-links{display:flex;gap:18px;align-items:center}
.nav-links a{color:var(--muted);font-size:.9rem;font-weight:600}
.nav-links a:hover{color:var(--green);text-decoration:none}
.btn-nav{background:linear-gradient(135deg,var(--green),var(--blue));color:#000!important;padding:8px 16px;border-radius:50px;font-weight:800!important}
.hamburger{display:none;background:none;border:1px solid var(--border);color:#fff;font-size:1.3rem;border-radius:10px;padding:6px 12px;cursor:pointer}
/* CONTAINER */
.container{max-width:1150px;margin:auto;padding:0 18px 60px}
/* HERO */
.hero{text-align:center;padding:55px 20px 40px;margin:20px 0 25px;background:linear-gradient(180deg,rgba(0,255,157,.08),rgba(0,212,255,.04));border:1px solid var(--border);border-radius:24px;position:relative;overflow:hidden}
.hero:before{content:'';position:absolute;top:0;left:0;right:0;height:4px;background:linear-gradient(90deg,var(--green),var(--blue),var(--purple),var(--green));background-size:300% 100%;animation:slide 5s linear infinite}
@keyframes slide{to{background-position:300% 0}}
.hero h1{font-size:clamp(1.7rem,5vw,3.2rem);line-height:1.2;font-weight:900;background:linear-gradient(90deg,#fff,var(--green),var(--blue));-webkit-background-clip:text;-webkit-text-fill-color:transparent;margin:10px 0}
.hero h3{color:var(--muted);font-weight:500;font-size:clamp(.95rem,2.5vw,1.2rem)}
.badges{display:flex;flex-wrap:wrap;justify-content:center;gap:10px;margin:22px 0}
.badge{display:inline-flex;align-items:center;gap:7px;background:#0a132e;border:1px solid var(--border);padding:7px 14px;border-radius:50px;font-size:.82rem;font-weight:700;color:var(--text)}
.badge i{color:var(--green)}
.hero-box{display:inline-block;text-align:left;background:#050b18;border:1px solid var(--border);border-radius:16px;padding:18px 20px;margin-top:10px;width:100%;max-width:700px;overflow-x:auto;font-family:ui-monospace,Menlo,Consolas,monospace;font-size:.85rem;line-height:1.6;box-shadow:0 10px 40px rgba(0,0,0,.5)}
.hero-box .hl{color:var(--green)}
/* SECTION CARDS */
section.card{background:linear-gradient(180deg,var(--card),var(--bg2));border:1px solid var(--border);border-radius:20px;padding:clamp(20px,4vw,36px);margin:22px 0;box-shadow:0 8px 30px rgba(0,0,0,.35)}
h2.sec{font-size:clamp(1.25rem,3.5vw,1.8rem);margin-bottom:18px;display:flex;align-items:center;gap:12px;flex-wrap:wrap;border-bottom:1px solid var(--border);padding-bottom:12px}
h2.sec i.fa-solid,h2.sec i.fa-brands{width:42px;height:42px;display:inline-flex;align-items:center;justify-content:center;background:linear-gradient(135deg,var(--green),var(--blue));color:#000;border-radius:12px;font-size:1.1rem;flex-shrink:0}
h3{margin:22px 0 12px;color:var(--green);font-size:1.1rem}
p, li{color:#d0d9e8;font-size:.96rem}
ul,ol{padding-left:22px;margin:12px 0}
li{margin:7px 0}
blockquote{border-left:4px solid var(--green);background:rgba(0,255,157,.07);padding:12px 16px;border-radius:0 12px 12px 0;margin:15px 0;color:#fff}
/* TOC */
.toc-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:10px;margin-top:15px}
.toc-grid a{display:flex;align-items:center;gap:10px;background:#0a132e;border:1px solid var(--border);padding:11px 14px;border-radius:12px;color:var(--text);font-size:.88rem;font-weight:600;transition:.2s}
.toc-grid a:hover{border-color:var(--green);transform:translateY(-2px);text-decoration:none;background:#0e1a3a}
.toc-grid a i{color:var(--blue);width:20px;text-align:center}
/* TABLES - FULLY RESPONSIVE */
.table-wrap{overflow-x:auto;-webkit-overflow-scrolling:touch;border:1px solid var(--border);border-radius:14px;margin:15px 0;background:#080f24}
table{width:100%;border-collapse:collapse;min-width:580px;font-size:.9rem}
th{background:linear-gradient(135deg,#13234f,#0f1f45);color:var(--green);text-align:left;padding:13px 15px;white-space:nowrap;font-size:.85rem;text-transform:uppercase;letter-spacing:.5px}
td{padding:12px 15px;border-top:1px solid var(--border);color:#d0d9e8;vertical-align:top}
tr:hover td{background:rgba(0,255,157,.04)}
td code{white-space:nowrap}
/* CODE */
pre{background:#02060f!important;border:1px solid var(--border);border-radius:14px;padding:18px 16px;overflow-x:auto;font-size:.83rem;line-height:1.6;margin:14px 0;position:relative;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;color:#c9f5ff;white-space:pre}
code{font-family:ui-monospace,Menlo,Consolas,monospace;background:rgba(0,212,255,.12);color:var(--blue);padding:2px 7px;border-radius:6px;font-size:.85em;word-break:break-all}
pre code{background:none;padding:0;color:#c9f5ff;word-break:normal}
.method{background:#080f24;border:1px solid var(--border);border-radius:14px;padding:18px;margin:15px 0}
.method h4{color:#fff;margin-bottom:10px;font-size:1rem;display:flex;gap:10px;align-items:center}
.method h4 i{color:var(--yellow)}
.copy-btn{float:right;background:var(--border);border:none;color:#fff;font-size:.75rem;padding:6px 12px;border-radius:8px;cursor:pointer;margin-bottom:8px}
.copy-btn:hover{background:var(--green);color:#000}
/* GRID LISTS */
.source-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:10px;margin:12px 0}
.source-grid a{background:#0a132e;border:1px solid var(--border);padding:10px 13px;border-radius:10px;font-size:.86rem;display:flex;gap:8px;align-items:center}
.source-grid a i{color:var(--green);font-size:.8rem}
.source-grid a:hover{border-color:var(--green);text-decoration:none}
/* FAQ */
details{background:#0a132e;border:1px solid var(--border);border-radius:12px;padding:15px 18px;margin:10px 0}
summary{cursor:pointer;font-weight:700;color:#fff;list-style:none;display:flex;gap:10px;align-items:center}
summary::-webkit-details-marker{display:none}
summary i{color:var(--green)}
details p{margin-top:10px}
/* FOOTER */
footer{text-align:center;padding:30px 18px;border-top:1px solid var(--border);color:var(--muted);font-size:.9rem;background:#050b18}
footer a{font-weight:700}
#topBtn{position:fixed;bottom:20px;right:20px;width:48px;height:48px;border-radius:50%;border:none;background:linear-gradient(135deg,var(--green),var(--blue));font-size:1.2rem;cursor:pointer;display:none;z-index:999;box-shadow:0 5px 20px rgba(0,255,157,.4)}
/* RESPONSIVE BREAKPOINTS */
@media(max-width:860px){
.nav-links{position:absolute;top:100%;left:0;right:0;background:#0a132e;flex-direction:column;padding:0;max-height:0;overflow:hidden;transition:.3s;border-bottom:none}
.nav-links.active{max-height:500px;padding:18px;border-bottom:1px solid var(--border)}
.hamburger{display:block}
}
@media(max-width:600px){
.container{padding:0 12px 40px}
section.card{padding:20px 16px;border-radius:16px}
pre{font-size:.76rem;padding:14px 12px}
table{min-width:520px;font-size:.83rem}
.hero{padding:35px 15px}
.badge{font-size:.75rem}
h2.sec i.fa-solid,h2.sec i.fa-brands{width:36px;height:36px;font-size:1rem}
}
</style>
</head>
<body>

<nav>
<div class="nav-inner">
<div class="logo"><i class="fa-solid fa-shield-halved"></i> amit-dab | Ultimate Edition</div>
<button class="hamburger" onclick="document.querySelector('.nav-links').classList.toggle('active')"><i class="fa-solid fa-bars"></i></button>
<div class="nav-links">
<a href="#overview"><i class="fa-solid fa-star"></i> Overview</a>
<a href="#installation-for-termux"><i class="fa-solid fa-download"></i> Install</a>
<a href="#how-to-use"><i class="fa-solid fa-gamepad"></i> Usage</a>
<a href="#frequently-asked-questions"><i class="fa-solid fa-circle-question"></i> FAQ</a>
<a class="btn-nav" href="https://github.com/AmitMandovkar/amit-dab_1.0_all.deb" target="_blank"><i class="fa-brands fa-github"></i> GitHub</a>
</div>
</div>
</nav>

<div class="container">

<!-- HERO - SAME CONTENT -->
<div class="hero">
<div style="font-size:3rem">🛡️⚡</div>
<h1>DNS AD BLOCKER - ULTIMATE EDITION</h1>
<h3>High-Performance DNS Sinkhole & Network Accelerator Built for Termux (No Root Required)</h3>
<blockquote style="display:inline-block;margin-top:15px">Created by <b>Amit Mandovkar</b> | Open Source | MIT License | Privacy-First Architecture</blockquote>
<div class="badges">
<span class="badge"><i class="fa-solid fa-check-circle"></i> Open Source</span>
<span class="badge"><i class="fa-solid fa-file-shield"></i> MIT License</span>
<span class="badge"><i class="fa-brands fa-android"></i> Termux Ready</span>
<span class="badge"><i class="fa-solid fa-ban"></i> 500,000+ Rules</span>
<span class="badge"><i class="fa-solid fa-bolt"></i> No Root Required</span>
<span class="badge"><i class="fa-solid fa-user-secret"></i> Privacy-First</span>
</div>
<div class="hero-box">═════════════════════════════════════════════════════════<br>             🛡️ DNS AD BLOCKER - ULTIMATE EDITION ⚡<br>═════════════════════════════════════════════════════════<br>   📍 Bind Address : <span class="hl">127.0.0.1</span><br>   🔌 Service Port : <span class="hl">8053 (Configurable)</span><br>   🚫 Active Rules : <span class="hl">500,000+ Verified Unique Domains</span><br>   🗄️ Cache Size   : <span class="hl">15,000 Entries (7200s Dynamic TTL)</span><br>   🌐 Upstreams    : <span class="hl">13 Anycast DNS Proxies</span><br>   📚 Rule Sources : <span class="hl">86 Trusted Global Blocklists</span><br>═════════════════════════════════════════════════════════<br>   ⚡ Latency Reduction : Multi-Threaded Parallel Racing<br>   🗄️ In-Memory Cache   : High-Hit-Rate LRU Algorithm<br>   🔄 Fallback Routing  : Zero-Timeout Auto-Failover<br>   📦 Smart Prefetch    : Autonomous Background Resolution<br>═════════════════════════════════════════════════════════</div>
</div>

<!-- TOC -->
<section class="card" id="toc">
<h2 class="sec"><i class="fa-solid fa-list"></i> 📑 Table of Contents</h2>
<div class="toc-grid">
<a href="#overview"><i class="fa-solid fa-star"></i> Overview</a>
<a href="#trust-verification"><i class="fa-solid fa-check-shield"></i> Trust & Verification</a>
<a href="#core-architecture-speed-engine"><i class="fa-solid fa-bolt"></i> Core Architecture</a>
<a href="#comprehensive-features"><i class="fa-solid fa-wand-magic-sparkles"></i> Comprehensive Features</a>
<a href="#what-it-blocks"><i class="fa-solid fa-ban"></i> What It Blocks</a>
<a href="#installation-for-termux"><i class="fa-solid fa-box-open"></i> Installation for Termux</a>
<a href="#how-to-use"><i class="fa-solid fa-gamepad"></i> How To Use</a>
<a href="#directory-structure-configuration"><i class="fa-solid fa-folder-tree"></i> Directory Structure</a>
<a href="#privacy-policy"><i class="fa-solid fa-lock"></i> Privacy Policy</a>
<a href="#third-party-sources-attribution"><i class="fa-solid fa-heart"></i> Third-Party Sources</a>
<a href="#disclaimer"><i class="fa-solid fa-triangle-exclamation"></i> Disclaimer</a>
<a href="#license"><i class="fa-solid fa-scale-balanced"></i> License</a>
<a href="#author-contact"><i class="fa-solid fa-user"></i> Author & Contact</a>
<a href="#frequently-asked-questions"><i class="fa-solid fa-circle-question"></i> FAQ</a>
</div>
</section>

<!-- OVERVIEW -->
<section class="card" id="overview">
<h2 class="sec"><i class="fa-solid fa-star"></i> 🌟 Overview</h2>
<p><b>DNS Ad Blocker - Ultimate Edition</b> (<code>amit-dab</code>) is a lightweight, multithreaded local DNS sinkhole and proxy accelerator engineered natively for the <b>Termux</b> environment on Android.</p>
<p style="margin-top:10px">Operating locally on <code>127.0.0.1#8053</code>, it intercepts domain lookups and neutralizes advertisements, analytics telemetry, spyware, phishing domains, and crypto-miners before outbound requests leave your device. With an integrated Least-Recently-Used (LRU) cache engine and multi-upstream parallel query routing, it actively reduces network latency and speeds up everyday web browsing.</p>
</section>

<!-- TRUST -->
<section class="card" id="trust-verification">
<h2 class="sec"><i class="fa-solid fa-shield-halved"></i> ✅ Trust & Verification</h2>
<p>Security, transparency, and user safety are fundamental to this project:</p>
<ul>
<li><b>100% Open Source:</b> Both the Bash launcher (<code>/data/data/com.termux/files/usr/bin/amit-dab</code>) and the core Python daemon (<code>server.py</code>) are unminified, plain-text scripts.</li>
<li><b>Strict Localhost Binding:</b> The service binds exclusively to loopback address <code>127.0.0.1</code>. It is physically unreachable from external networks, cellular gateways, or local Wi-Fi peers.</li>
<li><b>Zero Telemetry:</b> No user traffic, domain queries, device specs, or telemetry records are collected, stored, or transmitted to any remote server.</li>
<li><b>Independent Package Audit:</b> You can inspect the complete contents of the package directly in Termux before installing:</li>
</ul>
<pre><code>dpkg-deb -c amit-dab_1.0_all.deb
dpkg-deb -R amit-dab_1.0_all.deb ./extracted_pkg/</code></pre>
</section>

<!-- ARCHITECTURE -->
<section class="card" id="core-architecture-speed-engine">
<h2 class="sec"><i class="fa-solid fa-bolt"></i> ⚡ Core Architecture & Speed Engine</h2>
<p>Standard single-threaded DNS lookups introduce latency. <code>amit-dab</code> accelerates lookups through four primary mechanisms:</p>
<ol>
<li><b>In-Memory LRU Cache Engine:</b> Repeated queries for cached records resolve locally in approximately <b>1ms to 2ms</b>, completely bypassing cellular and Wi-Fi latency.</li>
<li><b>Parallel Upstream Racing:</b> Uncached queries are dispatched simultaneously to three randomized high-speed Anycast upstream DNS servers. The fastest response is accepted immediately, discarding slower redundant replies.</li>
<li><b>Autonomous Domain Prefetching:</b> High-frequency endpoints (search engines, major CDNs, operating system services) are proactively refreshed upon daemon startup to ensure instant cache hits.</li>
<li><b>Multi-Threaded Concurrency:</b> Powered by Python's <code>concurrent.futures.ThreadPoolExecutor</code> with up to 50 concurrent worker threads, preventing connection bottlenecks during heavy multi-tab browsing.</li>
</ol>
</section>

<!-- FEATURES -->
<section class="card" id="comprehensive-features">
<h2 class="sec"><i class="fa-solid fa-wand-magic-sparkles"></i> ✨ Comprehensive Features</h2>
<h3><i class="fa-solid fa-shield-halved"></i> 🛡️ 1. Filtering & Threat Protection</h3>
<div class="table-wrap"><table>
<tr><th>Feature</th><th>Technical Specification</th></tr>
<tr><td><b>Active Ruleset</b></td><td>500,000+ deduplicated, normalized hostnames</td></tr>
<tr><td><b>Upstream Curators</b></td><td>86 verified public domain lists aggregated on-demand</td></tr>
<tr><td><b>Commercial Ads</b></td><td>Blocks display networks, popups, video ads, and banner delivery servers</td></tr>
<tr><td><b>Telemetry Protection</b></td><td>Neutralizes tracking endpoints on Android, Windows, Samsung, Xiaomi, and Smart TVs</td></tr>
<tr><td><b>Threat Defense</b></td><td>Restricts command-and-control (C2) servers, botnets, malware, and phishing portals</td></tr>
<tr><td><b>Crypto-Mining Shield</b></td><td>Blocks in-browser JavaScript miners and unauthorized WebSockets</td></tr>
<tr><td><b>Custom Rules</b></td><td>User-managed /whitelist.txt and /blocklist.txt with instantaneous reload</td></tr>
</table></div>
<h3><i class="fa-solid fa-gauge-high"></i> ⚡ 2. Network Performance Specs</h3>
<div class="table-wrap"><table>
<tr><th>Component</th><th>Metric</th></tr>
<tr><td><b>Local Cache</b></td><td>15,000 entries managed with Least-Recently-Used (LRU) eviction</td></tr>
<tr><td><b>Cache TTL</b></td><td>7,200 seconds dynamic default (customizable via configuration)</td></tr>
<tr><td><b>Upstream Proxies</b></td><td>13 Anycast endpoints (Cloudflare, Google, Quad9, AdGuard, OpenDNS, CleanBrowsing, Verisign)</td></tr>
<tr><td><b>Thread Capacity</b></td><td>50 persistent parallel workers</td></tr>
<tr><td><b>Port Allocation</b></td><td>Unprivileged port 8053 default (no root privileges needed)</td></tr>
</table></div>
<h3><i class="fa-solid fa-terminal"></i> 🔧 3. Terminal Control Interface</h3>
<div class="table-wrap"><table>
<tr><th>Command Option</th><th>Functionality</th></tr>
<tr><td><b>[1] / [2]</b></td><td>Start / Stop background daemon with PID state management</td></tr>
<tr><td><b>[3]</b></td><td>Check operational status, memory consumption, port status, and active uptime</td></tr>
<tr><td><b>[4]</b></td><td>Perform full live update and normalization from all 86 list sources</td></tr>
<tr><td><b>[5] / [6]</b></td><td>Whitelist or block custom hostnames instantly</td></tr>
<tr><td><b>[8]</b></td><td>Execute automated resolution diagnostics (verifies block response and cache speed)</td></tr>
<tr><td><b>[9]</b></td><td>Live multi-server latency benchmark to discover the fastest DNS for your ISP</td></tr>
<tr><td><b>[10]</b></td><td>Real-time ANSI colored query monitor (BLOCK / ALLOW / CACHE)</td></tr>
</table></div>
</section>

<!-- WHAT IT BLOCKS -->
<section class="card" id="what-it-blocks">
<h2 class="sec"><i class="fa-solid fa-ban"></i> 🛡️ What It Blocks</h2>
<div class="table-wrap"><table>
<tr><th>Category</th><th>Typical Blocked Targets</th></tr>
<tr><td>Advertising</td><td>Banner networks, programmatic ad brokers, tracking scripts, ad-delivery APIs</td></tr>
<tr><td>Behavioral Trackers</td><td>Analytics beacons, tracking pixels, user session loggers</td></tr>
<tr><td>Malicious Endpoints</td><td>Ransomware distributors, credential harvesting portals, scam sites</td></tr>
<tr><td>OS Telemetry</td><td>Diagnostic tracking from Android, Windows, iOS, and OEM skins</td></tr>
<tr><td>IoT & Smart TV Trackers</td><td>Background metrics on Samsung, Roku, LG, Sony, and Xiaomi Smart TVs</td></tr>
<tr><td>Cryptojacking</td><td>Unauthorized browser-based mining scripts and WebSockets</td></tr>
</table></div>
</section>

<!-- INSTALLATION -->
<section class="card" id="installation-for-termux">
<h2 class="sec"><i class="fa-solid fa-box-open"></i> 📦 Installation for Termux</h2>
<p>Choose any of the verified methods below. Every method uses the native Debian package manager (<code>dpkg -i</code>), preventing Termux repository errors.</p>

<div class="method">
<h4><i class="fa-solid fa-star"></i> Method 1: One-Line Git Installation (Recommended ⭐)</h4>
<p>This command installs core prerequisites, clones the verified repository, installs the `.deb` package via `dpkg`, and launches the program:</p>
<pre><code>pkg update -y && pkg install git python curl dnsutils -y && rm -rf amit-dab && git clone https://github.com/AmitMandovkar/amit-dab_1.0_all.deb.git amit-dab && cd amit-dab && dpkg -i ./amit-dab_1.0_all.deb && amit-dab</code></pre>
</div>

<div class="method">
<h4><i class="fa-solid fa-download"></i> Method 2: Direct Binary Download (No Git Required)</h4>
<p>This method fetches the binary package with verified HTTP status checks (`-f` flag) across branch names and installs it cleanly:</p>
<pre><code>pkg update -y && pkg install curl python dnsutils -y && (curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/main/amit-dab_1.0_all.deb" -o amit-dab.deb || curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-dab_1.0_all.deb/master/amit-dab_1.0_all.deb" -o amit-dab.deb) && dpkg -i ./amit-dab.deb && rm -f ./amit-dab.deb && amit-dab</code></pre>
</div>

<div class="method">
<h4><i class="fa-brands fa-github"></i> Method 3: GitHub Releases Direct Download</h4>
<p>If you prefer installing from a specific GitHub Release tag:</p>
<pre><code>pkg update -y && pkg install curl python dnsutils -y && curl -f -sL "https://github.com/AmitMandovkar/amit-dab_1.0_all.deb/releases/latest/download/amit-dab_1.0_all.deb" -o amit-dab.deb && dpkg -i ./amit-dab.deb && rm -f ./amit-dab.deb && amit-dab</code></pre>
</div>

<div class="method">
<h4><i class="fa-solid fa-list-check"></i> Method 4: Step-by-Step Manual Setup</h4>
<pre><code># 1. Update Termux package repositories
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
amit-dab</code></pre>
</div>
</section>

<!-- HOW TO USE -->
<section class="card" id="how-to-use">
<h2 class="sec"><i class="fa-solid fa-gamepad"></i> 🎮 How To Use</h2>
<p>Launch the interactive control terminal at any time by running:</p>
<pre><code>amit-dab</code></pre>
<h3><i class="fa-solid fa-compass"></i> Quick Navigation</h3>
<ol>
<li>Press <b>`1`</b> to start the local DNS daemon on <code>127.0.0.1#8053</code>.</li>
<li>Press <b>`4`</b> to download and aggregate the latest rules from all 86 global blocklists.</li>
<li>Press <b>`8`</b> to run a local loopback diagnostic to verify that advertisement domains resolve to <code>0.0.0.0</code>.</li>
<li>Press <b>`9`</b> to benchmark upstream latency across all 13 integrated Anycast providers.</li>
</ol>
<h3><i class="fa-brands fa-android"></i> System-Wide Android Integration</h3>
<p>Because Android enforces process-level security boundaries, background applications in non-root Termux cannot rebind standard port 53 globally without a local VPN loop or root access.</p>
<p style="margin-top:8px">For full-device protection across all installed Android applications:</p>
<pre><code>Android Settings > Network & Internet > Private DNS > Select 'Private DNS provider hostname':
dns.adguard.com  (or  family.cloudflare-dns.com)</code></pre>
<p><i>Comprehensive configuration guides for various Android skins are documented in menu option <b>[13]</b>.</i></p>
</section>

<!-- DIRECTORY -->
<section class="card" id="directory-structure-configuration">
<h2 class="sec"><i class="fa-solid fa-folder-tree"></i> ⚙️ Directory Structure & Configuration</h2>
<p>The package manages configuration, rulesets, and log outputs inside <code>~/dns-adblocker/</code>:</p>
<pre><code>$HOME/dns-adblocker/
├── blocklist.txt      # Normalized master list of 500,000+ filtered domains
├── whitelist.txt      # User-defined allowlist (overrides sinkhole rules)
├── dns.log            # Operational event and query audit log
├── server.py          # Multithreaded Python DNS engine
├── config.txt         # Runtime engine parameters
└── server.pid         # Active daemon process ID</code></pre>
<h3><i class="fa-solid fa-gear"></i> Default Parameters (`config.txt`)</h3>
<pre><code>CACHE_ENABLED=true
CACHE_TTL=7200
CACHE_MAX_ENTRIES=15000
PARALLEL_QUERIES=true
PARALLEL_SERVER_COUNT=3
SPEED_BOOST=true
PREFETCH=true
MAX_WORKERS=50
DNS_BIND_PORT=8053</code></pre>
</section>

<!-- PRIVACY -->
<section class="card" id="privacy-policy">
<h2 class="sec"><i class="fa-solid fa-lock"></i> 🔒 Privacy Policy</h2>
<ul>
<li><b>Local Processing:</b> All domain resolution and filtering occurs strictly on your device inside Termux at <code>127.0.0.1</code>.</li>
<li><b>Zero Data Collection:</b> No query records, IP addresses, or hardware signatures are collected, stored, or phoned home.</li>
<li><b>Direct Upstream Queries:</b> Uncached queries are forwarded directly to standard recursive DNS providers (Google, Cloudflare, Quad9, OpenDNS) with no third-party proxy intercepting traffic.</li>
</ul>
</section>

<!-- ATTRIBUTION -->
<section class="card" id="third-party-sources-attribution">
<h2 class="sec"><i class="fa-solid fa-heart"></i> 🙏 Third-Party Sources & Attribution</h2>
<p>`amit-dab` is an independent aggregation and performance utility. It does not claim ownership of any third-party blocklist or upstream infrastructure. All domain lists and DNS services remain the intellectual property of their respective maintainers.</p>

<h3>Core Unified Rulesets (5 Sources)</h3>
<div class="source-grid">
<a href="https://github.com/StevenBlack/hosts" target="_blank"><i class="fa-solid fa-link"></i> StevenBlack Unified Hosts</a>
<a href="https://adaway.org" target="_blank"><i class="fa-solid fa-link"></i> AdAway Official Hosts</a>
<a href="https://pgl.yoyo.org/adservers/" target="_blank"><i class="fa-solid fa-link"></i> Peter Lowe's Adservers (Yoyo.org)</a>
<a href="https://winhelp2002.mvps.org/hosts.htm" target="_blank"><i class="fa-solid fa-link"></i> MVPS Hosts</a>
<a href="https://someonewhocares.org/hosts/" target="_blank"><i class="fa-solid fa-link"></i> Someonewhocares Hosts</a>
</div>

<h3>Advertisements & Popups (16 Sources)</h3>
<div class="source-grid">
<a href="https://github.com/jerryn70/GoodbyeAds" target="_blank"><i class="fa-solid fa-link"></i> GoodbyeAds by jerryn70</a>
<a href="https://github.com/mitchellkrogza/Badd-Boyz-Hosts" target="_blank"><i class="fa-solid fa-link"></i> Badd-Boyz-Hosts</a>
<a href="https://github.com/jdlingyu/ad-wars" target="_blank"><i class="fa-solid fa-link"></i> Ad-wars by jdlingyu</a>
<a href="https://github.com/PolishFiltersTeam/KADhosts" target="_blank"><i class="fa-solid fa-link"></i> KADhosts</a>
<a href="https://github.com/bigdargon/hostsVN" target="_blank"><i class="fa-solid fa-link"></i> hosts-VN by bigdargon</a>
<a href="https://github.com/anudeepND/blacklist" target="_blank"><i class="fa-solid fa-link"></i> Adservers List by anudeepND</a>
<a href="https://github.com/RooneyMcNibNug/pihole-stuff" target="_blank"><i class="fa-solid fa-link"></i> SNAFU List</a>
<a href="https://github.com/ookangzheng/dbl-oisd-nl" target="_blank"><i class="fa-solid fa-link"></i> dbl-oisd-nl</a>
<a href="https://github.com/VeleSila/yhosts" target="_blank"><i class="fa-solid fa-link"></i> yhosts by VeleSila</a>
<a href="https://github.com/vokins/yhosts" target="_blank"><i class="fa-solid fa-link"></i> yhosts by vokins</a>
<a href="https://github.com/tiuxo/hosts" target="_blank"><i class="fa-solid fa-link"></i> Tiuxo Host List</a>
<a href="https://github.com/neodevpro/neodevhost" target="_blank"><i class="fa-solid fa-link"></i> NeoDevHost</a>
<a href="https://github.com/AssoEchworpsOfPurpose/AdAwayList" target="_blank"><i class="fa-solid fa-link"></i> AdAwayList</a>
<a href="https://github.com/xlimit91/xlimit91-block-list" target="_blank"><i class="fa-solid fa-link"></i> xlimit91 Block List</a>
<a href="https://github.com/Sekhan/TheGreatWall" target="_blank"><i class="fa-solid fa-link"></i> TheGreatWall by Sekhan</a>
<a href="https://github.com/Kees1958/W3C_annual_most_used_survey_blocklist" target="_blank"><i class="fa-solid fa-link"></i> W3C Survey Blocklist</a>
</div>

<h3>Tracking & Privacy (18 Sources)</h3>
<div class="source-grid">
<a href="https://github.com/badmojr/1Hosts" target="_blank"><i class="fa-solid fa-link"></i> 1Hosts Lite by badmojr</a>
<a href="https://github.com/FadeMind/hosts.extras" target="_blank"><i class="fa-solid fa-link"></i> hosts.extras Tracking</a>
<a href="https://github.com/FadeMind/hosts.extras" target="_blank"><i class="fa-solid fa-link"></i> UncheckyAds</a>
<a href="https://github.com/FadeMind/hosts.extras" target="_blank"><i class="fa-solid fa-link"></i> add.Risk</a>
<a href="https://github.com/FadeMind/hosts.extras" target="_blank"><i class="fa-solid fa-link"></i> add.Spam</a>
<a href="https://github.com/bongochong/CombinedPrivacyBlockLists" target="_blank"><i class="fa-solid fa-link"></i> CombinedPrivacyBlockLists</a>
<a href="https://github.com/lightswitch05/hosts" target="_blank"><i class="fa-solid fa-link"></i> Lightswitch05 Ads & Tracking</a>
<a href="https://github.com/lightswitch05/hosts" target="_blank"><i class="fa-solid fa-link"></i> Tracking Aggressive</a>
<a href="https://gitlab.com/quidsup/notrack-blocklists" target="_blank"><i class="fa-solid fa-link"></i> NoTrack Blocklist</a>
<a href="https://gitlab.com/quidsup/notrack-blocklists" target="_blank"><i class="fa-solid fa-link"></i> NoTrack Malware</a>
<a href="https://github.com/notracking/hosts-blocklists" target="_blank"><i class="fa-solid fa-link"></i> NoTracking Blocklists</a>
<a href="https://hostfiles.frogeye.fr" target="_blank"><i class="fa-solid fa-link"></i> Frogeye First-Party</a>
<a href="https://hostfiles.frogeye.fr" target="_blank"><i class="fa-solid fa-link"></i> Frogeye Multi-Party</a>
<a href="https://disconnect.me" target="_blank"><i class="fa-solid fa-link"></i> Disconnect.me Tracking</a>
<a href="https://disconnect.me" target="_blank"><i class="fa-solid fa-link"></i> Disconnect.me Ads</a>
<a href="https://disconnect.me" target="_blank"><i class="fa-solid fa-link"></i> Disconnect.me Malvertising</a>
<a href="https://github.com/angelics/pfblockerng-feeds" target="_blank"><i class="fa-solid fa-link"></i> pfBlockerNG Feeds</a>
<a href="https://github.com/migueldemoura/ublock-umatrix-rulesets" target="_blank"><i class="fa-solid fa-link"></i> uBlock-uMatrix Rulesets</a>
</div>

<h3>Malware, Phishing & Fraud (10 Sources)</h3>
<div class="source-grid">
<a href="https://github.com/hagezi/dns-blocklists" target="_blank"><i class="fa-solid fa-link"></i> HaGeZi Multi PRO</a>
<a href="https://urlhaus.abuse.ch" target="_blank"><i class="fa-solid fa-link"></i> abuse.ch URLhaus</a>
<a href="https://github.com/DandelionSprout/adfilt" target="_blank"><i class="fa-solid fa-link"></i> DandelionSprout Anti-Malware</a>
<a href="https://github.com/durablenapkin/scamblocklist" target="_blank"><i class="fa-solid fa-link"></i> Scam Blocklist</a>
<a href="https://github.com/Spam404/lists" target="_blank"><i class="fa-solid fa-link"></i> Spam404 Database</a>
<a href="https://github.com/Ultimate-Hosts-Blacklist/Ultimate.Hosts.Blacklist" target="_blank"><i class="fa-solid fa-link"></i> Ultimate Hosts Blacklist</a>
<a href="https://osint.digitalside.it" target="_blank"><i class="fa-solid fa-link"></i> OSINT DigitalSide</a>
<a href="https://phishing.army" target="_blank"><i class="fa-solid fa-link"></i> Phishing Army Feed</a>
<a href="https://github.com/HorusTeknique/EnergizedBlu" target="_blank"><i class="fa-solid fa-link"></i> Energized Blu List</a>
<a href="https://github.com/hoshsadiq/adblock-nocoin-list" target="_blank"><i class="fa-solid fa-link"></i> NoCoin Miner Blocklist</a>
</div>

<h3>Telemetry, Smart TVs & Mobile Spyware (16 Sources)</h3>
<div class="source-grid">
<a href="https://github.com/Perflyst/PiHoleBlocklist" target="_blank"><i class="fa-solid fa-link"></i> Perflyst SmartTV</a>
<a href="https://github.com/Perflyst/PiHoleBlocklist" target="_blank"><i class="fa-solid fa-link"></i> Perflyst Android</a>
<a href="https://github.com/Perflyst/PiHoleBlocklist" target="_blank"><i class="fa-solid fa-link"></i> Perflyst FireTV</a>
<a href="https://github.com/r-a-y/mobile-hosts" target="_blank"><i class="fa-solid fa-link"></i> AdguardMobileSpyware</a>
<a href="https://github.com/r-a-y/mobile-hosts" target="_blank"><i class="fa-solid fa-link"></i> AdguardMobileAds</a>
<a href="https://github.com/crazy-max/WindowsSpyBlocker" target="_blank"><i class="fa-solid fa-link"></i> WindowsSpyBlocker</a>
<a href="https://github.com/nextdns/metadata" target="_blank"><i class="fa-solid fa-link"></i> NextDNS Metadata Rulesets</a>
<a href="https://github.com/chadmayfield/my-pihole-blocklists" target="_blank"><i class="fa-solid fa-link"></i> ChadMayfield Blocklists</a>
<a href="https://github.com/oneoffdallas/dohservers" target="_blank"><i class="fa-solid fa-link"></i> DoH Servers Blocklist</a>
</div>

<h3>The Firebog Collection (10 Sources)</h3>
<p><a href="https://firebog.net" target="_blank"><i class="fa-solid fa-fire"></i> The Firebog Lists</a>: AdguardDNS, Admiral, Easylist, Easyprivacy, Prigent-Ads, Prigent-Crypto, Prigent-Malware, RPiList-Malware, RPiList-Phishing, w3kbl.</p>

<h3>The Block List Project (11 Categories)</h3>
<p><a href="https://github.com/blocklistproject/Lists" target="_blank"><i class="fa-solid fa-list"></i> The Block List Project</a>: Ads, Tracking, Malware, Phishing, Scam, Ransomware, Fraud, Abuse, Crypto, Drugs, Gambling.</p>

<h3><i class="fa-solid fa-server"></i> Upstream DNS Resolvers (13 Anycast Proxies)</h3>
<div class="table-wrap"><table>
<tr><th>Provider</th><th>Primary IP</th><th>Secondary IP</th></tr>
<tr><td><b>Google Public DNS</b></td><td><code>8.8.8.8</code></td><td><code>8.8.4.4</code></td></tr>
<tr><td><b>Cloudflare DNS</b></td><td><code>1.1.1.1</code></td><td><code>1.0.0.1</code></td></tr>
<tr><td><b>Quad9 Threat-Blocking DNS</b></td><td><code>9.9.9.9</code></td><td><code>149.112.112.112</code></td></tr>
<tr><td><b>Cisco OpenDNS</b></td><td><code>208.67.222.222</code></td><td><code>208.67.220.220</code></td></tr>
<tr><td><b>AdGuard Default DNS</b></td><td><code>94.140.14.14</code></td><td><code>94.140.15.15</code></td></tr>
<tr><td><b>CleanBrowsing Security</b></td><td><code>185.228.168.9</code></td><td>—</td></tr>
<tr><td><b>Alternate DNS</b></td><td><code>76.76.19.19</code></td><td>—</td></tr>
<tr><td><b>Verisign Public DNS</b></td><td><code>64.6.64.6</code></td><td>—</td></tr>
</table></div>
</section>

<!-- DISCLAIMER -->
<section class="card" id="disclaimer">
<h2 class="sec"><i class="fa-solid fa-triangle-exclamation"></i> ⚠️ Disclaimer</h2>
<ol>
<li><b>Educational & Defensive Purpose:</b> This utility is designed strictly for privacy auditing, latency enhancement, and defensive domain filtering.</li>
<li><b>First-Party Ads:</b> DNS sinkholes cannot inspect encrypted HTTPS payload data. Advertisements served directly from the same domain as primary media (such as YouTube in-stream video advertisements) cannot be blocked via DNS without breaking playback functionality.</li>
<li><b>Application Compatibility:</b> Certain modern applications may fail to initialize if telemetry endpoints are unreachable. Users should utilize the built-in Whitelist management tool (`amit-dab` -> Option `[5]`) to unblock necessary service domains.</li>
<li><b>Warranty Notice:</b> This software is provided <b>"AS IS"</b>, without warranty of any kind, express or implied. The author assumes no responsibility for network misconfiguration or operational interruptions.</li>
</ol>
</section>

<!-- LICENSE -->
<section class="card" id="license">
<h2 class="sec"><i class="fa-solid fa-scale-balanced"></i> 📄 License</h2>
<pre><code>MIT License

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
SOFTWARE.</code></pre>
</section>

<!-- AUTHOR -->
<section class="card" id="author-contact">
<h2 class="sec"><i class="fa-solid fa-user"></i> 👨‍💻 Author & Contact</h2>
<ul>
<li><b>Lead Developer:</b> Amit Mandovkar</li>
<li><b>Origin:</b> Maharashtra, India 🇮🇳</li>
<li><b>GitHub Profile:</b> <a href="https://github.com/AmitMandovkar">https://github.com/AmitMandovkar</a></li>
<li><b>Project Repository:</b> <a href="https://github.com/AmitMandovkar/amit-dab_1.0_all.deb">https://github.com/AmitMandovkar/amit-dab_1.0_all.deb</a></li>
</ul>
</section>

<!-- FAQ -->
<section class="card" id="frequently-asked-questions">
<h2 class="sec"><i class="fa-solid fa-circle-question"></i> ❓ Frequently Asked Questions</h2>

<details open>
<summary><i class="fa-solid fa-circle-chevron-right"></i> Q: Does `amit-dab` require root access on Android?</summary>
<p>A: No. It operates on an unprivileged high port (`8053`) entirely within user space in Termux.</p>
</details>

<details>
<summary><i class="fa-solid fa-circle-chevron-right"></i> Q: Does running this tool drain phone battery?</summary>
<p>A: No. Unlike local VPN-based blocking applications which constantly process all device IP traffic through a virtual network interface, `amit-dab` is an event-driven Python daemon that remains idle between DNS queries.</p>
</details>

<details>
<summary><i class="fa-solid fa-circle-chevron-right"></i> Q: How do I verify that the service is actively intercepting?</summary>
<p>A: Run `amit-dab`, press `[8]` for automated diagnostics, or execute this command in a separate Termux session:</p>
<pre><code>dig @127.0.0.1 -p 8053 doubleclick.net</code></pre>
<p>If the output answers with `0.0.0.0`, the sinkhole is working as intended.</p>
</details>

<details>
<summary><i class="fa-solid fa-circle-chevron-right"></i> Q: How can I update the local blocklist?</summary>
<p>A: Open `amit-dab` and press `[4]`. The script will download, deduplicate, and reload rules from all 86 upstream sources automatically.</p>
</details>

</section>

</div>

<footer>
<b>Copyright © 2026 Amit Mandovkar | Released under the MIT License</b><br>
Made with <i class="fa-solid fa-heart" style="color:var(--red)"></i> in Maharashtra, India 🇮🇳 | 100% Open Source & Privacy-First
</footer>

<button id="topBtn" onclick="window.scrollTo({top:0,behavior:'smooth'})"><i class="fa-solid fa-arrow-up"></i></button>
<script>
window.onscroll=function(){document.getElementById('topBtn').style.display=(document.body.scrollTop>400||document.documentElement.scrollTop>400)?'block':'none'};
</script>
</body>
</html>
