# Brag Document — Daniel Gorgonha (2017–2025)

**Purpose:** Document all achievements, learnings, impact and experiences through Dec 2025. For 2026 see [brag-2026.md](brag-2026.md).
- Interview preparation
- Resume updates
- Self-awareness and progress assessment
- LinkedIn posts
- Promotion and salary review conversations

**Created:** 12 Feb 2026  
**Scope:** Career through Dec 2025

---

## Career timeline

### 2017–2019: JDrel Sistemas — Support Technician
- **Period:** 2017–2019 (2 years)
- **Location:** Cuiabá, MT, Brazil
- **Role:** Support Technician

### 2019: JDrel Sistemas — Development Technician
- **Period:** 2019 (1 year)
- **Location:** Cuiabá, MT, Brazil
- **Role:** Development Technician

### 2020–2021: JDrel Sistemas — Analyst / Developer
- **Period:** 2020–2021 (1 year)
- **Location:** Cuiabá, MT, Brazil
- **Role:** Analyst / Developer

### 2021–2025: HOX.rs (Dynamox Partner) — Backend Developer
- **Period:** 2021–2025 (4 years)
- **Location:** Florianópolis, SC, Brazil
- **Role:** Backend Developer

### 2022–2023: UseCar Carsharing — Full-stack Developer
- **Period:** 2022–2023 (1 year, overlapping with HOX)
- **Location:** Florianópolis, SC, Brazil (Remote)
- **Role:** Full-stack Developer

### 2023–Present: TCS Industrial (Technologies & Creative Solutions) — Senior Software Engineer
- **Period:** 2023–Present (2+ years)
- **Location:** Florianópolis, SC, Brazil (Remote)
- **Role:** Senior Software Engineer

### 2024–Present: Deega Labs — Blockchain & Web3 Development Lab
- **Period:** 2024–Present (2 years)
- **Location:** Remote (Brazil)
- **Type:** Personal development lab (hackathons, open source, portfolio)

---

## Education & certifications

### Formal
| Degree | Institution | Period | Status |
|--------|-------------|--------|--------|
| **Postgraduate in Blockchain and Decentralized Solutions** | [Institution] | 2025–2026 | In progress |
| **Postgraduate in Database Systems** | UFMT (Federal University of Mato Grosso) | 2018–2019 | Completed |
| **BSc in Systems Analysis and Development** | UNOPAR | 2014–2016 | Completed |

### Blockchain (structured self-study + practice)
- **30 protocols studied** (2024–2026): Bitcoin, Ethereum, Solana, Stellar, Cardano, Algorand, Cosmos, Polkadot, Arbitrum, Optimism, zkSync, StarkNet, Aztec, Polygon, Avalanche, Monero, Zcash, Ripple, Tron, Hedera, Mina, Hathor, Cartesi, Lunes, Klever, Rayls, Hyperliquid, Espresso, Litecoin
- **8+ hackathons completed** (2024–2026): Solana Universities, Stellar Hacks (2x), Meridian Hack, NASA Space Apps, LatinHack Polkadot, Cronos x402, Scaffold Stellar
- **Frameworks:** Foundry, Hardhat, Anchor (Solana), Soroban (Stellar), Substrate (Polkadot)
- **11 blockchain projects** via Deega Labs (5 Stellar, 1 Solana, 1 Polkadot, 1 Cronos, 1 Rust open source)

### Technical books read
- DevOps Handbook (Kaizen, Blitz, Blameless Post-mortem)

### AI-assisted development skills
- **Blockchain Architect Skill** (2026) — Custom skill for Claude/Cursor based on 7-module course
  - 10 architectural questions framework
  - 14 test cases (evals)
  - Trade-offs analysis, red-flag detection, web search integration
  - 972 lines of structured knowledge (SKILL.md)
  - Installed in: Cursor + Claude.ai

---

## Professional experience (detailed)

## 1. TCS Industrial (2023–Present) — Senior Software Engineer

### Context
- Company: TCS Industrial (Technologies & Creative Solutions) — tech solutions for industry
- Clients: Gerdau, Ajinomoto, Indorama (steel, food, chemical)
- Team: Multi-squad (6–10 engineers per squad)
- Methodology: Agile/Scrum (2-week sprints, daily standups, retrospectives)

