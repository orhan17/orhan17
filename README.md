<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Orhan Ahmadov, Senior Backend Engineer: Go, PHP, LLM in production" src="assets/header-light.svg" width="100%">
</picture>

<br>

<p align="center">
  <a href="https://t.me/ahmedovorxan"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ahmedovorxan"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="#open-source-24-packages-for-laravel-go"><img alt="Laravel Go 24 packages" src="https://img.shields.io/badge/Laravel%20Go-24%20packages-00ADD8?style=for-the-badge&logo=go&logoColor=white"></a>
  <a href="https://t.me/ahmedovorxan"><img alt="Open to remote roles" src="https://img.shields.io/badge/Open%20to-remote%20roles-2DA44E?style=for-the-badge"></a>
</p>

I build high-load services and distributed systems in **Go and PHP**, with LLM features in production. 7+ years in. I care about correctness, resilience, and code that's easy to reason about.

**AI-first:** I build with Claude Code every day. Agents connected to Linear, GitHub and Telegram handle task decomposition and pull-request review, while I keep code review and the production release gate.

---

### Highlights

- Moved a legacy PHP monolith to Go microservices: 2,000 RPS at p95 under 50 ms, async communication over NATS (~1M messages/day).
- Own the backend of a multi-market marketplace on Laravel Octane and PostgreSQL with ~20M product variants: Redis caching keeps p95 around 150 ms, heavy queries got 60% faster after index and partitioning work.
- LLMs in production: RAG on pgvector, semantic search, AI agents with function calling, SSE streaming, JSON-schema output validation with retries. LLM spend cut by ~40%.
- Built a booking microservice from scratch on DDD and Ports & Adapters: every tour operator is a pluggable adapter, and a reconciliation step checks price and availability before each confirmation.

---

### Open source: 24 packages for Laravel Go

