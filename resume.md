# Terence Kearns
**Solutions Architect — Systems Integration & Production AI Rollout**

Melbourne, VIC, Australia | terence@ndx.au | https://resume.terencekearns.com | https://ndx.au | https://github.com/tezza1971/resume

## Summary

Solutions Architect and NDX Pty Ltd co-founder specialising in systems integration, deterministic workflow orchestration, and controlled production AI rollout. Designs and ships software that connects APIs, legacy systems, and operational data stores into version-controlled, auditable automation. Architects **NDX Sentinel**, its agentic integration with **Hermes**, and the **NDX-IP** zero-trust mesh so organisations can adopt AI agents and distributed integrations without surrendering execution control, permissions, or network boundaries.

## Core Capabilities

- **Systems Integration & Orchestration:** Connecting third-party APIs, webhooks, scheduled jobs, event buses, and legacy systems through repeatable, Git-managed workflows and scoped operational data stores.
- **Controlled Production AI Rollout ("Yin-Yang" Architecture):** Pairing probabilistic AI agents (Hermes) with a deterministic server-side execution harness (NDX Sentinel) so agents codify repeatable tasks and ad-hoc data stores under explicit capability limits, idempotent receipts, and full audit trails.
- **Zero-Trust Distributed Networking & Data Connectivity:** Designing sovereign overlay networks and secure database transport layers with cryptographic device identity, live access revocation, and cross-platform portability across Linux and BSD.
- **Infrastructure & Delivery Automation:** Building repeatable multi-cloud and on-premise environments using Terraform, Proxmox, Linux, OpenBSD, Docker, Kubernetes, AWS, Cloudflare Workers, and automated secrets management.

## Experience

### Co-Founder — Solutions Architecture & Engineering
**NDX Pty Ltd** | Melbourne, VIC | October 2023 – Present

- **Integration & Orchestration Platform (NDX Sentinel):** Architected and directed development of NDX Sentinel, a Git-native Go orchestration harness executing modular Lua and YAML workflows across HTTP/API connectors, webhooks, cron schedules, and event triggers.
- **Operational Data Stores & Deployment Controls:** Built per-workflow SQLite and PostgreSQL data stores, an encrypted secrets vault, immutable Git-pinned deployments, and a Model Context Protocol (MCP) server so integrations stay inspectable and reproducible.
- **Production AI Rollout (Hermes + NDX Sentinel):** Designed a "Yin-Yang" rollout architecture pairing Hermes AI agents with NDX Sentinel—separating agent reasoning from deterministic server-side execution—and delivered the native Python plugin so agents capture ad-hoc tasks as version-controlled workflows and scoped data stores with narrowed permissions and idempotent operation receipts.
- **Zero-Trust Mesh Networking (NDX-IP):** Architected NDX-IP, an open-source (Apache-2.0) pure-Go userspace WireGuard overlay providing customer-owned cryptographic identity, hybrid post-quantum TLS 1.3, replicated directory consensus, NAT relay failover, and sub-second live access revocation across Linux, OpenBSD, FreeBSD, and macOS without root privileges or kernel drivers.
- **Secure Database Connectivity (`ndx-pg`):** Built a byte-transparent PostgreSQL proxy and native Go `pgx/v5` overlay dialer on NDX-IP that enforces per-service capability grants and terminates active database sessions immediately on revocation.
- **Multi-Cloud & Self-Hosted Infrastructure:** Designed and operated reproducible environments spanning Terraform-managed Proxmox hosts (Linux and OpenBSD), Caddy HTTPS ingress, Docker, self-hosted Kubernetes, AWS, Cloudflare Workers, and 1Password service-account secret workflows, alongside web applications such as Work Hours Online (Deno Fresh).

### Independent Creative Practice
**Self-Employed** | 2007 – 2023

- Operated an independent commercial photography and videography practice, managing end-to-end client delivery, production workflows, and technical operations.

### Software Analyst
**University of Canberra** | Canberra, ACT | 2002 – 2007

- Architected and built the campus-wide Lecture Streaming System (2003), integrating automated lecture-hall capture, encoding, a lecturer web UI, enrolment-aware student portal views, and university data-warehouse feeds.
- Engineered a central C#/.NET orchestration service coordinating seven on-premise capture hosts (28 video capture cards) running automated Windows Media Encoder state machines and scheduled archival jobs.
- Built the university Policy database, a custom document management application on an XML/XSLT stack (XAO PHP), and delivered XML-based system integrations across university departments.

### Australian Army Webmaster (DoD Contractor)
**Department of Defence — Defence Publishing Systems (DPS)** | Canberra, ACT | 1998 – 2002

- Built and managed the main Australian Army website while coordinating distributed unit sites and technical stakeholders across Defence.
- Oversaw delivery of Defence's first corporate CMS (ASP.NET) with an external engineering studio and maintained ongoing web publishing operations in an SGML/XML environment.

### Webmaster / IT (Concurrent with DoD Contract)
**Australian Electrical and Electronics Manufacturers Association (AEEMA)** | Canberra, ACT | 1998 – 2002

- Built a custom database-driven website and content management system in ColdFusion prior to mainstream off-the-shelf CMS adoption.

## Selected Open-Source & Technical Architecture

- **NDX Sentinel** ([docs.ndx-sentinel.com](https://docs.ndx-sentinel.com)) — Git-native Go orchestration harness for deterministic integrations, ad-hoc operational data stores, MCP tooling, and distributed mesh operations.
- **NDX-IP** ([github.com/ndx-au/ndx-ip](https://github.com/ndx-au/ndx-ip)) — Apache-2.0 pure-Go zero-trust overlay network with userspace WireGuard, replicated directory state, NAT relay failover, and privilege-separated Unix socket brokering for non-Go runtimes and AI agents.
- **ndx-pg** ([github.com/ndx-au/ndx-pg](https://github.com/ndx-au/ndx-pg)) — Apache-2.0 PostgreSQL-over-NDX-IP proxy and `pgx/v5` dialer preserving full wire protocol transparency (prepared statements, query cancellation, streaming replication) with live revocation teardown.
- **XAO PHP** ([xao-php.sourceforge.net](https://xao-php.sourceforge.net/ctrl.php@op=home.html)) — Open-source XML/XSLT application framework originally built for institutional document and web systems, including the University of Canberra Policy database.

## Technical Skills

- **Systems Integration & Orchestration:** NDX Sentinel, HTTP/REST APIs, webhooks, event-driven & scheduled workflows, custom connectors, legacy system integration, XML/XSLT, YAML
- **AI Rollout & Agent Engineering:** Hermes, Model Context Protocol (MCP), deterministic execution harnesses, capability-scoped tool design, idempotent workflows, multi-agent engineering orchestration
- **Languages:** Go, Lua, Python, JavaScript/TypeScript, PHP, C#/.NET, SQL, HTML/CSS
- **Data & Storage:** PostgreSQL, SQLite, operational data stores, schema design, database proxying and integration
- **Security & Networking:** NDX-IP, zero-trust overlay networking, WireGuard, mutual TLS, cryptographic identity & live revocation, encrypted vaults, 1Password CLI automation
- **Infrastructure & Platforms:** Linux, OpenBSD, FreeBSD, Terraform, Proxmox, Docker, Kubernetes, AWS, Cloudflare Workers, Caddy, Tailscale, Git/GitHub CI

## Education & Certifications

- **Bachelor of Industrial Design** — University of Canberra | 1992 – 1997
- **ITIL Foundation Certificate in IT Service Management** — Completed while at University of Canberra
