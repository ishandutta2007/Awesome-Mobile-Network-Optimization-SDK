# Awesome-Mobile-Network-Optimization-SDK

# Top Mobile Network Optimization SDK Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on HTTP/3 & QUIC Transport, Connection Migration, Cellular/Wi-Fi Latency Reduction & Mobile Network Telemetry*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Network Optimization SDKs**. These tools accelerate mobile API calls and media delivery across high-latency, lossy 4G/5G cellular networks and Wi-Fi handoffs—leveraging HTTP/3 (QUIC) 0-RTT connection establishment, connection migration, adaptive compression, smart connection pooling, and real-time network latency/packet-loss observability.

**Examples** include Cloudflare Mobile SDK, Firebase Performance, Datadog Mobile RUM, Sentry Mobile, Embrace, New Relic Mobile, Instabug, Dynatrace Mobile, Bugsnag, and AppDynamics (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for Chromium Cronet HTTP/3 transport stacks, OkHttp/Retrofit QUIC bridges, Rust/C++ QUIC engines (`quiche`, `msquic`), mobile network telemetry SDKs, and poor-network chaos simulators — ideal for mobile engineers, network architects, and performance teams optimizing app responsiveness on constrained connections.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Mobile SDK](https://cloudflare.com)**  
  Mobile network acceleration and observability SDK routing app traffic over Cloudflare's global edge with QUIC/HTTP/3 optimization and real-time latency diagnostics.

- **[Firebase Performance Monitoring](https://google.com)**  
  Google's mobile app performance SDK measuring HTTP/S network request latency, payload sizes, response codes, and app startup times across global carriers.

- **[Datadog Mobile RUM](https://datadoghq.com)**  
  Mobile real user monitoring platform tracking API request waterfalls, DNS/TCP/TLS handshake timings, carrier performance, and backend APM trace correlation.

- **[Sentry Mobile](https://sentry.io)**  
  Application performance and error monitoring SDK providing distributed HTTP spans, slow network bottleneck detection, and release health metrics on iOS and Android.

- **[Embrace](https://embrace.io)**  
  OpenTelemetry-based mobile observability platform capturing 100% of network calls, connection failures, retries, and connectivity transitions across user sessions.

- **[New Relic Mobile](https://newrelic.com)**  
  Mobile APM solution identifying slow API endpoints, HTTP failure rates, and regional carrier/network throughput anomalies across iOS and Android.

- **[Instabug (Luciq)](https://instabug.com)**  
  Mobile performance and observability suite monitoring network request latencies, failed API calls, GraphQL operations, and device connectivity states.

- **[Dynatrace Mobile](https://dynatrace.com)**  
  AI-powered mobile monitoring correlating mobile network request performance and third-party API latency directly with server-side service traces.

- **[BugSnag (SmartBear)](https://bugsnag.com)**  
  Mobile stability and performance monitoring platform capturing network latency spans, HTTP error breadcrumbs, and device connectivity context.

- **[Cisco AppDynamics Mobile](https://appdynamics.com)**  
  Enterprise mobile performance management platform tracking end-to-end network request latency, carrier degradation, and business transaction health.

## Open-Source GitHub Projects

- **[Chromium Cronet (`cronet` / `cronet-android`)](https://googlesource.com)**  
  Google's open-source mobile networking stack extracted from Chrome bringing HTTP/3, QUIC 0-RTT, Brotli compression, and seamless Wi-Fi-to-cellular connection migration to Android and iOS.

- **[cronet-transport-for-okhttp](https://github.com/google/cronet-transport-for-okhttp)**  
  Official Google bridge enabling OkHttp and Retrofit clients on Android to use Cronet as their underlying transport layer for instant QUIC/HTTP/3 acceleration.

- **[OkCronet](https://github.com/limuyang2/okcronet)**  
  MIT-licensed Android networking library offering an OkHttp-compatible API backed natively by Chromium Cronet for HTTP/3, QUIC, and connection pooling.

- **[Cloudflare Quiche](https://github.com)**  
  High-performance Rust implementation of the IETF QUIC transport protocol and HTTP/3 with C/FFI bindings for iOS and Android mobile apps.

- **[Microsoft MsQuic](https://github.com)**  
  Cross-platform, high-throughput C implementation of the IETF QUIC protocol optimized for client/mobile latency and multi-stream multiplexing.

- **[OkHttp (Square)](https://github.com)**  
  Industry-standard open-source HTTP/2 and HTTP/1.1 client for Android and Kotlin Multiplatform featuring transparent GZIP, connection pooling, and response caching.

- **[Ktor Client](https://github.com)**  
  JetBrains' asynchronous Kotlin Multiplatform HTTP client supporting pluggable Darwin (NSURLSession), OkHttp, and Curl engines with automatic retries and timeouts.

- **[Alamofire](https://github.com)**  
  Swift-based HTTP networking library for iOS and macOS wrapping `URLSession` with network reachability monitoring, request retriers, and HTTP/3 support.

- **[cronet_http (Dart / Flutter)](https://github.com)**  
  Official Dart `package:http` bindings allowing Flutter Android apps to route traffic through Google Play Services Cronet with QUIC and HTTP/3.

- **[OpenTelemetry Android (`opentelemetry-android`)](https://github.com)**  
  CNCF open-source mobile RUM SDK automatically instrumenting OkHttp and `HttpURLConnection` network spans, carrier metadata, and connectivity changes.

- **[OpenTelemetry Swift (`opentelemetry-swift`)](https://github.com)**  
  CNCF open-source iOS SDK instrumenting `URLSession` network latency, DNS/TLS timings, and OTLP telemetry export.

- **[Measure](https://github.com)**  
  Apache 2.0 open-source mobile observability platform capturing HTTP request latencies, failed network calls, traces, and device connectivity across iOS, Android, Flutter, and React Native.

- **[Chucker](https://github.com)**  
  Open-source on-device HTTP(S) inspector for Android intercepting OkHttp/Retrofit traffic to debug payloads, headers, compression, and latency directly on mobile devices.

- **[Flipper (Meta)](https://github.com)**  
  Extensible open-source mobile debugging platform providing live network traffic inspection, latency profiling, and performance plugins for iOS, Android, and React Native.

- **[Network Monitor Android](https://github.com/Debatej2299q/network-monitor)**  
  Lightweight open-source Kotlin Android diagnostic app and bridge measuring live ping latency, jitter, packet loss, and connection quality scores.

- **[Comcast (`tylertreat/comcast`)](https://github.com)**  
  Open-source network chaos testing tool simulating high latency, low bandwidth, jitter, and packet loss to validate mobile app resilience on poor cellular links.

- **[OpenPacketLoss (`PacketLossTest`)](https://github.com/openpacketloss/PacketLossTest)**  
  Open-source WebRTC DataChannel network diagnostic tool measuring true unordered packet loss, jitter, and RTT without TCP retransmission masking.

### Additional Strong Open-Source Options

- **[gRPC-Java & gRPC-Swift with Cronet](https://github.com)** for multiplexed, protobuf-compressed mobile RPCs over Chromium's QUIC stack.
- **[ExoPlayer / AndroidX Media3 Cronet Extension](https://github.com)** for adaptive mobile video streaming with reduced rebuffering over Cronet HTTP/3.
- **[Cloudflare Speedtest (`cloudflare/speedtest`)](https://github.com)** for measuring mobile throughput, latency, jitter, and packet loss against edge nodes.
- **[HTTP Toolkit](https://github.com/httptoolkit)** for open-source Android and iOS HTTPS/HTTP2 interception, throttling, and API latency debugging.
- **[Latency Ninja (`kyndryl-open-source/latencyninja`)](https://github.com/kyndryl-open-source/latencyninja)** for injecting ingress/egress latency, jitter, and packet drops in mobile backend test environments.

**Frameworks for building custom systems**: Combine **Chromium Cronet** (`cronet-transport-for-okhttp` / `cronet_http`) with **OkHttp / Ktor / Alamofire**, **OpenTelemetry Android & Swift** (for network span telemetry), and **Chucker / Comcast** for a complete, low-latency mobile networking stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile network optimization SDKs inspecting HTTP headers, IP addresses, or carrier telemetry must comply with Apple App Store / Google Play data safety disclosures, GDPR, and TLS 1.3 certificate pinning best practices.
- Self-hosted open-source QUIC/HTTP/3 backends require proper UDP port 443 firewall rules, fallback to HTTP/2 over TCP for restrictive corporate Wi-Fi networks, and QLOG/OTLP observability.

---
