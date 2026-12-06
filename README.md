# Enterprise Copilot Studio — Multi-agent reference architecture

Independent project by **Joshua Nava**, Microsoft Certified Power Platform Solution Architect Expert (PL-600).

[Professional portfolio](https://navhutt.github.io/) · [Deployment engineering case study](https://github.com/navhutt/jnai-agent-factory)

## Work sample 1: Multi-agent enterprise operations

A coordinating Copilot Studio agent delegates business questions to five specialist agents. Structured records are retrieved through Power Automate and Dataverse; policy questions use an official SharePoint knowledge source.

```mermaid
flowchart TD
 U[Authenticated test user] --> O[Enterprise Services Orchestrator]
 O --> T[IT Service Desk]
 O --> I[Document Processing]
 O --> M[Email Triage]
 O --> G[Governance]
 O --> K[Enterprise Knowledge]
 T --> F[Reusable Power Automate workflows]
 I --> F
 M --> F
 G --> F
 F --> D[(Dataverse)]
 K --> S[SharePoint synthetic policies]
```

| Specialist | Demonstrated capability |
| --- | --- |
| IT Service Desk | Ticket lookup and status search; confirmation-gated ticket transactions |
| Document Processing | Invoice review lookup and search |
| Email Triage | Classification and priority record retrieval |
| Governance | Synthetic audit record lookup and outcome search |
| Enterprise Knowledge | Grounded policy retrieval |
| Orchestrator | Consolidated multi-domain briefing |

### Demonstration results — December 6, 2026

A single briefing request returned 11 in-progress tickets, 9 pending invoices, 4 critical email reviews and 3 simulated audit failures. The final response also reported three required approval roles under a fictional policy for a $30,000 invoice: cost-center manager, Finance and Procurement Director. No approval or write operation occurred during this briefing.

The final briefing covered all five business areas; intermediate fallback messages occurred. This is a functional smoke test with warnings, not a clean regression suite pass. Record counts describe returned rows, not exhaustive totals.

## Work sample 2: Governance and controlled transactions

Implemented a dedicated development sandbox, restricted public/model knowledge settings, explicit workflow use for internal records, bounded searches and confirmation requirements for ticket mutations. SharePoint provides an official synthetic policy library. The governance agent distinguishes simulated audit fixtures from actual telemetry.

Human confirmation is a conversation-level safeguard, not independent authorization. Multi-user permissions, production DLP enforcement, actual execution telemetry and concurrency-safe writes remain unverified. This project does not claim production deployment or CoE implementation.

## My role

Solution architect and hands-on developer: designed agent responsibilities, data integration and workflow boundaries; implemented configuration and deployment automation with AI-assisted development; tested retrieval, delegation and transaction behavior.

## Public demonstration material

- [Sanitized test scenario and results](docs/operations-briefing.md)
- [Governance and evaluation notes](docs/governance.md)

All records and policies are fictional. No live environment access, client data or credentials are published. Document extraction and autonomous incoming-email processing remain planned capabilities, not demonstrated features.
