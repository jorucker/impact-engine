# Impact Engine — Top-Level Design Spec

> **Purpose:** A knowledge engine that identifies key business impacts arising from technology issues.
> This document is the authoritative design reference for all build and design agents working on this system.

---

## Problem Statement

Raw technology signals — incidents, alerts, deployment events, and KB articles — do not speak business language.
Engineering teams know a service is down; business stakeholders need to know what that means in terms of
revenue, customer experience, operational continuity, and compliance exposure.

The Impact Engine bridges this gap by maintaining a living knowledge graph that maps technology components
to business outcomes, then applying that graph in real-time during incidents and asynchronously for
trend analysis and reporting.

---

## System Overview

```
┌─────────────────────────────────────────────────────────┐
│  1. INGESTION                                           │
│  ServiceNow incidents/changes/KB · Confluence pages     │
│  Monitoring alerts (Datadog/PagerDuty/etc.) · Free text │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│  2. EXTRACTION & ENRICHMENT                             │
│  LLM-powered extraction from unstructured text          │
│  Entities: services, components, customers, teams       │
│  Signals: SLA breach, revenue mention, blast radius     │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│  3. KNOWLEDGE GRAPH  (the core)                         │
│  Tech component → Business service                      │
│  Business service → Business capability                 │
│  Business capability → Impact dimension + magnitude     │
│  Historical: past incidents + confirmed actual impacts  │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│  4. IMPACT REASONING ENGINE                             │
│  Input: affected component + severity + duration        │
│  Output: impact scorecard across 4 dimensions           │
│  Method: graph traversal + LLM reasoning + heuristics   │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│  5. DELIVERY                                            │
│  Real-time: responder briefing (what's being hit now)   │
│  Async: leadership digest, trend reports                │
│  Integration: back to ServiceNow ticket, Confluence doc │
└─────────────────────────────────────────────────────────┘
```

---

## Data Sources

| Source | Type | Integration method |
|---|---|---|
| ServiceNow | Incidents, changes, KB articles | REST API |
| Confluence | KB articles, architecture docs, runbooks | REST API |
| Monitoring platforms | Alerts, metrics, traces | Webhook / REST API |
| Free text | Post-mortems, Slack threads, email | Ingestion pipeline + LLM extraction |
| CMDB | Component registry, ownership, dependencies | ServiceNow CMDB API |

---

## Impact Dimensions

Every impact assessment scores across four dimensions:

| Dimension | Description | Example signals |
|---|---|---|
| **Revenue / Financial** | Lost sales, SLA penalties, chargebacks, downtime cost | Transaction failures, checkout blocked, payment gateway errors |
| **Customer Experience** | Degraded journeys, failed transactions, CSAT/NPS impact | Login failures, slow load times, error rates |
| **Operational** | Blocked workflows, manual workarounds, team throughput loss | Internal tool outages, automation failures, support ticket spikes |
| **Compliance / Risk** | SLA breaches, regulatory exposure, data integrity issues | PCI-scope events, data loss, audit trail gaps |

---

## Layer 1 — Ingestion

### Responsibilities
- Pull normalized events from all sources on a defined schedule or via webhook
- Deduplicate and correlate related events (e.g., multiple alerts from one incident)
- Attach source metadata: timestamp, source system, severity, affected components (if known)

### Output schema (normalized event)
```json
{
  "event_id": "uuid",
  "source": "servicenow | confluence | monitoring | freetext",
  "event_type": "incident | change | alert | article | postmortem",
  "severity": "P1 | P2 | P3 | P4 | info",
  "title": "string",
  "body": "string (raw text)",
  "affected_components": ["string"],
  "timestamp": "ISO 8601",
  "metadata": {}
}
```

---

## Layer 2 — Extraction & Enrichment

### Responsibilities
- Extract structured entities from raw event text using LLM
- Resolve entity names to canonical identifiers (e.g., "auth service" → `auth-api-v2`)
- Score initial signal strength for each impact dimension
- Flag ambiguous extractions for human review

### Extraction targets
- **Tech entities:** service names, database names, infrastructure components, regions
- **Business entities:** product names, customer segments, revenue streams
- **Impact signals:** financial figures, customer counts, SLA breach indicators, compliance keywords
- **Relationships:** "caused by", "affects", "depends on"

### LLM role
Claude (Anthropic) is the primary extraction model. Prompts are structured to output JSON.
Confidence scores are required on all extracted claims. Low-confidence extractions (< 0.7) are
flagged for human review before being written to the knowledge graph.

---

## Layer 3 — Knowledge Graph

### This is the intellectual core of the system.

The knowledge graph encodes the stable, curated mapping between the technology world and the business world.
It is not purely inferred — it is built, validated, and maintained by humans with LLM assistance.

### Node types

| Node type | Example | Primary source |
|---|---|---|
| Tech component | `payment-service`, `auth-db`, `cdn-edge` | CMDB, team input |
| Business service | `Checkout`, `Customer Login`, `Account Management` | Product catalog |
| Business capability | `Revenue generation`, `Customer retention`, `Fraud prevention` | Business architecture |
| Impact rule | `Checkout down → ~$12k/min revenue exposure` | Finance + historical data |
| Incident (historical) | Past P1s with confirmed business impact | ServiceNow history |

### Edge types

| Edge | Meaning |
|---|---|
| `SUPPORTS` | Tech component supports a Business service |
| `ENABLES` | Business service enables a Business capability |
| `IMPACTS` | Business capability impacts an Impact dimension |
| `CAUSED` | Incident caused a confirmed business impact (historical) |
| `DEPENDS_ON` | Component depends on another component |