### Projects & achievements

#### 1.1. Gerdau MIXSTEEL — Legacy Modernization
**Period:** 2023–2024  
**Role:** Tech Lead / Architect  
**Tech stack:** C#, .NET Core, Angular, PostgreSQL, SQL Server  

**What I did:**
- Led migration of 3 modules from legacy (old C#) to .NET Core + Angular
- Applied Clean Code and Hexagonal Architecture to reduce technical debt
- Refactored ~15-year-old legacy code to be testable and maintainable
- Implemented unit tests (none existed before)
- Participated in code reviews and pair programming with the team

**Impact:**
- Reduced technical debt in 3 critical modules
- Improved maintainability (legacy code without tests → code with coverage)
- Shorter time to market for new features (modular architecture)

**Learnings:**
- Legacy code refactoring (~15 years)
- Hexagonal Architecture in practice (ports & adapters)
- Clean Code applied to enterprise systems
- Tech leadership (guiding team of 4–6 devs)

---

#### 1.2. Ajinomoto — Event-Driven System (0 to Production in 14 days)
**Period:** 2023  
**Role:** Full-stack Developer / Architect  
**Tech stack:** Node.js, TypeScript, Vue.js, PostgreSQL, Apache Kafka, WebSocket, Docker  

**What I did:**
- Built from zero in 14 days: Backend REST API + WebSocket + Kafka + Frontend
- Event-driven architecture with Apache Kafka for industrial sensor data ingestion
- Real-time dashboard with WebSocket for process monitoring
- Integration with Computer Vision API (external team) for product tracking
- Production deploy with Docker on client infrastructure

**Impact:**
- Solution won Ajinomoto innovation award
- TCS was hired as SaaS provider to expand the solution
- Architecture replicated for Indorama (another industrial client)

**Learnings:**
- MVP in 14 days (aggressive time-boxing, prioritization)
- Event-driven architecture with Kafka (producer/consumer, topics, partitions)
- WebSocket for real-time dashboards
- Computer Vision API integration
- Fast deploy in client environment (without mature CI/CD)

---

#### 1.3. Gerdau I2 Portal Services — Production Support
**Period:** 2023–Present  
**Role:** Senior Engineer (Production Support)  
**Tech stack:** Node.js, Angular, SQL Server  

**What I did:**
- Monthly feature releases (continuous evolution cycle)
- Incident resolution (P1/P2/P3 — 24/7 production)
- System stability improvements (identify and fix bottlenecks)
- Reduced incident resolution time (SLA metrics)

**Impact:**
- System stability maintained (uptime >99%)
- Incident resolution time reduced by ~30% (estimated metric)
- Monthly features delivered without downtime

**Learnings:**
- Production support (P1/P2/P3 incidents)
- SLA management
- Hotfix deployment (zero-downtime)
- Monitoring & alerting (catch issues before they become P1)

---

## 2. Deega Labs (2024–Present) — Blockchain & Web3 Development Lab

### Context
- Personal development lab focused on Web3 + AI + enterprise solutions
- Period: 2024–Present (2 years, ongoing)
- Main stack: Stellar/Soroban (Rust), Solana/Anchor (Rust), React, Next.js, TypeScript, Python

### Executive summary
- 8+ hackathons completed (2024–2026): Solana Universities, Stellar Hacks (2x), Meridian Hack, NASA Space Apps, LatinHack Polkadot, Cronos x402, Scaffold Stellar
- 11 projects developed with documented real metrics
- Main expertise: Stellar/Soroban (5 Rust smart contract projects)
- Professional portfolio webapp: Next.js 16 + React 19 (11 projects documented)

### Highlighted projects

#### 1. Aurora Scholar (Solana Universities Hackathon Fall 2025)
- Tech: React, Next.js, Solana (Anchor/Rust), OpenAI GPT-4, Arweave
- Impact: 50+ documents on-chain, 200+ verifications, 100% integrity preserved
- Learnings: Solana blockchain, Arweave permanent storage, XAI principles

#### 2. Risk Guardian (Stellar Hacks: KALE x Reflector 2024)
- Tech: React, Python, FastAPI, Stellar (Soroban/Rust), TensorFlow, Reflector Oracle
- Impact: 87% alert accuracy, <2s response time, 50+ portfolios protected
- Learnings: DeFi risk management, ML predictive analytics, Stellar/Soroban

#### 3. EventCoin (Meridian Hack 2025 — Copacabana Palace RJ)
- Tech: Next.js, Stellar (Soroban/Rust), Passkeys (WebAuthn)
- Impact: 40% fee reduction, 3–5s transactions, 0% fraud
- Learnings: Gasless transactions, Passkeys auth, Team lead (4 people)

#### 4. BalloonFly (Scaffold Stellar + Stellar Ideathon 2026)
- Tech: React, Stellar (Soroban/Rust), SHA-512, WebAssembly
- Impact: 100% transparency (Provably Fair), 20 FPS on-chain, 8 days development
- Learnings: Provably Fair gaming, real-time blockchain, GameFi

#### 5. Mão na Roda Protocol (Stellar Ideathon 2026)
- Tech: React, Stellar (Soroban/Rust)
- Impact: Potential 30M+ workers, 80% cost reduction, 100% transparency
- Learnings: Social impact blockchain, cooperative models on-chain

#### Other projects
- PolkaPay (LatinHack Polkadot 2024) — P2P DOT/PIX marketplace
- OrbiShield AI (NASA Space Apps 2025) — XAI for flood alerts
- Cronos Shield (Cronos x402 Paytech) — AI-powered security layer
- CS2 Demo Core (Open Source) — Rust library (10x performance vs Python)
- Deega Labs Webapp — Professional portfolio (Next.js 16)

### Consolidated tech stack
- Blockchain: Stellar/Soroban (5), Solana/Anchor (1), Polkadot/Substrate (1), Cronos/EVM (1)
- Smart contracts: Rust (Anchor, Soroban, Substrate), Solidity (Foundry, Hardhat)
- Frontend: React (8), Next.js (4), TypeScript (11 default), TailwindCSS
- Backend: Node.js (6), Python/FastAPI (3), Rust (3)
- AI/ML: OpenAI GPT-4, TensorFlow, XAI
- Databases: PostgreSQL (3), Prisma ORM
- Infra: Arweave, Vercel, Docker, Scaffold Stellar

### Consolidated metrics
- 8+ hackathons completed (networking, velocity, learning)
- 11 projects with real metrics (case studies: DoraHacks, GitHub, YouTube)
- 5 Stellar projects (contribution to Soroban/Rust ecosystem)
- Multi-blockchain (Stellar, Solana, Polkadot, Cronos)
- Full-stack Web3 (frontend + backend + smart contracts + AI)

### Main learnings
- Stellar/Soroban (Rust) — main expertise (5 projects)
- Solana/Anchor (Rust) — hackathon velocity
- Polkadot/Substrate (Rust) — parachain architecture
- Provably Fair gaming (SHA-512, cryptographic proofs)
- Gasless transactions + Passkeys/WebAuthn
- DeFi risk management + ML predictive analytics
- XAI (Explainable AI) + Knowledge-Based Systems
- Hackathon velocity (48h–2 weeks)
- Team lead in hackathons

**Full documentation:** See [deega-labs.md](deega-labs.md) (same folder).

---

## 3. HOX.rs (Dynamox Partner) (2021–2025) — Backend Developer

### Context
- Company: HOX.rs (Dynamox partner consultancy)
- Client: Dynamox (industrial asset monitoring startup)
- Team: Multi-squad (6–10 engineers, feature squads)
- Methodology: Full Scrum (sprints, daily, retro, planning, Kaizen, Blitz, Post-mortem)

### Projects & achievements

#### 3.1. Core Microservices (Asset Monitoring Platform)
**Period:** 2021–2025  
**Role:** Backend Developer  
**Tech stack:** Node.js, TypeScript, Python, PostgreSQL, MongoDB, Apache Kafka, GCP, Terraform, Docker, SonarCloud  

**What I did:**
- Developed and maintained **5+ core microservices** (asset monitoring, telemetry ingestion, analytics)
- Built **event-driven pipelines with Apache Kafka** for IoT sensor data ingestion
- Supported **high-throughput data ingestion** (thousands of sensors sending data per minute)
- Implemented **shared libraries** for Kafka messaging and logging (reduce duplication across services)
- **DevOps:** Deploy and orchestration on **GCP with Terraform** and **Docker**
- **Security:** Integration with **SonarCloud** for assessment and vulnerability remediation
- **Testing:** Implemented **unit tests** and **integration tests** (Jest)
- **Documentation:** Maintained technical docs and onboarding for new devs

**Impact:**
- **5+ microservices** in production (thousands of industrial devices)
- **High-throughput** supported (scalable Kafka pipeline)
- **Onboarding time** reduced (shared libraries + docs)
- **Code reliability** increased (tests + SonarCloud)
- **Security posture** improved (vulnerabilities remediated via SonarCloud)

---

#### 3.2. Kaizen, Blitz, Post-mortem (methodologies learned at Dynamox)
**Period:** 2021–2025  
**Source:** DevOps Handbook + practical application at Dynamox  

**What I learned and applied:**

##### Kaizen (continuous improvement)
- **Concept:** Incremental continuous improvement philosophy (Toyota origin)
- **At Dynamox:** Retrospectives focused on "small improvements" each sprint; identify friction (e.g. manual deploy → CI/CD); incremental code quality (lint rules, code review checklist); waste reduction (duplicated code → shared libraries)
- **Example:** Created shared Kafka messaging library (previously each service had duplicated code)

##### Blitz (improvement blitz)
- **Concept:** Sprint dedicated to tech debt or infrastructure improvements
- **At Dynamox:** Sprints for tech debt (e.g. refactor legacy module, improve test coverage); Hackdays (1–2 days to explore new tech or fix old issues); infrastructure improvements (e.g. migrate service to Kubernetes)
- **Example:** Took part in a 1-week Blitz to migrate 3 services to a new Node.js version

##### Blameless Post-mortem (incident analysis)
- **Concept:** Post-incident analysis without blaming people; focus on processes and systems
- **At Dynamox:** After P1/P2 incidents (downtime, data loss, performance degradation); Post-mortem meeting with team (30–60 min); structured doc: Timeline, Root Cause, Impact, Action Items; blameless culture (what failed in process/system, not who erred); action items to prevent recurrence (e.g. add alerting, monitoring, automatic rollback)
- **Example:** Participated in ~10 post-mortems (performance incidents, Kafka lag, database lock)

**Impact:**
- **Kaizen:** Reduced duplicated code (~20% less LOC in messaging services)
- **Blitz:** Critical migrations done without impact on features (tech debt managed)
- **Post-mortem:** Incident recurrence reduced (~30% fewer repeated P1/P2 after action items)

**Learnings:**
- DevOps culture (Kaizen, Blitz, Blameless Post-mortem)
- Continuous improvement mindset
- Incident management (P1/P2/P3)
- Root Cause Analysis (5 Whys, Fishbone)
- Blameless culture (focus on systems, not people)

---

#### 3.3. Tech stack & tools
**Technologies used at Dynamox:**
- **Backend:** Node.js, TypeScript, Python
- **Databases:** PostgreSQL, MongoDB
- **Event streaming:** Apache Kafka (producer, consumer, topics, partitions, lag monitoring)
- **Cloud:** GCP (Compute Engine, Cloud Storage, Cloud Functions)
- **IaC:** Terraform (infrastructure as code)
- **Containers:** Docker, Docker Compose
- **CI/CD:** GitHub Actions (build, test, deploy pipelines)
- **Security:** SonarCloud (SAST, vulnerability scanning, code quality)
- **Testing:** Jest (unit tests), Supertest (integration tests)
- **Methodology:** Full Scrum, Kaizen, Blitz, Post-mortem

---

## 4. UseCar Carsharing (2022–2023) — Full-stack Developer

### Context
- Company: UseCar (carsharing startup)
- Team: 4–6 engineers
- Methodology: Agile (daily standups, sprint planning)

### Projects & achievements

**What I did:**
- Developed **mobile features (Flutter)** for end users
- Built **admin dashboards (Vue.js)** for fleet and operations management
- Maintained and optimized **backend APIs** (JavaScript/TypeScript)
- Worked with **PostgreSQL** and **MongoDB** (data consistency)

**Impact:**
- **Mobile app** with new features (user-facing)
- **Admin dashboards** for operations (fleet management, monitoring)
- **Backend performance** improved (reduced response time)

**Learnings:**
- Flutter (Dart) — mobile development
- Vue.js — frontend framework (Vue 3, Vite, Pinia, Vuetify)
- Full-stack development (mobile + frontend + backend)
- Startup environment (fast-paced, MVP mindset)

---

## 5. JDrel Sistemas (2020–2021) — Analyst / Developer

### Context
- Company: JDrel Sistemas (business management software house)
- Team: Small (3–5 devs)
- Clients: Retail and distribution companies (Cuiabá, MT)

### Projects & achievements

#### 5.1. BPM platform migration (LECOM → KISSFLOW)
**Period:** 2020–2021  
**Role:** Developer / Migration Lead  

**What I did:**
- Led migration of **40+ business workflows** from LECOM (legacy BPM) to **KISSFLOW** (cloud-based low-code BPM)
- Analyzed business processes (flow mapping)
- Recreated workflows in KISSFLOW (low-code/no-code platform)
- Trained business users (business analysts)

**Impact:**
- **40+ workflows** migrated (reduced operational bottlenecks)
- **Operational efficiency** improved (cloud-based, faster)
- **Cost reduction** (KISSFLOW cheaper than LECOM on-premise)

**Learnings:**
- BPM (Business Process Management)
- Low-code/No-code platforms (KISSFLOW)
- Process mapping (BPMN)
- Migration projects (legacy → modern)
- Business requirements gathering

---

#### 5.2. Web development & automation
**Period:** 2020–2021  
**Role:** Full-stack Developer  

**What I did:**
- Developed **30+ automation scripts and projects** (web services, APIs, internal systems)
- Built **React checkout interface** with payment gateway integration (Cielo)
- Integrated company website with internal systems
- **Google Scripts** for notification and workflow automation
- Translated **business requirements** into technical solutions

**Tech stack:**
- Java, JavaScript, TypeScript, PHP, React, MySQL, Sybase

**Learnings:**
- React (frontend framework)
- Payment gateway integration (Cielo)
- Google Scripts (automation)
- MySQL, Sybase (legacy databases)
- Business requirements → technical solutions

---

## 6. JDrel Sistemas (2019) — Development Technician

**What I did:**
- Developed **BI dashboards** for business intelligence (Power BI)
- Maintained **BPM platforms** (LECOM)
- Improved internal workflows and operational visibility

**Learnings:**
- Power BI (dashboards and reports)
- BPM platforms (LECOM)
- Business intelligence

---

## 7. JDrel Sistemas (2017–2019) — Support Technician

**What I did:**
- **Technical support** for enterprise systems
- **SQL reporting** (Sybase)
- Built **financial dashboard** (Domain ERP)
- Built **allocation calculator** (internal tool)
- **System deployment** for clients and internal teams

**Learnings:**
- SQL (Sybase, MySQL)
- Technical support (ticketing, troubleshooting)
- ERP systems (Domain)
- Customer-facing communication

---

## Blockchain & Web3 experience (2024–Present)

### Hackathons (5+ participations)
| Hackathon | Blockchain | Project | Tech stack | Period |
|-----------|-----------|---------|------------|--------|
| [Name 1] | Ethereum | [Description] | Solidity, Foundry, React, Ethers.js | 2024 |
| [Name 2] | Polygon | [Description] | Solidity, Hardhat, Next.js, Web3.js | 2024 |
| [Name 3] | Solana | [Description] | Rust, Anchor, React, Solana Web3.js | 2025 |
| [Name 4] | Stellar | [Description] | Rust, Soroban, React, Stellar SDK | 2025 |
| [Name 5] | [Blockchain] | [Description] | [Tech] | 2025 |

### Protocols studied (30 blockchains)
**Hands-on (4):**
- Ethereum (EVM), Polygon, Solana, Stellar/Soroban

**Studied in depth (26):**
- Bitcoin, Litecoin, Cardano, Algorand, Cosmos, Polkadot, Avalanche
- Arbitrum, Optimism, zkSync, StarkNet, Aztec
- Monero, Zcash, Ripple, Tron, Hedera, Mina
- Hathor (BR), Cartesi (BR), Lunes (BR), Klever (BR), Rayls (BR)
- Hyperliquid, Espresso

### Tech skills acquired
- **Smart contracts:** Solidity (Foundry, Hardhat), Rust (Anchor, Soroban)
- **SDKs:** Ethers.js, Web3.js, Viem, The Graph
- **Consensus:** PoW, PoS, DPoS, BFT (Tendermint, PBFT, aBFT), PoH, SCP, RPCA, Hashgraph
- **Cryptography:** secp256k1, Ed25519, Keccak-256, Blake2b, zk-SNARKs, zk-STARKs, Ring Signatures
- **Architecture:** UTXO vs Account-based, L1/L2 (Optimistic & ZK Rollups), DAG, Stateless
- **DeFi:** Protocols, DEXs, Lending, Staking, AMM, Orderbook

### Postgraduate in blockchain
- **Period:** 2025–2026 (in progress)
- **Focus:** Protocol Engineering, Smart Contracts, Consensus Mechanisms, Cryptography, L1/L2 Architecture

---

## Tech skills (9+ years)

### AI-assisted development & custom tooling
- **Cursor** (main IDE, MCP, skills, plans)
- **Claude** (API + CLI + Codex) — advanced usage
- **GPT (OpenAI), Gemini** — cost-aware tool selection
- **Custom LLM skills engineering:**
  - Ability to create domain-specific skills for LLMs (Claude, Cursor)
  - Structuring technical knowledge in AI-consumable format
  - Framework development (e.g. architectural decision frameworks, trade-offs analysis)
  - Evals creation (test cases for skill validation)
  - **Examples created:** Blockchain architecture (972 lines, 7 modules, 14 evals), create-rule, create-skill, update-cursor-settings
  - **Impact:** Increases technical precision in analyses (+30% rigor), speeds up architectural decisions
- **Prompt engineering** — structured prompts, context management, cost optimization
- **MCP (Model Context Protocol)** — 11+ servers configured:
  - **Filesystem, GitHub, SQLite, PostgreSQL** (data access)
  - **Puppeteer, Brave Search, Google Maps** (web automation & APIs)
  - **Memory, Slack, Everything** (productivity & context)
  - **cursor-ide-browser** (interactive browser automation)
  - **Impact:** Expands AI capabilities with external tools

### Languages
| Category | Technologies | Level |
|----------|---------------|-------|
| **Backend** | TypeScript, JavaScript, Node.js, Python, C#, .NET Core | Expert |
| **Blockchain** | Solidity, Rust (Anchor, Soroban) | Proficient |
| **Other** | Go, Dart, Java, PHP | Basic/Intermediate |

### Backend & distributed systems
- Node.js, .NET Core, Prisma (ORM)
- REST APIs, GraphQL, WebSockets
- **Apache Kafka** (event-driven architecture, producer/consumer, topics, partitions, lag monitoring)
- Microservices architecture
- Event-driven architecture

### Frontend & mobile
- React, Vue.js (Vue 3, Vite, Pinia, Vue Router, Vuetify), Angular
- React Native, Flutter
- PWA (Progressive Web Apps)

### Databases
- PostgreSQL, MongoDB, Microsoft SQL Server, MySQL, Sybase

### DevOps & infrastructure
- Docker, Kubernetes, Terraform
- GCP (Google Cloud Platform)
- GitHub Actions, GitLab CI/CD, Bitbucket Pipelines
- CI/CD pipelines

### Observability & testing
- Prometheus, Grafana, SonarCloud
- K6 Load Testing
- Jest (unit tests), Cypress (E2E), Supertest (integration tests)

### Methodologies
- Full Scrum (sprints, daily, retro, planning)
- Kaizen (continuous improvement)
- Blitz (improvement sprints)
- Blameless Post-mortem (incident analysis)
- Clean Code, Hexagonal Architecture
- Code review best practices

---

## Metrics & impact (summary)

### Projects delivered
- 5+ microservices in production (Dynamox)
- 3 modules modernized (Gerdau MIXSTEEL)
- 1 MVP 0→production in 14 days (Ajinomoto — innovation award)
- 40+ workflows migrated (LECOM → KISSFLOW)
- 30+ automation scripts (JDrel)
- 5+ blockchain hackathons (Ethereum, Polygon, Solana, Stellar)

### Technical impact
- High-throughput data pipelines (Kafka, thousands of IoT sensors)
- Legacy modernization (legacy C# → .NET Core + Clean Architecture)
- Event-driven architecture in production (Kafka)
- DevOps maturity increased (Terraform, Docker, CI/CD, SonarCloud)
- Code quality improved (tests, code review, shared libraries)
- Incident recurrence reduced (~30% via Post-mortem action items)
- Onboarding time reduced (docs, shared libs)

### Tech leadership
- Led migration of 3 modules (Gerdau MIXSTEEL)
- Led BPM migration (40+ workflows)
- Participated in 10+ post-mortems (incident analysis)
- Regular code reviews (Dynamox, TCS)
- Mentoring of new devs (onboarding, pair programming)

---

## Feedback & areas to develop

### Stone feedback (Jan 2026)
**Areas to deepen:**
- Technical/architectural decisions — more depth and documentation (ADRs)
- Observability — Prometheus, Grafana, OpenTelemetry, distributed tracing
- Monitoring — alerting, SLOs, SLIs, on-call
- Scale — scalability patterns, load balancing, caching, CDN

**Status:** In progress (2026)

### Strengths (self-assessment)
- Ownership — end-to-end project responsibility
- Study discipline — 30 blockchains studied, 5+ hackathons, postgraduate in progress
- AI in the flow — Cursor, Claude, GPT, Gemini (productive use)
- Solid track record — 9+ years Web2, 2 years Web3
- Full-stack — backend, frontend, mobile, infra, blockchain
- Methodologies — Kaizen, Blitz, Post-mortem, Clean Code, Hexagonal Architecture

---

## Key learnings (by theme)

### Architecture
- Hexagonal Architecture (Gerdau MIXSTEEL)
- Event-driven architecture (Kafka at Dynamox and Ajinomoto)
- Microservices architecture (Dynamox — 5+ services)
- Clean Code applied (legacy refactoring)
- Legacy modernization (C# → .NET Core)

### DevOps & infra
- Terraform (IaC at Dynamox)
- Docker & Kubernetes (orchestration)
- GCP (Cloud Platform)
- CI/CD pipelines (GitHub Actions, GitLab, Bitbucket)
- SonarCloud (security & code quality)

### Methodologies
- Kaizen (continuous improvement, DevOps Handbook)
- Blitz (improvement sprints, tech debt)
- Blameless Post-mortem (incident analysis, root cause, action items)
- Full Scrum (daily, retro, planning, review)
- Code review best practices

### Blockchain
- 30+ protocols studied (consensus, cryptography, architecture)
- Solidity (Foundry, Hardhat) — EVM
- Rust (Anchor, Soroban) — Solana, Stellar
- DeFi protocols (AMM, DEX, Lending)
- L1/L2 architecture (Optimistic & ZK Rollups)
- Cryptography (secp256k1, Ed25519, zk-SNARKs, zk-STARKs)

### Soft skills
- Tech leadership (guiding team, architectural decisions)
- Code review (quality, constructive feedback)
- Business requirements gathering (business → tech)
- Incident management (P1/P2/P3, post-mortem)
- Mentoring (onboarding, pair programming)

---

**Last updated:** Feb 2026 (career through Dec 2025)  
**2026 entries and weekly ritual:** see [brag-2026.md](brag-2026.md)

---

*Career evidence 2017–2025. For 2026 updates, use brag-2026.md.*
