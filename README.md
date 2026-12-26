# intelliops-construction-os
Architecture &amp; technical specification for IntelliOps Construction OS — a hybrid On-Prem + AWS AI Operating System unifying 11 real estate/EPC departments, TallyPrime XML (port 9000) via TallyBridge MCP, BOQ/GPS challan telemetry, RERA compliance, and SalesGPT WhatsApp intake under DPDP Act 2023.
# intelliops-construction-os

> **Flagship Enterprise Construction AI Operating System — Architecture, Telemetry & Compliance Specification**
>
> **IntelliOps** unifies **11 construction & real estate departments**, on-premise **TallyPrime XML (port 9000)** accounting via **TallyBridge MCP**, **BOQ / GPS delivery challan telemetry**, **RERA / MahaRERA compliance workflows**, and **SalesGPT WhatsApp intake** into one **BoardGPT** daily executive command layer—engineered under a **DPDP Act 2023** hybrid data-sovereignty boundary.
>
> *Repository Policy: Specification and architectural reference only. Production source code, private client schemas, and carrier/ERP credentials reside in client-owned private repositories.*

![IntelliOps Construction AI OS — 11-Department Command Center & BoardGPT Preview](/intelops.png)

**Official Case Study & Live Reference:** [DeveloperBee — IntelliOps Construction OS](https://developerbee.online/projects/intelliops) | **Studio:** [DeveloperBee](https://developerbee.online/) | **Maintainer:** [Sharvil More (@IamTc4)](https://github.com/IamTc4)

---

## Table of Contents
1. [Executive Summary & System Objective](#executive-summary--system-objective)
2. [Unified 11-Department Operational Matrix](#unified-11-department-operational-matrix)
3. [Hybrid Sovereign Architecture (On-Premise LAN + AWS Mumbai)](#hybrid-sovereign-architecture-on-premise-lan--aws-mumbai)
4. [Multi-Agent Orchestration Layer (5 Specialized Modules)](#multi-agent-orchestration-layer-5-specialized-modules)
5. [Core Technical Pipelines & Protocol Contracts](#core-technical-pipelines--protocol-contracts)
6. [Security, Governance & DPDP Act 2023 Controls](#security-governance--dpdp-act-2023-controls)
7. [Production Benchmarks, Sector Baselines & ROI Model](#production-benchmarks-sector-baselines--roi-model)
8. [4-Stage Deployment Blueprint & Verification Gates](#4-stage-deployment-blueprint--verification-gates)
9. [Failure Modes, Observability & SLA Targets](#failure-modes-observability--sla-targets)
10. [Credits, Attribution & Contact](#credits-attribution--contact)

---

## Executive Summary & System Objective

Indian real estate developers, EPC contractors, and multi-site builders typically run across fragmented **TallyPrime** ledgers, unmonitored site **WhatsApp** groups, manual contractor **Bills of Quantities (BOQ)**, and **3–5 day delayed MIS PDFs**. This operational fragmentation drives unchecked steel/cement leakage, manual 3-way reconciliation bottlenecks, slow flat-enquiry turnaround, and high regulatory exposure under **RERA** and India's **Digital Personal Data Protection (DPDP) Act 2023**.

**IntelliOps Construction OS** replaces disconnected spreadsheets and static reporting with a deterministic, guardrail-enforced **AI Operating System** proven in production patterns for **Sainath Developers (Mulund, Mumbai — 21+ completed residential projects)**:
- **Zero Data-Sovereignty Compromise:** Sensitive payroll, bank feeds, Tally ledgers, and RERA legal deeds stay pinned to an on-premise **Dell PowerEdge** head-office node.
- **Deterministic Financial Control:** Automated 3-way matching across Purchase Orders (POs), GPS delivery challans, and bank statements cuts accounting cycles by **4.5 hrs/day**.
- **Field-to-Boardroom Telemetry:** Site engineers continue using native WhatsApp while **SiteGPT** and **ProcureGPT** normalize updates against approved BOQ lines—trimming steel and cement wastage by **14%**.
- **Sub-5-Minute Sales Conversion:** **SalesGPT** compresses flat-enquiry WhatsApp response times from **3 hours to 4 minutes**, lifting conversion to **18.5% (+4.2% lift)**.

---

## Unified 11-Department Operational Matrix

| # | Department | Primary Telemetry & Control Scope | Orchestrating Module |
| :--- | :--- | :--- | :--- |
| **01** | **Accounts & Tally** | TallyPrime XML port 9000 sync, bank feeds, cost-center ledgers | `FinanceGPT` / `TallyBridge MCP` |
| **02** | **Site Engineering** | Wing, floor, and slab-level completion synced to BOQ baselines | `SiteGPT` |
| **03** | **Procurement & BOQ** | Concrete/steel requisitions, vendor POs, rate-variance flags | `ProcureGPT` |
| **04** | **Sales & CRM** | Flat enquiry qualification, visit booking, payment follow-ups | `SalesGPT` |
| **05** | **RERA & Legal** | MahaRERA disclosures, carpet specs, localized legal deeds | `BoardGPT` / Sovereign Store |
| **06** | **HR & Payroll** | On-premise staff registers and localized payroll compliance | On-Prem Sovereign Boundary |
| **07** | **Inventory & Stores** | Stock reconciliation, inward/outward material ledger audits | `ProcureGPT` / `SiteGPT` |
| **08** | **Contractor Billing** | RA bill verification, 3-way PO/challan/invoice matching | `FinanceGPT` / `ProcureGPT` |
| **09** | **Quality & Safety** | Site inspection checklists, incident flags, photo proof logs | `SiteGPT` |
| **10** | **Marketing Leads** | Campaign attribution, inbound WhatsApp lead routing & scoring | `SalesGPT` |
| **11** | **MD Boardroom** | Consolidated daily executive briefing, cash-flow queries, approvals | `BoardGPT` |

---

## Hybrid Sovereign Architecture (On-Premise LAN + AWS Mumbai)

IntelliOps enforces a strict **two-zone split-plane architecture** so raw financial, payroll, and legal records never exit the developer's office LAN while field teams and directors operate on live mobile/cloud telemetry.

### Zone A — Sovereign On-Premise Core (Head-Office LAN)
- **Compute Node:** Local **Dell PowerEdge** server pinned inside the corporate network.
- **Data Stores:** TallyPrime local XML gateway (`port 9000`), HR/payroll registers, bank statement feeds, and RERA/title deeds.
- **Access Posture:** Zero raw database credential exposure to external LLMs or public endpoints; read-only **TallyBridge MCP** mediation with approval-gated write paths and append-only **JSONL audit trails**.

### Zone B — Encrypted Telemetry & Executive Cloud Plane (AWS Mumbai)
- **Sync Payload:** Only encrypted, role-scoped executive summaries, anonymized KPI rollups, and exception queues replicate upstream.
- **Channel Ingress:** WhatsApp Business API webhooks for site challan uploads (`SiteGPT`) and buyer flat enquiries (`SalesGPT`).
- **Executive Interface:** Real-time **BoardGPT** workbench for Managing Director cash-flow queries and staged sign-offs.

### Reference Boundary Manifest (`intelliops-boundary.yaml`)
```yaml
node_role: on-prem-primary
hardware: dell-poweredge-local
dpdp_localized_stores:
  - tally_ledgers_port_9000
  - payroll_and_hr_registers
  - rera_legal_deeds
cloud_sync_layer: aws-mumbai-encrypted-summaries-only
```

---

## Multi-Agent Orchestration Layer (5 Specialized Modules)

### 1. FinanceGPT (On-Premise Accounting & 3-Way Match Engine)
- Connects to local **TallyPrime XML port 9000** via **TallyBridge MCP Server** and ingests structured bank feeds.
- Maps bank transactions directly to project and wing cost centers.
- Executes deterministic **3-way matching** (Purchase Order vs. GPS Delivery Challan vs. Vendor Invoice) before surfacing billing exceptions for MD approval.

### 2. SiteGPT (Field Progress & Slab Telemetry)
- Ingests structured updates and site photos directly from field engineers over WhatsApp without forcing complex ERP form entry.
- Tracks granular **wing, floor, and slab progress** (e.g., *Wing B — 84.2%, Slab 12 completed*) synchronized against approved BOQ schedules.
- Flags schedule slippage and unverified work claims before contractor RA bills are processed.

### 3. ProcureGPT (BOQ Governance & Material Leakage Control)
- Correlates site concrete, steel, and cement requisitions against approved **Bills of Quantities (BOQ)** and vendor rate cards.
- Validates **GPS-tagged delivery challan slips** at site gates to curb material pilferage and unauthorized rate escalations—delivering a verified **14% reduction in steel and cement wastage**.

### 4. SalesGPT (WhatsApp Lead Qualification & RERA Intake)
- Qualifies inbound flat enquiries 24/7 over WhatsApp, reducing median response latency from **3 hours to 4 minutes**.
- Dispatches **RERA-compliant floor sheets**, carpet-area configurations, and milestone payment reminders while booking site-visit slots automatically.
- Drives measurable funnel gains (**18.5% enquiry conversion; +4.2% lift**).

### 5. BoardGPT (Executive Command & Staged Approval Hub)
- Synthesizes outputs from `FinanceGPT`, `SiteGPT`, `ProcureGPT`, and `SalesGPT` into a single **daily MD briefing**.
- Supports natural-language executive cash-flow and collections queries (e.g., *Sainath Vrindavan live collections: ₹14.2 Cr, +12% MoM*) backed by verifiable ledger citations.
- Enforces **Human-in-the-Loop (HITL) approval gates** for high-value payouts, BOQ overrides, and vendor exceptions.

---

## Core Technical Pipelines & Protocol Contracts

### Scoped MCP & Event Interface Surface
- `tallybridge://xml-port-9000/query` (`read:ledger`) — Scoped read-only extraction of TallyPrime vouchers, cost centers, and GST ledgers with zero raw credential exposure.
- `tallybridge://vouchers/stage` (`write:hitl_gated`) — Stages matched accounting entries for explicit human/MD sign-off, logged in immutable JSONL audit trails.
- `boq://match/three-way` (`read:po,challan,invoice`) — Validates quantity, unit rate, GPS geofence, and BOQ ceiling; routes variances above tolerance to exception queues.
- `site://progress/ingest` (`write:telemetry`) — Normalizes WhatsApp field logs and challan imagery into structured wing/slab milestones.
- `sales://whatsapp/qualify` (`read:inventory`, `write:crm`) — Queries live unit availability, enforces outbound rate guardrails and PII masking, sends RERA sheets, and books visits.
- `boardgpt://briefing/compile` (`read:kpi_summary`) — Generates encrypted cross-department snapshots for AWS Mumbai sync.

---

## Security, Governance & DPDP Act 2023 Controls

Engineered under **DeveloperBee's Agentic Cybersecurity & Zero-Trust DevSecOps** posture:
- **DPDP Act 2023 Data Localization:** Raw financial ledgers, employee payroll, bank records, and RERA legal deeds never leave the on-premise Dell PowerEdge boundary.
- **MCP RBAC & Credential Hardening:** Every tool call is scoped to least-privilege department roles; agents cannot perform cross-department table dumps or arbitrary SQL/XML writes.
- **Prompt-Injection & DLP Shield:** Sanitizes untrusted WhatsApp messages, vendor PDFs, and challan OCR text prior to LLM routing to block exfiltration or instruction hijacking.
- **Tamper-Evident Audit Logging:** Append-only **JSONL audit logs** capture prompt hashes, tool scopes, variance flags, and MD sign-off timestamps for CA/statutory review.
- **100% Client IP Ownership:** Full client GitHub repository and cloud infrastructure ownership with zero proprietary agency API lock-in.

---

## Production Benchmarks, Sector Baselines & ROI Model

### 1. Verified Production & Sector Benchmarks

| Benchmark Category | Measured Metric | Source / Production Baseline |
| :--- | :--- | :--- |
| **Accounting Reconciliation** | `4.5 hrs/day` saved | Sainath IntelliOps production deployment |
| **Material Wastage Control** | `-14%` steel & cement wastage | SiteGPT + ProcureGPT GPS challan & BOQ control |
| **WhatsApp Lead Turnaround** | `4 min` (down from `3 hrs`) | SalesGPT automated flat-enquiry pipeline |
| **Sales Conversion Lift** | `18.5%` (`+4.2%` lift) | Sainath Vrindavan live telemetry snapshot |
| **Live Collections & Progress** | `₹14.2 Cr (+12% MoM)` / `84.2%` Wing B | Vrindavan BoardGPT snapshot (Slab 12) |
| **India Sector Delay Baseline** | `46%` projects delayed | MoSPI central-sector infrastructure tracker |
| **Global Construction Discipline** | `31%` on-budget / up to `20%` AI planning cut | KPMG Global Construction Survey |

### 2. Reference Multi-Site ROI Model (Conservative Baseline)
Modeled on **3 active residential/commercial sites**, **₹2.5 Cr/month** steel, cement & contractor spend, and **45 daily flat enquiries / site WhatsApp logs**:
- **Annual Material & Billing Leakage Prevented (5%–14% variance capture):** `~₹1.05 Cr / year`
- **Monthly Finance & MIS Hours Reclaimed:** `216 hrs / month`
- **Enquiry Response Acceleration:** `180 min -> 4 min`
- **Commercial Delivery Tier (DeveloperBee Reference):** `₹2L – ₹10L` full multi-department OS under **40 / 30 / 30 fixed milestones** (single scoped workflow sprints starting at `₹65,000`).

---

## 4-Stage Deployment Blueprint & Verification Gates

1. **Stage 01 — Audit 11 Departments & Pin Local Boundary (Week 1 Blueprint Lock)**
   - Inventory active sites, TallyPrime company files, BOQ templates, and WhatsApp channels.
   - Pin payroll, bank, and RERA directories to the local Dell PowerEdge DPDP zone.
   - *Gate Artifact:* Written architectural blueprint + zero unencrypted PII egress policy.
2. **Stage 02 — Connect Scoped TallyBridge, Banks & BOQs**
   - Attach read-only TallyPrime XML (`port 9000`) and bank feeds via scoped MCP connectors.
   - *Gate Artifact:* Verified ledger/cost-center sync without exposing raw database keys.
3. **Stage 03 — Validate Live Staging on Real Site Challans**
   - Run 3-way PO/challan/invoice matching, slab telemetry, and SalesGPT replies against live staging records prior to milestone sign-off.
   - *Gate Artifact:* VAPT/QA sign-off and exception-accuracy verification.
4. **Stage 04 — Launch BoardGPT & Full IP Handover**
   - Roll out daily executive briefings across all active sites and hand over **100% GitHub repository and cloud ownership**.

---

## Failure Modes, Observability & SLA Targets

- **On-Premise / WAN Outage:** Local Dell PowerEdge queues Tally reconciliation and holds encrypted AWS KPI sync frames until WAN connectivity restores (idempotent replay).
- **Challan / BOQ Variance Conflict:** Any delivery slip exceeding approved BOQ quantity, rate card tolerance, or GPS geofence triggers an immediate hold and routes to `BoardGPT` HITL approval rather than auto-posting.
- **OCR / WhatsApp Ambiguity:** Unreadable challan photos or incomplete site logs trigger deterministic WhatsApp clarification prompts to the submitting engineer.
- **Core Telemetry Signals:** Daily reconciliation delta, p95 WhatsApp lead response time, 3-way match auto-pass vs. exception rate, BOQ variance %, and MCP guardrail block count.

---

## Credits, Attribution & Contact

- **Flagship Reference Architecture & Case Study:** [DeveloperBee — IntelliOps Construction OS](https://developerbee.online/projects/intelliops)
- **Engineering Studio:** [DeveloperBee](https://developerbee.online/) — AI Agents, MCP & Web Engineering Studio, Dynasty Business Park, Andheri East, Mumbai 400059
- **Lead Architect & Maintainer:** [Sharvil More (@IamTc4)](https://github.com/IamTc4) · [Profile on DeveloperBee](https://developerbee.online/sharvil)
- **Related Ecosystem Components:** `TallyBridge MCP Server`, `HireIQ (TalentOS)`, `BizBot (RetailOS)`, `LexAI (LegalOS)`, `FraudShield (SecureOS)`, and `AgentOps Console`
- **Direct Studio Contact:** `hello@developerbee.online` | `+91 7021975373`