### Bootstrapping strategy
1. Import CMDB data from ServiceNow — establishes component inventory
2. LLM-parse Confluence KB articles — extract component-to-service mappings
3. Mine historical incidents (12–24 months) for confirmed impact patterns
4. Human SME review pass — validate and correct all graph edges
5. Finance input — calibrate revenue/cost figures for high-value business services

### Graph storage options

| Option | When to use |
|---|---|
| Neo4j (self-hosted) | Full control, complex traversal queries, on-prem requirement |
| AWS Neptune | AWS-native deployment, managed, scales well |
| PostgreSQL + pgvector | Simpler deployment, acceptable for smaller graphs |

---

## Layer 4 — Impact Reasoning Engine

### Responsibilities
- Accept an input signal (affected component + severity + duration)
- Traverse the knowledge graph to identify affected business services and capabilities
- Score impact across all four dimensions
- Apply historical precedents to calibrate confidence
- Emit a structured Impact Briefing

### Reasoning method
**Hybrid: graph traversal + LLM reasoning**

1. Graph traversal identifies the blast radius (which business services are affected)
2. LLM reasons over the traversal result + historical context to produce narrative and magnitude estimates
3. Confidence scoring: graph-backed claims get higher confidence than LLM-inferred claims
4. Human review queue: any claim below confidence threshold is flagged

### Impact Briefing schema
```json
{
  "incident_id": "string",
  "assessed_at": "ISO 8601",
  "affected_components": ["string"],
  "impact": {
    "revenue": { "level": "HIGH | MED | LOW | NONE", "detail": "string", "est_range": "$X–$Y/min" },
    "customer": { "level": "HIGH | MED | LOW | NONE", "detail": "string", "est_affected": 3200 },
    "operational": { "level": "HIGH | MED | LOW | NONE", "detail": "string" },
    "compliance": { "level": "HIGH | MED | LOW | NONE", "detail": "string" }
  },
  "confidence": 0.82,
  "based_on": "4 similar historical incidents",
  "recommended_actions": [
    { "audience": "Finance", "action": "Flag for SLA review" },
    { "audience": "Comms", "action": "Customer notification threshold reached" }
  ]
}
```

### Sample output (human-readable)
```
INCIDENT: Payment gateway timeout (P1 — 14 min active)

BUSINESS IMPACT ASSESSMENT
  Revenue:     HIGH — Checkout blocked; est. $8k–15k/min exposure
  Customer:    HIGH — ~3,200 active sessions affected; abandon risk
  Operational: MED  — Manual order processing fallback activated
  Compliance:  LOW  — No PCI-scope data loss detected

CONFIDENCE: 82%  |  Based on: 4 past similar incidents

RECOMMENDED ACTIONS
  → Finance: flag for SLA review
  → Comms: customer notification threshold reached
  → Ops: activate manual order protocol (KB-2041)
```

---

## Layer 5 — Delivery

### Consumers and output formats

| Consumer | Format | Delivery mechanism |
|---|---|---|
| Incident responders | Real-time Impact Briefing | ServiceNow ticket enrichment, Slack bot |
| Engineering leadership | Weekly digest, trend charts | Email, dashboard, Confluence page |
| Business stakeholders | Plain-language summaries, no tech jargon | Email digest, Confluence, PowerPoint |
| Compliance / audit | Structured log of all P1/P2 impacts | Exportable report, audit trail |

### Integration touch points
- **ServiceNow:** write Impact Briefing back to incident record as a structured note
- **Confluence:** auto-generate post-mortem impact section; update running impact trend page
- **Slack:** bot command `/impact INC0012345` returns briefing in channel
- **Dashboard:** web UI for leadership — trend view, drill-down, confidence calibration

---

## Key Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| LLM for extraction | Claude (Anthropic) | Strong structured extraction; JSON output; tool use |
| Graph vs. flat store | Graph DB | Impact reasoning requires multi-hop traversal |
| Curation model | Human-validated, LLM-assisted | Accuracy over automation; business impact claims must be trustworthy |
| Confidence scoring | Required on all claims | Low confidence → human review queue; builds trust over time |
| Identity resolution | Canonical name registry + fuzzy match + embeddings | Same component named differently across systems |
| Audit trail | Immutable log of all assessments | Compliance and continuous learning |

---

## Build Phases

| Phase | Goal | Deliverable |
|---|---|---|
| **0 — Foundation** | Define graph schema, seed with top 20 services and components | Schema doc + seed data |
| **1 — Ingestion** | ServiceNow + Confluence connectors, raw data pipeline | Normalized event store |
| **2 — Extraction** | LLM extraction of entities + impact signals from historical incidents | Enriched incident corpus |
| **3 — Graph population** | Build tech→service→capability mappings, validated by SMEs | Knowledge graph v1 |
| **4 — Reasoning** | Impact scoring engine, briefing generator | Live impact output |
| **5 — Delivery** | Surface in ServiceNow, push to dashboard | Integrated UX |

---

## Open Questions

- What CMDB system is the authoritative source of component inventory?
- Is there an existing business capability model / service catalog to anchor graph nodes?
- What is the data sensitivity level — can incident text be sent to external LLM APIs?
- Who owns the human review queue for validating low-confidence extractions?
- What is the SLA for real-time briefing delivery during an active P1?

---

## Related Files

- `README.md` — project overview and quick start
- `SPEC.md` — detailed functional specification (to be written per phase)
- `schema/` — graph schema definitions
- `agents/` — build and design agent configurations
