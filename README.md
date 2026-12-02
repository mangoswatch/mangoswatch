<div align="center">
  <img src="app/src/main/ic_launcher-playstore.png" width="128" alt="Mangos Watch Icon">
  <h1>Mangos Watch</h1>

  <p>
    <img src="https://img.shields.io/github/v/release/mangoswatch/mangoswatch" alt="Latest Release">
    <img src="https://img.shields.io/badge/Platform-Android-green" alt="Platform Android">
    <img src="https://img.shields.io/badge/UI-Jetpack_Compose-blueviolet" alt="Jetpack Compose">
    <img src="https://img.shields.io/badge/Kotlin-2.x-purple" alt="Kotlin">
    <img src="https://img.shields.io/badge/License-GPLv3-blue" alt="License GPLv3">
  </p>

  <p>
    🌐 <strong>Website:</strong> <a href="https://mangoswatch.github.io/mangoswatch/">https://mangoswatch.github.io/mangoswatch/</a>
  </p>
</div>

**Mangos Watch** is a **FLOSS tool for Android** aimed at raising awareness about **privacy and data sharing** on Android phones.
It monitors the device's network traffic and reveals which endpoints owned by Big Tech are contacted by installed apps and system services, **whether those connections are legitimate and acknowledged or not**.
In addition, it classifies these "calls home" against a curated taxonomy, providing **actionable privacy insights** about each host reached.



## Disclaimer

> [!IMPORTANT]
> **PLEASE READ CAREFULLY BEFORE USING THIS APPLICATION:**

### 1. No Liability & Informational Purpose ("Use at Your Own Risk")
Mangos Watch is provided as an open-source, educational, and informational tool designed to raise awareness about network activity and privacy on Android devices. 
- **No Guarantees**: The endpoint classifications, taxonomy matching, and traffic insights provided by the app are based on heuristics, public knowledge bases, and best-effort analysis. They may contain inaccuracies, false positives, or incomplete data.
- **Sole User Responsibility**: The authors, maintainers, and contributors of Mangos Watch accept **zero liability** for any decisions, actions, financial losses, operational disruptions, or consequences resulting from the use of this app or reliance on its data. If you make personal, technical, or legal choices based on insights shown by Mangos Watch, **that is entirely your own responsibility**. Always verify network behavior independently.

### 2. Trademarks, Big Tech & Fair Use
- **Nominative Fair Use**: All corporate names, brands, trademarks, and logos referenced within Mangos Watch (including Meta, Google, Apple, Microsoft, Amazon, etc.) belong exclusively to their respective owners. Their mention is strictly for identification, research, transparency, and educational purposes under nominative fair use.
- **No Affiliation**: This project is an independent, community-driven FOSS initiative. It is **not affiliated with, endorsed by, sponsored by, or officially connected to** any of the Big Tech companies or entities monitored or referenced by the app.
- **Non-Disparagement & Freedom of Expression**: The app merely observes and classifies local network connections and publicly documented endpoints. Nothing in this software or repository constitutes commercial disparagement, defamation, or official legal/technical certification of corporate practices.



## Why the Mango?

The **MANGOS** acronym (**M**eta, **A**nthropic, **N**vidia, **G**oogle, **O**penAI, **S**paceX) worked well when choosing a name (and inspired the cute puppet used as the app icon).
That said, the app classifies endpoints owned by several other Big Tech companies, such as FAANG members, smartphone manufacturers, data brokers, and telemetry services.

Here's the up-to-date list of the big boys we watch at the moment:

- **AMAZON**
- **ANTHROPIC**
- **APPLE**
- **APPSFLYER**
- **BYTEDANCE**
- **GOOGLE**
- **META**
- **MICROSOFT**
- **NETFLIX**
- **NVIDIA**
- **OPENAI**
- **XIAOMI**
- **X_TWITTER**



## A Word on the Data Monitored

By no means is this app promoting a witch hunt against Big Tech.<br>Well... let's say not entirely.<br>Although some (most?) of their business tactics fall under the definition of monopoly and/or oligarchy, it's important to note that **some of the classified streams may very well be legitimate**, and the related data sharing fully acknowledged by the user.

That is the case for proprietary services that, by nature, rely on sharing such data: for example, a Gmail account connecting to a Google-owned server, or a GPS position sent for the normal operation of a mapping service.
Once users are aware that they're giving away some of their info in exchange for a service, that is completely fine (kinda).

**The goal of this application is to show the massive impact Big Tech has on everyday Android use**, especially on branded phones, and to point out the constant data collection these companies carry out relentlessly.
The problem arises when data collection relies on fine-print ToS that users merely "accept", or when apps give away part of the sovereignty of the data they collect by relying on bigger infrastructures for their operation.

> [!NOTE]
> **Privacy Guarantee**: Mangos Watch **does NOT inspect, read, or decrypt payload content** sent or received over the network. Endpoint classification is based exclusively on domain names, TLS/QUIC handshakes, DNS queries, and publicly documented corporate IP ranges.

### All-Traffic Inspection & UNCLASSIFIED
Mangos Watch inspects and lists **all** network traffic generated by applications on the device, not exclusively Big Tech endpoints. When a destination IP or domain does not match any known taxonomy provider in the curated asset lists, it is labeled as **UNCLASSIFIED**, allowing users to inspect every connection leaving their device.



## How It Works & Architecture

Mangos Watch implements a local VPN service (`VpnTrafficManager`) on the phone that hijacks all network traffic and routes it through a structured pipeline:

