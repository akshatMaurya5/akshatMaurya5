# Hi, I'm Akshat Maurya

**Backend & Distributed Systems Engineer @ Visa** · Bengaluru, India

I'm a Software Engineer with 2.5 years of experience specializing in high-throughput distributed systems, low-latency JVM/Go infrastructure, and production agentic AI. At **Visa (Platform & Core Engineering - PACE)**, I build mission-critical notification and retry platforms handling **~6B notifications/month at 5,300+ peak TPS**, where `RPO ~0` durability, sub-60s cross-datacenter failover, and zero load-shedding drops are hard constraints.

Alongside core distributed infrastructure in **Java** and **Go**, I architect closed-loop **MCP-driven incident-response agents**, zero-code **ByteBuddy** bytecode profilers, and off-heap **Chronicle Queue** telemetry pipelines.

---

## Core Impact at a Glance

| Domain | System | Scale & Outcome |
|---|---|---|
| **High-Throughput Messaging** | Unified Notification Platform & Cross-DC Kafka DR | **~6B notifications/month** · **5,300+ peak TPS** · **<60s** active-active failover (`RPO ~0`) across 2 DCs |
| **Reactive Retry Compute** | PLCS WebFlux/R2DBC + 48-Slot Kafka Timing Wheel | **~575M retry deliveries/month** · **~2.2M retry events/hour** isolated · **0 drops** at peak |
| **Agentic AIOps** | Sentinel AI Closed-Loop Agent (33 skills, 66 components) | **~450 runs/week** across **14 services** · **~99.5%** automated without escalation · **~1,100 MCP calls/day** |
| **Runtime Observability** | Zero-Code ByteBuddy Profiler + Chronicle Queue + MCP | **~10x write throughput** (~1M vs. ~100K events/sec) · **~50% smaller storage** |
| **Platform Reliability** | API Audit Trail & PACE K8s Leader-Election Health Lib | **100% traffic @ 300 TPS** (`<2 ms` overhead) · **~30x fewer redundant probes** across **40+ microservices** |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Languages** | Java, Go, Python, C++, TypeScript, JavaScript, SQL, Solidity |
| **Backend & Reactive** | Spring Boot, Spring WebFlux, Project Reactor, R2DBC, Node.js, Express.js, REST, Microservices |
| **Distributed Systems** | Apache Kafka, Hazelcast (Distributed Locking), Leader Election, Timing-Wheel Retries, Circuit Breakers |
| **Data & Observability** | ClickHouse, OpenSearch, OpenHFT Chronicle Queue, ByteBuddy, MySQL, PostgreSQL, Oracle, MongoDB, AWS S3 |
| **AI & Agentic Systems** | Model Context Protocol (MCP), JSON-RPC, LLM Agents, Claude API, OpenAI API, Human-in-the-Loop (HITL) |
| **Cloud & Infrastructure** | Kubernetes, Docker, Terraform, Jenkins, CI/CD, Linux, Firebase Cloud Messaging, Google BigQuery |

---

## Work Experience

### Software Engineer (Platform & Core Engineering - PACE) · Visa Inc.
**Jul 2025 - Present · Bengaluru, India**

- **Unified Notification Platform & Cross-DC Kafka DR:** Scaled webhook, email, and SMS dispatch for **~6B notifications/month** at **5,300+ peak TPS** across **2 active-active datacenters**, isolating **~2.2M retry events/hour** to achieve **<60s failover (`RPO ~0`)** with circuit breakers and dynamic backpressure.
- **PLCS Reactive Compute & Calendar Retry:** Built a Spring WebFlux / R2DBC engine with a **48-slot Kafka timing wheel** for 24-48h delayed retries without native broker scheduling, powering **~575M retry deliveries/month** with **3-layer Hazelcast locking** and **0 load-shedding drops** at peak.
- **Sentinel AI Incident-Response Agent:** Architected a closed-loop YAML agent (**33 skills, 66 components**) monitoring **14 platform services** at **~450 runs/week** (**~99.5%** completing without human escalation), running **~1,100 MCP calls/day** over ClickHouse for RCA, non-prod K8s/Jenkins self-healing, and HITL-reviewed PRs.
- **ByteBuddy JVM Profiler & MCP Server:** Engineered a zero-code ByteBuddy agent streaming method, thread, and memory telemetry over MCP to React, replacing InfluxDB with off-heap **Chronicle Queue** (**~10x throughput** at ~1M events/sec, **~50% smaller storage**).
- **API Audit Trail & PACE Health Library:** Built async encrypted S3 + OpenSearch audit capture covering **100% traffic at 300 TPS** (`<2 ms` added latency, disk fallback on Kafka outage), and shipped a CloudView K8s leader-election health library across **40+ microservices** (**~30x** probe reduction).

### Software Engineer (Backend & Platform) · Storefox AI
**Aug 2024 - Jun 2025 · Remote**

- **Distributed FCM Notification Service:** Implemented a high-throughput push notification service in **Go** backed by partitioned **Apache Kafka** streams, serving **50,000+ users** with sub-second latency.
- **Tenant Audit Trail & Analytics:** Built a tenant-isolated activity audit trail (**+15% tenant engagement**) and instrumented **PostHog** product analytics across **10+ KPIs** (**~20% faster onboarding**).

### Blockchain Research & Developer Intern · Samaritan AI
**Jan 2024 - May 2024 · Remote**

- **Uniswap Analytics & DeFi Indexing:** Sped up Google BigQuery retrieval by **40%** across **1M+ Uniswap swap transactions** via SQL rewriting and date partitioning, cut DeFi P&L processing time by **15%**, and accelerated on-chain queries by **25%** using custom **The Graph** GraphQL subgraphs.

### Full Stack MERN Developer · Excellence Technologies
**May 2023 - Jul 2023**

- Built REST APIs, streaming data pipelines, and full-stack modules using **React, Node.js, Express.js, and MongoDB**.

---

## Selected Projects

- **[NAV-IC: Real-Time Geospatial Asset Tracker (ISRO-Funded)](https://github.com/akshatMaurya5/Nav-IC)**
  Real-time IoT tracking platform monitoring **20,000+ deployed devices** with Linux control server daemons, Leaflet, and ISRO Bhuvan APIs (`React · Node.js · Express.js · MongoDB · Leaflet · Linux`).
- **Job Application Analytics Tracker**
  Full-stack job application dashboard with interactive charts and status tracking for **100+ applications** (`React · Node.js · MongoDB · Chart.js`).

---

## Competitive Programming & Education

- **LeetCode Knight:** Peak rating **1980+** (Top ~5% globally), **1,600+ problems solved** ([leetcode.com/u/tirederit_5](https://leetcode.com/u/tirederit_5))
- **Codeforces Specialist:** Peak rating **1500+**, **3,600+ DSA problems solved** overall ([codeforces.com/profile/alchemist_5](https://codeforces.com/profile/alchemist_5))
- **Education:** B.Tech in Electronics & Communication Engineering · **Dr. B.R. Ambedkar National Institute of Technology, Jalandhar** (2020 - 2024)

---

## Connect

- **Email:** [mauryaakshat5@gmail.com](mailto:mauryaakshat5@gmail.com)
- **LinkedIn:** [linkedin.com/in/akshatMaurya5](https://www.linkedin.com/in/akshatMaurya5)
- **GitHub:** [github.com/akshatMaurya5](https://github.com/akshatMaurya5)