I port popular Laravel packages to [Laravel Go](https://laravel.com/go), the Go version of the framework that came out in December 2026, and maintain them. Every package has tests with the race detector in CI, a weekly check against the newest framework release, and an honest list of its differences from the PHP original.

<table>
<tr>
<td width="33%" valign="top">

### [Idempotency](https://github.com/orhan17/laravel-idempotency-go)

[![CI](https://github.com/orhan17/laravel-idempotency-go/actions/workflows/ci.yml/badge.svg)](https://github.com/orhan17/laravel-idempotency-go/actions/workflows/ci.yml) [![Go Reference](https://pkg.go.dev/badge/github.com/orhan17/laravel-idempotency-go.svg)](https://pkg.go.dev/github.com/orhan17/laravel-idempotency-go)

A retried payment gets the first response, and the handler doesn't run again. The lock is renewed while the handler runs, and it gets time to finish when its client disconnects. Setups that would break the protection are refused with an explanation.

</td>
<td width="33%" valign="top">

### [Tenancy](https://github.com/orhan17/laravel-tenancy-go)

[![CI](https://github.com/orhan17/laravel-tenancy-go/actions/workflows/ci.yml/badge.svg)](https://github.com/orhan17/laravel-tenancy-go/actions/workflows/ci.yml) [![Go Reference](https://pkg.go.dev/badge/github.com/orhan17/laravel-tenancy-go.svg)](https://pkg.go.dev/github.com/orhan17/laravel-tenancy-go)

A database, a PostgreSQL schema or shared tables for each tenant. The tenant travels in the context, and queries, cache keys, queued jobs and log lines follow it.

</td>
<td width="33%" valign="top">

### [RabbitMQ](https://github.com/orhan17/laravel-rabbitmq-go)

[![CI](https://github.com/orhan17/laravel-rabbitmq-go/actions/workflows/ci.yml/badge.svg)](https://github.com/orhan17/laravel-rabbitmq-go/actions/workflows/ci.yml) [![Go Reference](https://pkg.go.dev/badge/github.com/orhan17/laravel-rabbitmq-go.svg)](https://pkg.go.dev/github.com/orhan17/laravel-rabbitmq-go)

A dispatch returns once the broker has confirmed the job. Delayed jobs and retries work without a plugin. It passes the framework's own driver tests on RabbitMQ 3.13 and 4.

</td>
</tr>
</table>

<details>
<summary><b>The other 21 packages</b></summary>

| Area | Packages |
|---|---|
| Authentication | [sanctum](https://github.com/orhan17/laravel-sanctum-go) (tokens a PHP application accepts too), [google2fa](https://github.com/orhan17/laravel-google2fa-go), [impersonate](https://github.com/orhan17/laravel-impersonate-go) |
| Models and data | [auditing](https://github.com/orhan17/laravel-auditing-go), [model-states](https://github.com/orhan17/laravel-model-states-go), [sortable](https://github.com/orhan17/laravel-sortable-go), [parental](https://github.com/orhan17/laravel-parental-go), [trend](https://github.com/orhan17/laravel-trend-go), [datatables](https://github.com/orhan17/laravel-datatables-go) |
| Notifications and bots | [telegram](https://github.com/orhan17/laravel-telegram-go), [telegram-bot](https://github.com/orhan17/laravel-telegram-bot-go), [webpush](https://github.com/orhan17/laravel-webpush-go), [firebase](https://github.com/orhan17/laravel-firebase-go) |
| Files and integrations | [fast-excel](https://github.com/orhan17/laravel-fast-excel-go), [google-sheets](https://github.com/orhan17/laravel-google-sheets-go), [imap](https://github.com/orhan17/laravel-imap-go), [prism](https://github.com/orhan17/laravel-prism-go) (LLM providers) |
| Development and requests | [query-detector](https://github.com/orhan17/laravel-query-detector-go) (finds N+1 queries), [log-viewer](https://github.com/orhan17/laravel-log-viewer-go), [phone](https://github.com/orhan17/laravel-phone-go), [agent](https://github.com/orhan17/laravel-agent-go) |

</details>

They are listed in Tighten's [package port tracker](https://package-port.laravel.cloud). Pull requests are welcome.

---

### Stack

<p>
<img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white"> <img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white"> <img alt="Laravel" src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white"> <img alt="Symfony" src="https://img.shields.io/badge/Symfony-000000?style=for-the-badge&logo=symfony&logoColor=white"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<br>
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img alt="Redis" src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white"> <img alt="ClickHouse" src="https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black"> <img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white">
<br>
<img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"> <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white"> <img alt="NATS" src="https://img.shields.io/badge/NATS-27AAE1?style=for-the-badge&logo=natsdotio&logoColor=white"> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"> <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white">
</p>

<details>
<summary><b>The full list</b></summary>

- **Languages** - Go, PHP (5.x-8.x), TypeScript, Node.js, Python, SQL, Swift
- **Go** - goroutines and channels, errgroup, context, Gorilla Mux / WebSocket, Fiber, GORM, Testify
- **PHP** - Laravel (incl. Octane, Horizon, Sanctum, Livewire, Filament), Symfony, Yii2, Zend, Spiral, Hyperf
- **AI/LLM** - RAG pipelines, pgvector, OpenAI and Claude APIs, embeddings, function calling / tool use, SSE streaming, JSON-schema output validation, Claude Code
- **Architecture** - Microservices, DDD, CQRS, Ports & Adapters (Hexagonal) · REST, gRPC, WebSockets
- **Data** - PostgreSQL, MySQL, Redis, MongoDB, Cassandra, ClickHouse, Elasticsearch · EXPLAIN ANALYZE, index tuning, partitioning
- **Messaging** - Apache Kafka, RabbitMQ, NATS
- **Infra** - Docker, Kubernetes, Nginx, Traefik, RoadRunner, Swoole, Ansible, AWS (S3, SQS, IAM), Linux
- **CI/CD and quality** - GitLab CI/CD, GitHub Actions, Jenkins · PHPUnit, Codeception, Infection, PHPStan, Psalm, Rector, Deptrac
- **Monitoring** - Prometheus, Grafana

</details>

---

### Featured projects (Go)

**[booking](https://github.com/orhan17/booking)** - Booking aggregator on a Ports & Adapters (Hexagonal) architecture. Each tour operator is a pluggable adapter; requests fan out concurrently with per-operator timeouts and graceful degradation, so one slow operator never breaks the response.

**[rag-service](https://github.com/orhan17/rag-service)** - RAG microservice: ingest → chunk → embed → pgvector semantic search, with a Redis embedding cache and streaming answers over SSE. Every external service (OpenAI, pgvector, Redis) sits behind a port.

**[seo-crawler](https://github.com/orhan17/seo-crawler)** - Concurrent SEO crawler and hreflang checker. Bounded worker-pool crawl with pluggable checkers for canonical tags, hreflang reciprocity, broken links and meta issues across multilingual sites.

**[currency-notification](https://github.com/orhan17/currency-notification)** - FX rate alert daemon. Polls exchange rates on a quota-aware schedule, evaluates threshold and change rules with cooldown, and pushes Telegram alerts. Rate providers are swappable behind a port.

**[translate-checker](https://github.com/orhan17/translate-checker)** - CLI that audits Laravel translation files across locales: missing, empty and orphan keys, placeholder mismatches, untranslated strings. CI-friendly exit codes block broken merges.

---

### Laravel / PHP

**[insider](https://github.com/orhan17/insider)** - Bulk message sending service on Laravel: Redis queue with rate limiting (2 messages per 5 seconds), webhook delivery, status tracking and a Redis cache of sent messages. Repository pattern and service layer, 27 unit and feature tests, Psalm, PHP-CS-Fixer and Deptrac.

**[iaai-tracker-api](https://github.com/orhan17/iaai-tracker-api)** + **[iaai-tracker-ext](https://github.com/orhan17/iaai-tracker-ext)** - Dealer and auction-account tracker. Laravel 13 API and Livewire admin panel with Sanctum auth and a layered architecture behind interfaces, plus a Chrome (Manifest V3) extension that streams view and bid events in batches with retries, exponential backoff and an offline queue.

**[cityads](https://github.com/orhan17/cityads)** / **[go-cityads](https://github.com/orhan17/go-cityads)** - The same offers service built twice, in Symfony and in Go: syncs offers from the CityAds API into MySQL and serves them as JSON by GEO. The Go version ships with Prometheus and Grafana.

---

### Other

**[elixir-liveview](https://github.com/orhan17/elixir-liveview)** - Realtime retro board on Phoenix LiveView: cards, votes, drag-and-drop and presence stay in sync across every open tab. A learning project with a contract: PLAN.md sets the rules, LEARNING_LOG.md records every mistake the AI made along the way.

---

### Side projects (Swift, macOS)

**[NordvaMacEdge](https://github.com/orhan17/NordvaMacEdge)** - Turns the edges of a MacBook trackpad into volume and brightness sliders, with corner double-taps and a Command+Tab app switcher on the bottom edge.

**[NordvaNotch](https://github.com/orhan17/NordvaNotch)** - Dynamic Island for the MacBook notch: shows when Claude Code sessions finish or need you.

**[NordvaDeskLamp](https://github.com/orhan17/NordvaDeskLamp)** - Controls a Xiaomi desk lamp from the Mac menu bar over the local miIO protocol, without the Xiaomi Home app.

---

*Hiring for a Go or PHP backend role, or want to talk architecture? Message me on [Telegram](https://t.me/ahmedovorxan) or [LinkedIn](https://www.linkedin.com/in/ahmedovorxan).*
