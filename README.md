![Awesome Mobile Network Optimization SDK](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/HTTP%2F3-QUIC-00ADD8?style=flat-square" alt="HTTP/3 & QUIC" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📱 Awesome Mobile Network Optimization SDK

> **Curated List of SaaS Products & Open-Source GitHub Projects**  
> *Focused on HTTP/3 & QUIC Transport, Connection Migration, Cellular/Wi-Fi Latency Reduction & Mobile Network Telemetry*  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Network Optimization SDKs**. These tools accelerate mobile API calls and media delivery across high-latency, lossy 4G/5G cellular networks and Wi-Fi handoffs—leveraging HTTP/3 (QUIC) 0-RTT connection establishment, connection migration, adaptive compression, smart connection pooling, and real-time network latency/packet-loss observability.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The broader **Application Performance Monitoring (APM)** market is estimated at **$10.3B–$15.87B in 2026** (growing at 11%–29% CAGR), while the **Network Performance Monitoring (NPM)** segment accounts for **$3.41B–$4.5B+** propelled by 5G rollouts and mobile-first traffic. The sector exhibits **medium-to-high concentration at the enterprise top**—dominated by a handful of multi-billion-dollar full-stack observability platforms (Datadog, Dynatrace, Cisco AppDynamics, New Relic)—while remaining **fragmented at the developer/open-source edges**, where OpenTelemetry standards and specialized QUIC/HTTP3 libraries let teams compose lightweight, custom stacks.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by company size (market cap / valuation / annual revenue, descending).*

| Product | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limit | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Firebase Performance Monitoring](https://firebase.google.com/products/performance)** (Google) | ~$2T+ Market Cap (Alphabet, ~$350B+ rev) | **$0/mo** on Spark; Blaze pay-as-you-go from **$0.04/GB** network/storage | **Free forever (Spark plan):** unlimited performance traces & network request monitoring within project quotas | Google's mobile app performance SDK measuring HTTP/S network request latency, payload sizes, response codes, and app startup times across global carriers. |
| **[Cisco AppDynamics Mobile](https://www.appdynamics.com)** | ~$350B–$516B Market Cap (~$63.3B FY26 rev) | **$6/month per CPU core** (Infrastructure) + **$33/month per CPU core** (Pro APM) | **30-day free trial** (full Pro/Enterprise mobile RUM evaluation, no credit card required) | Enterprise mobile performance management platform tracking end-to-end network request latency, carrier degradation, and business transaction health. |
| **[Cloudflare Mobile SDK](https://www.cloudflare.com)** | ~$125B Market Cap (~$2.73B TTM rev) | **$5/month** (Workers Paid) / **$20/month** (Pro) for edge routing & acceleration | **Free forever (Cloudflare Free plan):** 100,000 Workers requests/day & core edge diagnostics | Mobile network acceleration and observability SDK routing app traffic over Cloudflare's global edge with QUIC/HTTP/3 optimization and real-time latency diagnostics. |
| **[Datadog Mobile RUM](https://www.datadoghq.com)** | ~$55B–$60B Market Cap (~$4.28B TTM rev) | **$0.15 per 1,000 sessions** (RUM Measure) / **$3.00 per 1,000 sessions** (RUM Investigate) | **14-day free trial** for Mobile RUM (permanent free tier covers up to 5 infra hosts only, excludes RUM) | Mobile real user monitoring platform tracking API request waterfalls, DNS/TCP/TLS handshake timings, carrier performance, and backend APM trace correlation. |
| **[Dynatrace Mobile](https://www.dynatrace.com)** | ~$13B–$15B Market Cap (~$2.18B TTM rev) | **$0.00225 per user session** (Real User Monitoring consumption) | **15-day free trial** with full Mobile RUM & session analysis access | AI-powered mobile monitoring correlating mobile network request performance and third-party API latency directly with server-side service traces. |
| **[New Relic Mobile](https://newrelic.com)** | $6.5B Acquisition Valuation (~$900M est. rev) | **$49/month** per Core User (Standard) / **$349/month** per Full Platform User (Pro) + **$0.30/GB** | **Free forever:** **100 GB/month** data ingest, 1 Full Platform User, unlimited basic users, 8-day retention | Mobile APM solution identifying slow API endpoints, HTTP failure rates, and regional carrier/network throughput anomalies across iOS and Android. |
| **[Sentry Mobile](https://sentry.io)** | $3B Valuation (~$150M–$250M+ ARR) | **$26/month** (Team plan, annual) | **Free forever (Developer plan):** 5,000 errors, 5M spans, 50 session replays/mo, 1 user | Application performance and error monitoring SDK providing distributed HTTP spans, slow network bottleneck detection, and release health metrics on iOS and Android. |
| **[BugSnag (SmartBear)](https://www.bugsnag.com)** | ~$1.7B+ SmartBear Valuation | **$65/user/month** (Select/Preferred tiers based on event volume) | **Free forever (Free plan):** 7,500 error events & 1M spans/mo, 1 user; plus **14-day Pro trial** | Mobile stability and performance monitoring platform capturing network latency spans, HTTP error breadcrumbs, and device connectivity context. |
| **[Instabug (Luciq)](https://www.instabug.com)** | ~$20M–$40M est. rev (Private, Insight/Accel backed) | **$249/month** (historical Basic/Pro entry; now DAU-based custom quotes) | **14-day free trial / POC** via sales demo (no permanent free tier) | Mobile performance and observability suite monitoring network request latencies, failed API calls, GraphQL operations, and device connectivity states. |
| **[Embrace](https://embrace.io)** | ~$20M–$25M est. rev ($57M+ raised) | **$400/month** minimum (Pro volume-based session pricing) | **Free forever (Free plan):** up to **1M sessions/year**, 5 users, 3-day retention, 100 GB logs/year | OpenTelemetry-based mobile observability platform capturing 100% of network calls, connection failures, retries, and connectivity transitions across user sessions. |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[OkHttp (Square)](https://github.com/square/okhttp)** [![Stars](https://img.shields.io/github/stars/square/okhttp?style=social&color=white)](https://github.com/square/okhttp/stargazers)  
  Industry-standard open-source HTTP/2 and HTTP/1.1 client for Android and Kotlin Multiplatform featuring transparent GZIP, connection pooling, and response caching.

- **[Retrofit (Square)](https://github.com/square/retrofit)** [![Stars](https://img.shields.io/github/stars/square/retrofit?style=social&color=white)](https://github.com/square/retrofit/stargazers)  
  Type-safe HTTP client for Android and Java built on OkHttp, supporting pluggable call adapters, protobuf/JSON converters, and Cronet transport bridges.

- **[Alamofire](https://github.com/Alamofire/Alamofire)** [![Stars](https://img.shields.io/github/stars/Alamofire/Alamofire?style=social&color=white)](https://github.com/Alamofire/Alamofire/stargazers)  
  Swift-based HTTP networking library for iOS and macOS wrapping `URLSession` with network reachability monitoring, request retriers, and HTTP/3 support.

- **[Moya](https://github.com/Moya/Moya)** [![Stars](https://img.shields.io/github/stars/Moya/Moya?style=social&color=white)](https://github.com/Moya/Moya/stargazers)  
  Network abstraction layer written in Swift over Alamofire, providing compile-time API endpoint safety, request/response logging, and plugin-based telemetry.

- **[Ktor Client](https://github.com/ktorio/ktor)** [![Stars](https://img.shields.io/github/stars/ktorio/ktor?style=social&color=white)](https://github.com/ktorio/ktor/stargazers)  
  JetBrains' asynchronous Kotlin Multiplatform HTTP client supporting pluggable Darwin (`NSURLSession`), OkHttp, and Curl engines with automatic retries and timeouts.

- **[Flipper (Meta)](https://github.com/facebook/flipper)** [![Stars](https://img.shields.io/github/stars/facebook/flipper?style=social&color=white)](https://github.com/facebook/flipper/stargazers)  
  Extensible open-source mobile debugging platform providing live network traffic inspection, latency profiling, and performance plugins for iOS, Android, and React Native.

- **[Cloudflare Quiche](https://github.com/cloudflare/quiche)** [![Stars](https://img.shields.io/github/stars/cloudflare/quiche?style=social&color=white)](https://github.com/cloudflare/quiche/stargazers)  
  High-performance Rust implementation of the IETF QUIC transport protocol and HTTP/3 with C/FFI bindings for iOS and Android mobile apps.

- **[quic-go](https://github.com/quic-go/quic-go)** [![Stars](https://img.shields.io/github/stars/quic-go/quic-go?style=social&color=white)](https://github.com/quic-go/quic-go/stargazers)  
  Production-grade QUIC and HTTP/3 implementation in pure Go, widely used for mobile-facing edge proxies, 0-RTT backends, and connection migration testing.

- **[Comcast (`tylertreat/comcast`)](https://github.com/tylertreat/comcast)** [![Stars](https://img.shields.io/github/stars/tylertreat/comcast?style=social&color=white)](https://github.com/tylertreat/comcast/stargazers)  
  Open-source network chaos testing tool simulating high latency, low bandwidth, jitter, and packet loss to validate mobile app resilience on poor cellular links.

- **[Microsoft MsQuic](https://github.com/microsoft/msquic)** [![Stars](https://img.shields.io/github/stars/microsoft/msquic?style=social&color=white)](https://github.com/microsoft/msquic/stargazers)  
  Cross-platform, high-throughput C implementation of the IETF QUIC protocol optimized for client/mobile latency and multi-stream multiplexing.

- **[Chucker](https://github.com/ChuckerTeam/chucker)** [![Stars](https://img.shields.io/github/stars/ChuckerTeam/chucker?style=social&color=white)](https://github.com/ChuckerTeam/chucker/stargazers)  
  Open-source on-device HTTP(S) inspector for Android intercepting OkHttp/Retrofit traffic to debug payloads, headers, compression, and latency directly on mobile devices.

- **[AndroidX Media3 / ExoPlayer](https://github.com/androidx/media)** [![Stars](https://img.shields.io/github/stars/androidx/media?style=social&color=white)](https://github.com/androidx/media/stargazers)  
  Official Jetpack media library featuring a Cronet DataSource extension for adaptive mobile video streaming with reduced rebuffering over HTTP/3.

- **[Measure](https://github.com/measure-sh/measure)** [![Stars](https://img.shields.io/github/stars/measure-sh/measure?style=social&color=white)](https://github.com/measure-sh/measure/stargazers)  
  Apache 2.0 open-source mobile observability platform capturing HTTP request latencies, failed network calls, traces, and device connectivity across iOS, Android, Flutter, and React Native.

- **[cronet_http (Dart / Flutter)](https://github.com/dart-lang/http)** [![Stars](https://img.shields.io/github/stars/dart-lang/http?style=social&color=white)](https://github.com/dart-lang/http/stargazers)  
  Official Dart `package:http` bindings allowing Flutter Android apps to route traffic through Google Play Services Cronet with QUIC and HTTP/3.

- **[Cloudflare Speedtest](https://github.com/cloudflare/speedtest)** [![Stars](https://img.shields.io/github/stars/cloudflare/speedtest?style=social&color=white)](https://github.com/cloudflare/speedtest/stargazers)  
  Open-source network quality measurement tool for evaluating mobile throughput, latency, jitter, and packet loss against edge nodes.

- **[HTTP Toolkit Android](https://github.com/httptoolkit/httptoolkit-android)** [![Stars](https://img.shields.io/github/stars/httptoolkit/httptoolkit-android?style=social&color=white)](https://github.com/httptoolkit/httptoolkit-android/stargazers)  
  Open-source Android HTTPS/HTTP2 interception, throttling, and API latency debugging companion app.

- **[cronet-transport-for-okhttp](https://github.com/google/cronet-transport-for-okhttp)** [![Stars](https://img.shields.io/github/stars/google/cronet-transport-for-okhttp?style=social&color=white)](https://github.com/google/cronet-transport-for-okhttp/stargazers)  
  Official Google bridge enabling OkHttp and Retrofit clients on Android to use Cronet as their underlying transport layer for instant QUIC/HTTP/3 acceleration.

- **[OpenTelemetry Swift (`opentelemetry-swift`)](https://github.com/open-telemetry/opentelemetry-swift)** [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-swift?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-swift/stargazers)  
  CNCF open-source iOS SDK instrumenting `URLSession` network latency, DNS/TLS timings, and OTLP telemetry export.

- **[OpenTelemetry Android (`opentelemetry-android`)](https://github.com/open-telemetry/opentelemetry-android)** [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-android?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-android/stargazers)  
  CNCF open-source mobile RUM SDK automatically instrumenting OkHttp and `HttpURLConnection` network spans, carrier metadata, and connectivity changes.

- **[OkCronet](https://github.com/limuyang2/okcronet)** [![Stars](https://img.shields.io/github/stars/limuyang2/okcronet?style=social&color=white)](https://github.com/limuyang2/okcronet/stargazers)  
  MIT-licensed Android networking library offering an OkHttp-compatible API backed natively by Chromium Cronet for HTTP/3, QUIC, and connection pooling.

- **[OpenPacketLoss (`PacketLossTest`)](https://github.com/openpacketloss/PacketLossTest)** [![Stars](https://img.shields.io/github/stars/openpacketloss/PacketLossTest?style=social&color=white)](https://github.com/openpacketloss/PacketLossTest/stargazers)  
  Open-source WebRTC DataChannel network diagnostic tool measuring true unordered packet loss, jitter, and RTT without TCP retransmission masking.

- **[Latency Ninja](https://github.com/kyndryl-open-source/latencyninja)** [![Stars](https://img.shields.io/github/stars/kyndryl-open-source/latencyninja?style=social&color=white)](https://github.com/kyndryl-open-source/latencyninja/stargazers)  
  Open-source chaos engineering tool for injecting ingress/egress latency, jitter, and packet drops in mobile backend test environments.

- **[Network Monitor Android](https://github.com/Debatej2299q/network-monitor)** [![Stars](https://img.shields.io/github/stars/Debatej2299q/network-monitor?style=social&color=white)](https://github.com/Debatej2299q/network-monitor/stargazers)  
  Lightweight open-source Kotlin Android diagnostic app and bridge measuring live ping latency, jitter, packet loss, and connection quality scores.

**Frameworks for building custom systems**: Combine **Chromium Cronet** (`cronet-transport-for-okhttp` / `cronet_http`) with **OkHttp / Ktor / Alamofire**, **OpenTelemetry Android & Swift** (for network span telemetry), and **Chucker / Comcast** for a complete, low-latency mobile networking stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile network optimization SDKs inspecting HTTP headers, IP addresses, or carrier telemetry must comply with Apple App Store / Google Play data safety disclosures, GDPR, and TLS 1.3 certificate pinning best practices.
- Self-hosted open-source QUIC/HTTP/3 backends require proper UDP port 443 firewall rules, fallback to HTTP/2 over TCP for restrictive corporate Wi-Fi networks, and QLOG/OTLP observability.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Mobile-Network-Optimization-SDK&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Mobile-Network-Optimization-SDK&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Network-Optimization-SDK&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Network-Optimization-SDK&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Mobile Network Optimization SDK**! 🙏  
If you found this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing your favorite mobile networking tools
- 📢 **Sharing** it with your team and mobile engineering community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — ishandutta2007](https://github.com/sponsors/ishandutta2007)