1. **VPN Capture**: Intercepts packets at the network layer (`VpnService`).
2. **Proxy & Tunnel**: Forwards traffic via the native `hev-socks5-tunnel` library (`SocksProxyRelay`) ensuring proper routing to the internet.
3. **Traffic Analysis**: Positioned between the VPN and proxy, the `TrafficAnalyzer` and `StreamTrafficProcessor` parse incoming and outgoing packets.
4. **Handshake & Protocol Parsing**: Inspects TLS (`TlsParser`) and QUIC (`QuicParser`) handshakes along with DNS queries.
5. **Taxonomy & IP Resolution**: Matches destination IPs and endpoints against curated asset lists (`IpRanges`, taxonomy repositories) to identify the owner and purpose.



## Tech Stack

- **Language**: Kotlin
- **UI**: Jetpack Compose & Material 3
- **Dependency Injection**: Koin (`io.insert-koin`)
- **Native Tunnel**: `hev-socks5-tunnel` AAR library
- **Platform**: Android (Min SDK 29, Target SDK 37)



## Getting Started & Building from Source

To build and run Mangos Watch from source:

1. Clone the repository:
   ```bash
   git clone https://github.com/mangoswatch/mangoswatch.git
   ```
2. Open the project in Android Studio.
3. Ensure you have **JDK 17+** configured (Gradle daemon JVM requires toolchain 25 via Foojay plugin).
4. Build and run the `:app` module on a physical device or emulator (**API 29+**).



## A Word on AI Usage

The development of this app relied to some extent on LLMs, especially for editing the asset files (compiling such an extensive list of endpoints would have taken me MONTHS, not to mention classifying them).

While it may seem counterintuitive, the stance of the project on the current split between antis and pros sits kinda in the middle: the technology is here and it most likely won't disappear. And it's useful, sometimes.

I nonetheless feel that its concentration in the hands of a few players is a perfect example of the crooked state of late-stage capitalism that technology embodies nowadays. This last assertion should be the center of the discussion.



## Technical Transparency & Known Limitations

To ensure full transparency regarding security, privacy, and architecture, the following design decisions and limitations should be noted:

### 1. Native Tunnel Library (`hev-socks5-tunnel.aar`)
- **Source**: [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel)
- **Binary Provenance & SHA256**:
   - File: `app/libs/hev-socks5-tunnel.aar`
   - SHA256: `ab6c581e6157680cfe5687ee7bbdcf95405c006c2db3701879ec44b9e5f83836`

### 2. Default DNS & Routing
- The local VPN service uses System / Private DNS by default (or custom DNS servers if configured) to resolve DNS requests while monitoring traffic.

### 3. Remote Asset Synchronization & Network Usage
- Mangos Watch periodically fetches classification assets and IP ranges from GitHub Pages (`https://mangoswatch.github.io/mangoswatch/data/index.json`). An active internet connection is required upon first launch to download these taxonomy files and IP datasets.
- **Security Note**: These files contain JSON taxonomy definitions and plain-text IP ranges used solely for offline classification.

### 4. Required Permissions
- `QUERY_ALL_PACKAGES`: Required to query installed application packages on the device, enabling attribution of network connections and streams to specific apps.
- `FOREGROUND_SERVICE`: Required to maintain the local VPN interception service persistently while monitoring traffic.

### 5. IP Range Methodology
- Big Tech IP ranges are aggregated via automated scripts (`scripts/bigtech_ranges.py`) combining ASN announcements and dynamic service endpoint lists, incorporating per-organization failure isolation and a **30% drop threshold safety check** to prevent incomplete data deployment.

### 6. In-Memory Stream Eviction & Memory Management
- **Eviction Strategy**: To prevent active stream tracking (`_streams`) from growing unboundedly during long VPN inspection sessions, Mangos Watch implements a capacity-triggered memory eviction mechanism. When active streams reach the maximum capacity limit (2000 streams), inactive streams older than the inactivity timeout (5 minutes) are purged. If capacity remains exceeded, the oldest streams by last-seen timestamp are trimmed down to 90% capacity.
- **Privacy & Memory Guarantee**: Stream data is **kept in memory only and is discarded when the VPN stops**; persistence of historical sessions is not implemented.

### 7. Known Technical Limitations
- **Encrypted Client Hello (ECH)**: ECH / ESNI can encrypt the SNI field in TLS handshakes, rendering domain name inspection opaque for protected connections.
- **QUIC Version 2**: QUIC v2 protocol framing is not currently parsed by the heuristic analyzer.
- **IPv6 Extension Headers**: Complex IPv6 extension headers may bypass deep packet inspection.
- **Single Active VPN Constraint**: Android OS permits only one active `VpnService` at a time.



## Screenshots

<div align="center">
  <img src="docs/Screenshot_1.png" width="350" alt="Mangos Watch Main Screen">
  <img src="docs/Screenshot_2.png" width="350" alt="Mangos Watch Detail Screen">
</div>



## Contributing

All contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for reference.

While we encourage the old way of writing your fucking code by hand, we understand that a certain level of assistance is tolerable.
Please keep your PR small and specific: a flood of AI slop that changes 3/4 of the app won't even be considered.

> [!TIP]
> **Note on Assets**: If you notice any inaccuracies, missing endpoints, or misclassifications, corrections and pull requests are warmly welcomed!



## Acknowledgements & Third-Party Licenses

- **hev-socks5-tunnel**: [https://github.com/heiher/hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) (Licensed under the MIT License — see [NOTICE](NOTICE) for copyright details)
- **PCAPdroid** for inspiration: [https://github.com/emanuele-f/PCAPdroid](https://github.com/emanuele-f/PCAPdroid)



## License

Mangos Watch is free software, released under the **[GNU General Public License v3.0](LICENSE)**.

You are free to use, study, modify and share it, as long as derivative works stay free too.
