# Selected Work — Rizali Ahmad Nugraha

Senior Software Engineer · Technical Project Manager · AI Infrastructure Specialist
Tangerang Selatan, Indonesia · [rizaliahmd@gmail.com](mailto:rizaliahmd@gmail.com) · [github.com/nolpersen](https://github.com/nolpersen)

Nine products and platforms I designed and built over the past years, from enterprise object storage
to AI-assisted security tooling. Most are self-hosted, on-premise systems for Indonesian government
institutions, state-owned enterprises, and corporate clients. Source repositories are private; happy
to walk through any of them in detail.

---

### Inodix S3
Enterprise S3-compatible object storage, written from scratch and shipped as a single binary. Erasure
coding, a multi-group Raft metastore, IAM, KMS, lifecycle, replication, tiering, and cluster DNS, with
an embedded web console. Extends into a hardened OS appliance for storage nodes and a licensing portal.

`Go` `Raft` `gRPC` `React` `TypeScript` `PostgreSQL`

### Chongqing Hotpot Platform
Restaurant operations and ordering ecosystem running in production across 13 branches: multi-branch
orders, guestbook, and WhatsApp integration, with AI-assisted customer service and sales analytics.
Six Flutter apps cover POS, waiter, kitchen, guest, customer, and store-audit roles.

`PHP` `Laravel` `Dart` `Flutter` `TypeScript` `Next.js` `React` `Fastify` `MySQL`

### AegisFlow AI
Tri-mode AI penetration-testing agent — black-box, grey-box, and white-box — that reverse-engineers a
target CRM and is scored against ground truth inside an isolated, zero-data-exfiltration sandbox.
Built as a proof of concept for Telkomsel; 23 seeded vulnerabilities, 212 passing tests.

`Python` `FastAPI` `React` `TypeScript` `PostgreSQL` `Redis`

### Gorilla Gateway
Self-hosted, multi-tenant API management control plane on top of Kong OSS. Reduces gateway operations
to a simple API → Plan → Subscriber model, with RBAC, SSO, audit trails, and air-gapped deployment.

`TypeScript` `Hono` `Vue 3` `Kong OSS`

### Nusabyte Pod
Single-container platform for operating Docker, Compose, and Kubernetes across many hosts:
event-driven container state, live logs and terminals, Helm, namespace RBAC, and a CI/CD delivery
dashboard. Fully functional without an internet connection.

`TypeScript` `Hono` `Vue 3` `Docker API` `Kubernetes` `Helm`

### Nusabyte APM
Self-hosted application performance monitoring dashboard that reads APM data directly from
Elasticsearch, serving as a replacement for Kibana's APM UI without modifying the Elastic Stack.

`Go` `TypeScript` `Vue 3` `Elasticsearch 9` `SQLite`

### AKSARA ECM
On-premise, RAG-powered enterprise content management platform for Indonesian government and
state-owned enterprises, built for SPBE compliance as a local alternative to Alfresco and OpenText.

`Go` `Vue 3` `TypeScript` `PostgreSQL`

### Xenode
Lightweight server control panel and Plesk/cPanel alternative: Git or upload deploys, multi-version
PHP and runtimes, free SSL, MariaDB/PostgreSQL, S3 backup, and multi-server clustering — all shipped
as one binary with an embedded web UI.

`Go` `React` `TypeScript` `MariaDB` `PostgreSQL`

### LawCodex
On-premise practice management for Indonesian law firms: conflict check, matter and timesheet
tracking, hourly/fixed/retainer/capped billing with split invoicing and PPN/PPh 23, trust deposits,
and financial reporting.

`Go` `TypeScript` `Vue 3` `Pinia` `PostgreSQL`

---

**Also working with:** Python, Go, PHP, TypeScript, Dart, React Native, GraphQL, Redis, penetration
testing and OSINT, AWS and GCP, Kubernetes, and CI/CD with GitHub Actions.

Full CV available on request.
