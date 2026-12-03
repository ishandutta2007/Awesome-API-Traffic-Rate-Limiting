# Awesome-API-Traffic-Rate-Limiting

# Awesome API & Traffic Rate Limiting [![Awesome](https://awesome.re)](https://awesome.re)

Top API Traffic Rate Limiting (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source API & traffic rate limiting software, distributed rate-limit services & high-performance reverse proxies, cloud-native API gateways with token/quota throttling, in-memory data stores & sliding-window algorithms, WAF & DDoS traffic shaping engines, language-specific rate-limiting libraries, and commercial SaaS edge rate-limiting platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Distributed Rate-Limiting Services & High-Performance Reverse Proxies](#distributed-rate-limiting-services--high-performance-reverse-proxies)
  - [API Gateways with Rate Limiting, Quotas & AI Token Throttling](#api-gateways-with-rate-limiting-quotas--ai-token-throttling)
  - [In-Memory Data Stores & Distributed State Backends for Rate Limiting](#in-memory-data-stores--distributed-state-backends-for-rate-limiting)
  - [WAFs, Bot Mitigation & Network-Layer Traffic Shaping / DDoS Defense](#wafs-bot-mitigation--network-layer-traffic-shaping--ddos-defense)
  - [Language-Specific Rate-Limiting Libraries & Middleware](#language-specific-rate-limiting-libraries--middleware)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Distributed Rate-Limiting Services & High-Performance Reverse Proxies

* [Envoy Proxy & Envoy Rate Limit Service](https://envoyproxy.io) - Cloud-native edge and service proxy featuring local token-bucket filters alongside a standalone distributed gRPC rate-limiting service backed by Redis. ([Source Code](https://github.com))
* [NGINX](https://nginx.org) - High-performance reverse proxy and load balancer offering built-in leaky-bucket request rate limiting (`ngx_http_limit_req_module`) and connection throttling (`ngx_http_limit_conn_module`). ([Source Code](https://github.com))
* [HAProxy](https://haproxy.org) - Industry-standard TCP/HTTP load balancer using high-speed in-memory stick tables to track sliding-window request rates, error rates, and concurrent connections. ([Source Code](https://github.com))
* [Traefik Proxy](https://traefik.io) - Cloud-native reverse proxy and ingress controller with built-in RateLimit and InFlightReq middleware for smoothing traffic bursts. ([Source Code](https://github.com))
* [Caddy (with caddy-ratelimit)](https://caddyserver.com) - Extensible Go web server and reverse proxy supporting dynamic sliding-window rate limiting per IP, header, or route. ([Source Code](https://github.com))
* [Pingora (Cloudflare)](https://github.com) - Open-source Rust proxy framework powering Cloudflare's edge, featuring `pingora-limits` for ultra-fast, memory-efficient rate counting.
* [Limitador (Kuadrant)](https://github.com) - High-performance open-source rate-limiting service written in Rust supporting Envoy's Rate Limit Protocol (RLS) and in-memory or Redis storage.

### API Gateways with Rate Limiting, Quotas & AI Token Throttling

* [Kong Gateway (OSS)](https://konghq.com) - Cloud-native API gateway featuring Rate Limiting, Response Rate Limiting, and AI Rate Limiting plugins for throttling requests and LLM tokens. ([Source Code](https://github.com))
* [Apache APISIX](https://apache.org) - Dynamic, real-time open-source API gateway built on NGINX and LuaJIT with `limit-req`, `limit-count`, `limit-conn`, and AI token-throttling plugins. ([Source Code](https://github.com))
* [Tyk (Open Source)](https://tyk.io) - Lightweight open-source API gateway written in Go providing distributed Redis-backed rate limiting, rolling usage quotas, and per-key throttling. ([Source Code](https://github.com))
* [Gravitee.io](https://gravitee.io) - Full-lifecycle open-source API management platform offering granular rate-limiting, quota, and spike-arrest policies across API plans. ([Source Code](https://github.com))
* [KrakenD](https://krakend.io) - Ultra-fast stateless API Gateway written in Go with router-level and backend-level rate limiting and circuit breakers. ([Source Code](https://github.com))
* [LiteLLM Proxy](https://litellm.ai) - Open-source AI model gateway enforcing per-user, per-team, and per-key Requests Per Minute (RPM) and Tokens Per Minute (TPM) rate limits across 100+ LLMs. ([Source Code](https://github.com))

### In-Memory Data Stores & Distributed State Backends for Rate Limiting

* [Valkey](https://valkey.io) - High-performance, Linux Foundation open-source in-memory key-value datastore (Redis fork) widely used for atomic Lua-scripted sliding-window and token-bucket rate limiters. ([Source Code](https://github.com))
* [Redis (Community / OSS)](https://redis.io) - In-memory data structure store powering distributed fixed-window, sliding-window log, and GCRA (Generic Cell Rate Algorithm) rate limiters via `redis-cell`. ([Source Code](https://github.com))
* [Dragonfly](https://dragonflydb.io) - Modern, multi-threaded in-memory datastore drop-in compatible with Redis, engineered for ultra-high-throughput rate-limiting counters. ([Source Code](https://github.com))
* [KeyDB](https://keydb.dev) - High-performance multithreaded fork of Redis designed for low-latency distributed caching and rate-limiting workloads. ([Source Code](https://github.com))

### WAFs, Bot Mitigation & Network-Layer Traffic Shaping / DDoS Defense

* [CrowdSec](https://crowdsec.net) - Collaborative, open-source behavioral IPS and WAF engine that detects and blocks HTTP floods, credential stuffing, and aggressive API scraping. ([Source Code](https://github.com))
* [BunkerWeb](https://bunkerweb.io) - Next-generation open-source WAF and reverse proxy built on NGINX featuring automated rate limiting, bad-behavior banning, and antibot challenges. ([Source Code](https://github.com))
* [Coraza WAF](https://coraza.io) - Enterprise-grade open-source Web Application Firewall written in Go supporting custom rate-limiting and anomaly-scoring rules. ([Source Code](https://github.com))
* [Cilium (eBPF / XDP Bandwidth Manager)](https://cilium.io) - eBPF-based Kubernetes networking stack offering kernel-level XDP packet dropping, pod egress rate limiting, and EDT (Earliest Departure Time) traffic shaping. ([Source Code](https://github.com))
* [Fail2Ban](https://fail2ban.org) - Classic open-source intrusion prevention framework that scans server logs for excessive request rates and updates firewall rules dynamically. ([Source Code](https://github.com))

### Language-Specific Rate-Limiting Libraries & Middleware

* [Bucket4j (Java)](https://bucket4j.com) - Popular Java rate-limiting library based on the token-bucket algorithm supporting local, JCache, Hazelcast, and Redis distributed clusters. ([Source Code](https://github.com))
* [Resilience4j (Java)](https://readme.io) - Lightweight fault-tolerance library for Java providing RateLimiter, Bulkhead, and CircuitBreaker modules. ([Source Code](https://github.com))
* [golang.org/x/time/rate & go-redis/redis_rate (Go)](https://github.com) - Standard Go token-bucket limiter and Redis-backed GCRA distributed rate-limiting library.
* [express-rate-limit & rate-limiter-flexible (Node.js)](https://github.com) - High-performance Node.js rate-limiting middleware supporting Redis, Memcached, PostgreSQL, and in-memory stores.
* [SlowAPI & Limits (Python)](https://github.com) - Rate-limiting library for FastAPI and Starlette inspired by Flask-Limiter with Redis and Memcached backends.
* [Governor (Rust)](https://github.com) - High-speed, lock-free rate-limiting library for Rust implementing the Generic Cell Rate Algorithm (GCRA).

---

## SaaS / Hosted Platforms

* [Cloudflare Rate Limiting & WAF](https://cloudflare.com) - Global Anycast edge rate limiting protecting websites and APIs against DDoS attacks, brute-force logins, and API abuse with sub-second rule propagation.
* [Kong Konnect](https://konghq.com) - Managed enterprise API gateway platform offering distributed rate limiting, consumer usage quotas, and AI token rate-limiting policies across multi-cloud clusters.
* [AWS WAF & AWS API Gateway Throttling](https://amazon.com) - Managed cloud web application firewall and API gateway providing rate-based rules, burst/steady-state throttling, and usage plan quotas.
* [Fastly Edge Rate Limiting](https://fastly.com) - Real-time edge rate-limiting and DDoS mitigation service executing at the network edge to block abusive traffic before it reaches origin servers.
* [Akamai App & API Protector](https://akamai.com) - Enterprise cloud WAAP and edge rate-limiting platform offering adaptive rate controls, bot management, and volumetric DDoS protection.
* [Imperva Cloud WAF & API Security (Thales)](https://imperva.com) - Cloud edge security suite delivering granular API rate limiting, automated bot mitigation, and DDoS defense.
* [Upstash Ratelimit](https://upstash.com) - Serverless, low-latency rate-limiting SDK and global Redis service engineered for Cloudflare Workers, Vercel Edge Functions, and Next.js.
