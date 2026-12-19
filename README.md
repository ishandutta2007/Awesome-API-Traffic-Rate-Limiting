<p align="center">
  <img src="assets/banner.svg" alt="Awesome API & Traffic Rate Limiting Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-API-Traffic-Rate-Limiting/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-API-Traffic-Rate-Limiting?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-API-Traffic-Rate-Limiting/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-API-Traffic-Rate-Limiting?style=flat-square" alt="GitHub forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚦 Awesome API & Traffic Rate Limiting

> **Top Open-Source & SaaS API Traffic Rate Limiting, Throttling, Quotas, and DDoS Protection Tools** 🌟 *Star this repository if you find it useful!* 🌟

A curated, SEO-friendly directory of the best **open-source API & traffic rate-limiting software**, **distributed rate-limit services**, **high-performance reverse proxies**, **cloud-native API gateways** with token/quota throttling, **in-memory data stores** (Redis, Valkey, Dragonfly), **WAF & DDoS traffic-shaping engines**, **language-specific rate-limiting libraries** (Java, Go, Node.js, Python, Rust), and **commercial SaaS edge rate-limiting platforms**.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [⚡ Distributed Rate-Limiting Services & High-Performance Reverse Proxies](#-distributed-rate-limiting-services--high-performance-reverse-proxies)
  - [🚪 API Gateways with Rate Limiting, Quotas & AI Token Throttling](#-api-gateways-with-rate-limiting-quotas--ai-token-throttling)
  - [🧠 In-Memory Data Stores & Distributed State Backends for Rate Limiting](#-in-memory-data-stores--distributed-state-backends-for-rate-limiting)
  - [🛡️ WAFs, Bot Mitigation & Network-Layer Traffic Shaping / DDoS Defense](#️-wafs-bot-mitigation--network-layer-traffic-shaping--ddos-defense)
  - [📦 Language-Specific Rate-Limiting Libraries & Middleware](#-language-specific-rate-limiting-libraries--middleware)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 eSector Overview & Market Dynamics](#-esector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

### ⚡ Distributed Rate-Limiting Services & High-Performance Reverse Proxies

* [Caddy (with caddy-ratelimit)](https://caddyserver.com) [![GitHub_Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers) - Extensible Go web server and reverse proxy supporting dynamic sliding-window rate limiting per IP, header, or route. ([Source Code](https://github.com/caddyserver/caddy))
* [Traefik Proxy](https://traefik.io) [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers) - Cloud-native reverse proxy and ingress controller with built-in RateLimit and InFlightReq middleware for smoothing traffic bursts. ([Source Code](https://github.com/traefik/traefik))
* [NGINX](https://nginx.org) [![GitHub_Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers) - High-performance reverse proxy and load balancer offering built-in leaky-bucket request rate limiting (`ngx_http_limit_req_module`) and connection throttling (`ngx_http_limit_conn_module`). ([Source Code](https://github.com/nginx/nginx))
* [Envoy Proxy](https://envoyproxy.io) [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers) - Cloud-native edge and service proxy featuring local token-bucket filters and native integration with distributed gRPC rate-limiting services. ([Source Code](https://github.com/envoyproxy/envoy))
* [Pingora (Cloudflare)](https://github.com/cloudflare/pingora) [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/pingora?style=social&color=white)](https://github.com/cloudflare/pingora/stargazers) - Open-source Rust proxy framework powering Cloudflare's edge, featuring `pingora-limits` for ultra-fast, memory-efficient rate counting. ([Source Code](https://github.com/cloudflare/pingora))
* [HAProxy](https://haproxy.org) [![GitHub_Stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social&color=white)](https://github.com/haproxy/haproxy/stargazers) - Industry-standard TCP/HTTP load balancer using high-speed in-memory stick tables to track sliding-window request rates, error rates, and concurrent connections. ([Source Code](https://github.com/haproxy/haproxy))
* [Envoy Rate Limit Service](https://github.com/envoyproxy/ratelimit) [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/ratelimit?style=social&color=white)](https://github.com/envoyproxy/ratelimit/stargazers) - Standalone Go/gRPC distributed rate-limiting service backed by Redis, designed for Envoy and service-mesh architectures. ([Source Code](https://github.com/envoyproxy/ratelimit))
* [Limitador (Kuadrant)](https://github.com/Kuadrant/limitador) [![GitHub_Stars](https://img.shields.io/github/stars/Kuadrant/limitador?style=social&color=white)](https://github.com/Kuadrant/limitador/stargazers) - High-performance open-source rate-limiting service written in Rust supporting Envoy's Rate Limit Protocol (RLS) and in-memory or Redis storage. ([Source Code](https://github.com/Kuadrant/limitador))

### 🚪 API Gateways with Rate Limiting, Quotas & AI Token Throttling

* [LiteLLM Proxy](https://litellm.ai) [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers) - Open-source AI model gateway enforcing per-user, per-team, and per-key Requests Per Minute (RPM) and Tokens Per Minute (TPM) rate limits across 100+ LLMs. ([Source Code](https://github.com/BerriAI/litellm))
* [Kong Gateway (OSS)](https://konghq.com) [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) - Cloud-native API gateway featuring Rate Limiting, Response Rate Limiting, and AI Rate Limiting plugins for throttling requests and LLM tokens. ([Source Code](https://github.com/Kong/kong))
* [Apache APISIX](https://apisix.apache.org) [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers) - Dynamic, real-time open-source API gateway built on NGINX and LuaJIT with `limit-req`, `limit-count`, `limit-conn`, and AI token-throttling plugins. ([Source Code](https://github.com/apache/apisix))
* [Tyk (Open Source)](https://tyk.io) [![GitHub_Stars](https://img.shields.io/github/stars/TykTechnologies/tyk?style=social&color=white)](https://github.com/TykTechnologies/tyk/stargazers) - Lightweight open-source API gateway written in Go providing distributed Redis-backed rate limiting, rolling usage quotas, and per-key throttling. ([Source Code](https://github.com/TykTechnologies/tyk))
* [KrakenD](https://krakend.io) [![GitHub_Stars](https://img.shields.io/github/stars/krakend/krakend-ce?style=social&color=white)](https://github.com/krakend/krakend-ce/stargazers) - Ultra-fast stateless API Gateway written in Go with router-level and backend-level rate limiting and circuit breakers. ([Source Code](https://github.com/krakend/krakend-ce))
* [Gravitee.io](https://gravitee.io) [![GitHub_Stars](https://img.shields.io/github/stars/gravitee-io/gravitee-api-management?style=social&color=white)](https://github.com/gravitee-io/gravitee-api-management/stargazers) - Full-lifecycle open-source API management platform offering granular rate-limiting, quota, and spike-arrest policies across API plans. ([Source Code](https://github.com/gravitee-io/gravitee-api-management))
* [ai-panel](https://github.com/ai-dashboad/ai-panel) [![GitHub_Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers) - MIT-licensed, self-hosted AI API gateway and token relay written in Go and React that enforces per-key RPM and TPM rate limits, with OpenAI and Anthropic compatibility, upstream key-pool failover, and prepaid usage billing. ([Source Code](https://github.com/ai-dashboad/ai-panel))

### 🧠 In-Memory Data Stores & Distributed State Backends for Rate Limiting

* [Redis (Community / OSS)](https://redis.io) [![GitHub_Stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers) - In-memory data structure store powering distributed fixed-window, sliding-window log, and GCRA (Generic Cell Rate Algorithm) rate limiters via `redis-cell`. ([Source Code](https://github.com/redis/redis))
* [Dragonfly](https://dragonflydb.io) [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers) - Modern, multi-threaded in-memory datastore drop-in compatible with Redis, engineered for ultra-high-throughput rate-limiting counters. ([Source Code](https://github.com/dragonflydb/dragonfly))
* [Valkey](https://valkey.io) [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers) - High-performance, Linux Foundation open-source in-memory key-value datastore (Redis fork) widely used for atomic Lua-scripted sliding-window and token-bucket rate limiters. ([Source Code](https://github.com/valkey-io/valkey))
* [KeyDB](https://keydb.dev) [![GitHub_Stars](https://img.shields.io/github/stars/Snapchat/KeyDB?style=social&color=white)](https://github.com/Snapchat/KeyDB/stargazers) - High-performance multithreaded fork of Redis designed for low-latency distributed caching and rate-limiting workloads. ([Source Code](https://github.com/Snapchat/KeyDB))

### 🛡️ WAFs, Bot Mitigation & Network-Layer Traffic Shaping / DDoS Defense

* [Cilium (eBPF / XDP Bandwidth Manager)](https://cilium.io) [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers) - eBPF-based Kubernetes networking stack offering kernel-level XDP packet dropping, pod egress rate limiting, and EDT (Earliest Departure Time) traffic shaping. ([Source Code](https://github.com/cilium/cilium))
* [Fail2Ban](https://fail2ban.org) [![GitHub_Stars](https://img.shields.io/github/stars/fail2ban/fail2ban?style=social&color=white)](https://github.com/fail2ban/fail2ban/stargazers) - Classic open-source intrusion prevention framework that scans server logs for excessive request rates and updates firewall rules dynamically. ([Source Code](https://github.com/fail2ban/fail2ban))
* [CrowdSec](https://crowdsec.net) [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) - Collaborative, open-source behavioral IPS and WAF engine that detects and blocks HTTP floods, credential stuffing, and aggressive API scraping. ([Source Code](https://github.com/crowdsecurity/crowdsec))
* [BunkerWeb](https://bunkerweb.io) [![GitHub_Stars](https://img.shields.io/github/stars/bunkerity/bunkerweb?style=social&color=white)](https://github.com/bunkerity/bunkerweb/stargazers) - Next-generation open-source WAF and reverse proxy built on NGINX featuring automated rate limiting, bad-behavior banning, and antibot challenges. ([Source Code](https://github.com/bunkerity/bunkerweb))
* [Coraza WAF](https://coraza.io) [![GitHub_Stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers) - Enterprise-grade open-source Web Application Firewall written in Go supporting custom rate-limiting and anomaly-scoring rules. ([Source Code](https://github.com/corazawaf/coraza))

### 📦 Language-Specific Rate-Limiting Libraries & Middleware

* [Resilience4j (Java)](https://resilience4j.readme.io) [![GitHub_Stars](https://img.shields.io/github/stars/resilience4j/resilience4j?style=social&color=white)](https://github.com/resilience4j/resilience4j/stargazers) - Lightweight fault-tolerance library for Java providing RateLimiter, Bulkhead, and CircuitBreaker modules. ([Source Code](https://github.com/resilience4j/resilience4j))
* [rate-limiter-flexible (Node.js)](https://github.com/animir/node-rate-limiter-flexible) [![GitHub_Stars](https://img.shields.io/github/stars/animir/node-rate-limiter-flexible?style=social&color=white)](https://github.com/animir/node-rate-limiter-flexible/stargazers) - High-performance Node.js rate-limiting library supporting Redis, Memcached, PostgreSQL, Cluster, and in-memory stores. ([Source Code](https://github.com/animir/node-rate-limiter-flexible))
* [express-rate-limit (Node.js)](https://github.com/express-rate-limit/express-rate-limit) [![GitHub_Stars](https://img.shields.io/github/stars/express-rate-limit/express-rate-limit?style=social&color=white)](https://github.com/express-rate-limit/express-rate-limit/stargazers) - Basic, widely adopted rate-limiting middleware for Express.js applications with pluggable external stores. ([Source Code](https://github.com/express-rate-limit/express-rate-limit))
* [Tollbooth (Go)](https://github.com/didip/tollbooth) [![GitHub_Stars](https://img.shields.io/github/stars/didip/tollbooth?style=social&color=white)](https://github.com/didip/tollbooth/stargazers) - Simple HTTP rate-limiting middleware for Go supporting IP, header, basic auth, and custom key limiting. ([Source Code](https://github.com/didip/tollbooth))
* [Bucket4j (Java)](https://bucket4j.com) [![GitHub_Stars](https://img.shields.io/github/stars/bucket4j/bucket4j?style=social&color=white)](https://github.com/bucket4j/bucket4j/stargazers) - Popular Java rate-limiting library based on the token-bucket algorithm supporting local, JCache, Hazelcast, and Redis distributed clusters. ([Source Code](https://github.com/bucket4j/bucket4j))
* [ulule/limiter (Go)](https://github.com/ulule/limiter) [![GitHub_Stars](https://img.shields.io/github/stars/ulule/limiter?style=social&color=white)](https://github.com/ulule/limiter/stargazers) - Dead-simple rate-limiting middleware for Go with Redis and in-memory backends. ([Source Code](https://github.com/ulule/limiter))
* [SlowAPI (Python)](https://github.com/laurentS/slowapi) [![GitHub_Stars](https://img.shields.io/github/stars/laurentS/slowapi?style=social&color=white)](https://github.com/laurentS/slowapi/stargazers) - Rate-limiting library for FastAPI and Starlette inspired by Flask-Limiter with Redis and Memcached backends. ([Source Code](https://github.com/laurentS/slowapi))
* [go-redis/redis_rate (Go)](https://github.com/go-redis/redis_rate) [![GitHub_Stars](https://img.shields.io/github/stars/go-redis/redis_rate?style=social&color=white)](https://github.com/go-redis/redis_rate/stargazers) - Redis-backed GCRA (Generic Cell Rate Algorithm) distributed rate-limiting library for Go. ([Source Code](https://github.com/go-redis/redis_rate))
* [Governor (Rust)](https://github.com/boinkor-net/governor) [![GitHub_Stars](https://img.shields.io/github/stars/boinkor-net/governor?style=social&color=white)](https://github.com/boinkor-net/governor/stargazers) - High-speed, lock-free rate-limiting library for Rust implementing the Generic Cell Rate Algorithm (GCRA). ([Source Code](https://github.com/boinkor-net/governor))

---

## ☁️ SaaS / Hosted Platforms

### 📊 eSector Overview & Market Dynamics

The global API Management and Cloud WAAP (Web Application and API Protection) market—which encompasses SaaS rate limiting—is estimated at **$7.4B–$10.9B in 2026** (with dedicated API rate-limiting platforms accounting for **$0.78B–$1.42B**). The sector is **moderately concentrated at the platform layer** among hyperscalers and edge CDN/security giants (AWS, Cloudflare, Akamai, Thales/Imperva) that bundle rate limiting into broader WAAP and gateway suites, while **fragmented at the specialized edge** with agile, developer-first and pure-play API security vendors.

| Platform | Description | Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [AWS WAF & AWS API Gateway Throttling](https://amazon.com) | Managed cloud web application firewall and API gateway providing rate-based rules, burst/steady-state throttling, and usage plan quotas. | API Gateway: **$1.00/1M** requests (HTTP API) or **$3.50/1M** requests (REST API); AWS WAF: **$5.00/mo** per Web ACL + **$1.00/mo** per rule + **$0.60/1M** requests. | API Gateway: **1M HTTP API calls/mo** & **1M REST API calls/mo** free for **12 months**; AWS WAF: **no standalone free tier** (billed from first request). | **$128.7B** AWS revenue / **$716.9B** Amazon total (FY2025) |
| [Imperva Cloud WAF & API Security (Thales)](https://imperva.com) | Cloud edge security suite delivering granular API rate limiting, automated bot mitigation, and DDoS defense. | Starts at **$59/mo** per site (entry/pro self-service) up to **$299+/mo**; enterprise App Protect Core packages start around **$6,000/yr** (10 Mbps). | **30-day free trial** of Cloud Application Security (WAF, DDoS, Bot Protection, CDN), capped at **100 Mbps** trial bandwidth. | **€22.1B** Thales Group revenue / **€3.85B** Cyber & Digital segment (FY2025) |
| [Akamai App & API Protector](https://akamai.com) | Enterprise cloud WAAP and edge rate-limiting platform offering adaptive rate controls, bot management, and volumetric DDoS protection. | Enterprise quote-only (per-GB bandwidth or per-request consumption; baseline marketplace unit pricing from fractions of a cent per request). | **30-day free trial** available via Akamai sales/partner scoping for enterprise web and API traffic evaluation. | **$4.21B** revenue (FY2025) |
| [Cloudflare Rate Limiting & WAF](https://cloudflare.com) | Global Anycast edge rate limiting protecting websites and APIs against DDoS attacks, brute-force logins, and API abuse with sub-second rule propagation. | Free plan at **$0/mo**; Pro starts at **$20/mo** (annual) / **$25/mo** (monthly); Business at **$200/mo** (annual). | **Free forever:** **1 Rate Limiting rule** per zone, **IP-based counting only** (`ip.src`), fixed-interval windows (e.g., 10s). | **$2.17B** revenue (FY2025) |
| [Kong Konnect](https://konghq.com) | Managed enterprise API gateway platform offering distributed rate limiting, consumer usage quotas, and AI token rate-limiting policies across multi-cloud clusters. | Konnect Plus starts at **$0** base + usage-based (~**$200 per extra 1M requests** beyond included tier, capped at 10M/mo before Enterprise). | **30-day free trial** of Konnect Plus (no credit card required), transitioning to a restricted PoC/sandbox tier (**1M requests/mo** baseline). | **$2.0B** valuation (~**$100M** ARR) |
| [Fastly Edge Rate Limiting](https://fastly.com) | Real-time edge rate-limiting and DDoS mitigation service executing at the network edge to block abusive traffic before it reaches origin servers. | Bundled platform packages start at **$1,500/mo** (Basic) and **$6,000/mo** (Starter), or custom usage-based enterprise contracts. | **$50/mo** recurring developer credit (no expiration, no credit card) for core CDN/Compute; Edge Rate Limiting requires sales/staff provisioning. | **$624M** revenue (FY2025) |
| [Upstash Ratelimit](https://upstash.com) | Serverless, low-latency rate-limiting SDK and global Redis service engineered for Cloudflare Workers, Vercel Edge Functions, and Next.js. | Pay-As-You-Go at **$0.20 per 100K commands**; fixed plans start at **$10/mo** (250 MB storage). | **Free forever:** **500,000 commands/mo**, **250 MB** data, **10 GB/mo** bandwidth, **10,000 ops/sec**, **1 database**. | **~$12M–$13M** total funding (>**$1M** ARR, private) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-API-Traffic-Rate-Limiting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-API-Traffic-Rate-Limiting&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome API & Traffic Rate Limiting**! 🙏

If this curated list helped you discover a tool, architect a resilient system, or save research time:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your team and developer community

You can also support ongoing curation and open-source maintenance:
☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source rate-limiting tools, update benchmarks, or refine SaaS pricing details.

## 📄 License

This repository is licensed under the MIT License.
