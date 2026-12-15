# Rizali Ahmad Nugraha

Senior Software Engineer · Technical Project Manager · AI Infrastructure Specialist
South Tangerang, Indonesia · [rizaliahmd@gmail.com](mailto:rizaliahmd@gmail.com) · [github.com/nolpersen](https://github.com/nolpersen)

Systems I designed, built, and still operate — enterprise ERP, object storage, national customs and
rail-logistics platforms, API management, and AI-driven security tooling. Most are self-hosted,
on-premise systems for Indonesian government institutions, state-owned enterprises, and corporate
clients. Source repositories are private; happy to walk through any of them in detail.

Hands-on core: **PHP, Laravel, SQL** and system design. Across other stacks I deliver production
software through **AI-assisted workflows** against coding standards I wrote, owning the
architecture, code review, security, and operations myself.

---

## Products & Projects

### ERP Muhafiz
Internal ERP running in production for a three-company construction and contracting group: the full
sales-to-project lifecycle — proposals, projects with budgets, purchase orders, goods receipt,
termin invoicing with retention, journal entries, and per-project margin tracking. Multi-company
RBAC with audit logging and approval rules.

`TypeScript` `NestJS` `Prisma` `PostgreSQL` `React` `BullMQ` `Redis`

### Chongqing Hotpot Platform
Restaurant operations and ordering ecosystem running across 13 branches: multi-branch orders,
guestbook and WhatsApp integration, with AI-assisted customer service and sales analytics. Six
Flutter apps cover POS, waiter, kitchen, guest, customer, and store-audit roles.

`PHP` `Laravel` `Dart` `Flutter` `TypeScript` `Next.js` `React` `Fastify` `MySQL`

### Inodix S3
Enterprise S3-compatible object storage built from scratch and shipped as a single Go binary:
erasure coding, multi-group Raft metastore, IAM, KMS, lifecycle, replication, tiering, cluster DNS,
and an embedded React console. Extends into a hardened OS appliance for storage nodes and a
licensing and support portal.

`Go` `Raft` `gRPC` `React` `TypeScript` `PostgreSQL`

### KALOG Platform — PT Kereta Api Logistik
Modernisation of the COINS rail-container and terminal systems into 20+ Java / Spring Boot services
on a shared PostgreSQL platform with Kafka event streaming and a React superapp. Built the User
Management module acting as the identity provider (RS256 JWT with JWKS, password policy, session
limits, security logs), plus the Depo and SMART Terminal modules.

`Java` `Spring Boot` `PostgreSQL` `Kafka` `React`

### CEISA — Directorate General of Customs and Excise
Maintained core Java / Spring Boot modules and ran code reviews on Indonesia's national customs and
excise system, alongside Redis Data Integration and DNS infrastructure for Bapenda DKI Jakarta.

`Java` `Spring Boot` `Redis` `DNS`

### AegisFlow AI
Tri-mode AI penetration-testing agent — black-box, grey-box, and white-box — that reverse-engineers
a target CRM and is scored against ground truth inside an isolated, zero-data-exfiltration sandbox.
Built as a proof of concept for Telkomsel; 23 seeded vulnerabilities, 212 passing tests.

`Python` `FastAPI` `React` `TypeScript` `PostgreSQL` `Redis`

### Gorilla Gateway
Self-hosted, multi-tenant API management control plane on top of Kong OSS. Reduces gateway
operations to a simple API → Plan → Subscriber model, with RBAC, SSO, audit trails, and air-gapped
deployment.

`TypeScript` `Hono` `Vue 3` `Kong OSS`

### Nusabyte Pod
Single-container platform for operating Docker, Compose, and Kubernetes across many hosts:
event-driven container state, live logs and terminals, Helm, namespace RBAC, and a CI/CD delivery
dashboard. Fully functional without an internet connection.

`TypeScript` `Hono` `Vue 3` `Docker API` `Kubernetes` `Helm`

### AKSARA ECM
On-premise, RAG-powered enterprise content management platform for Indonesian government and
state-owned enterprises, built for SPBE compliance as a local alternative to Alfresco and OpenText.

`Go` `Vue 3` `TypeScript` `PostgreSQL`

### Xenode
Lightweight server control panel and Plesk/cPanel alternative: Git or upload deploys, multi-version
PHP and runtimes, free SSL, MariaDB/PostgreSQL, S3 backup, and multi-server clustering — all shipped
as one Go binary with an embedded web UI.

`Go` `React` `TypeScript` `MariaDB` `PostgreSQL`

---

**Also built:** Nusabyte APM (self-hosted APM over Elasticsearch, Go + Vue 3), LawCodex (on-premise
practice management for Indonesian law firms, Go + Vue 3), TamanSatwa ERP (retail POS and inventory,
Hono + Vue 3), ZeroNTFS (macOS NTFS driver on FSKit, Swift).

**Also working with:** Python, Go, PHP, TypeScript, Dart, Java, React Native, GraphQL, Redis,
penetration testing and OSINT, AWS and GCP, Kubernetes, and CI/CD with GitHub Actions.

Full CV available on request.
