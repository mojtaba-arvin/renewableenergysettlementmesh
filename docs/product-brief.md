# RenewableEnergySettlementMesh — Product Brief

**Status: candidate concept. Product implementation remains DEFERRED. The primary product form and target jurisdiction are OPEN.**

## Product idea

RenewableEnergySettlementMesh is a proposed concept for coordinating renewable-energy transactions, energy-attribute evidence, counterparties, and auditable settlement workflows. It is not yet established whether the product should be a registry, exchange/marketplace, transaction-orchestration layer, portfolio-management service, or settlement service.

The repository does not operate a market, connect to an authoritative registry, execute trades, issue or transfer certificates, move money, calculate settlement obligations, or establish settlement finality. No market authorization, data contract, financial institution, or production integration is connected.

## Problem hypothesis

Renewable-energy procurement and attribute markets involve multiple parties and distinct records: physical generation, metering/verification, energy-attribute certificates, commercial agreements, registry transfers or redemptions, invoices, and payment evidence. These records may live across different organizations and systems.

The current hypothesis is that some market participants need better coordination and reconciliation across those records, with a clear audit trail for what was agreed, delivered, transferred, redeemed, invoiced, paid, disputed, or corrected.

This is not a validated customer finding. The repository contains no direct participant interviews, market-operator commitment, registry integration, permissioned transaction dataset, or pilot evidence establishing a specific gap.

## Candidate participants and users

Potential participants include:

- Renewable generators and their authorized agents.
- Energy suppliers, utilities, and corporate energy buyers.
- Certificate registrants, issuers, registry operators, and platform operators.
- Brokers, traders, and marketplace participants.
- Portfolio/procurement teams and sustainability-reporting teams.
- Settlement, finance, risk, and compliance operations.
- Market operators and regulators, where applicable.

These are a market map for discovery, not validated users, customers, partners, or approved integrations. The first user, buyer, market, instrument, and workflow remain OPEN.

## Candidate value hypotheses

If validated, a narrowly scoped product could help a specific participant group:

- Coordinate counterparties and transaction terms across existing market venues.
- Link a trade to the relevant certificate/attribute records and delivery evidence.
- Reconcile commercial obligations with registry transfer/redemption evidence and payment records.
- Surface mismatches, missing evidence, corrections, reversals, and disputes.
- Preserve traceability across participant, source, timestamp, instrument, and lifecycle status.
- Produce an auditable record without implying that the product itself is an accredited registry or regulated exchange.

These are potential outcomes, not current product capabilities or proven benefits.

## Product-form alternatives — unresolved

| Candidate form | Core responsibility | Material boundary to resolve |
|---|---|---|
| Registry infrastructure | Authoritative issuance, transfer, and retirement/redemption records for certificates or attributes | Accreditation, authority to issue, registry governance, and country/program rules |
| Exchange or marketplace | Discovery, quotation, matching, trading, and transaction workflow between participants | Market-operator status, participant eligibility, trading rules, custody, and regulatory scope |
| Transaction orchestration | Coordinate records and workflow across existing registries, venues, counterparties, and service providers | Integration permissions, responsibility for data correctness, and whether it handles or only references funds/assets |
| Portfolio/procurement service | Visibility across certificates, purchases, deliveries, and claims | Data access, portfolio authority, retirement evidence, and reporting responsibility |
| Settlement service | Reconcile delivery and financial obligations, including payment evidence and exceptions | Payment/financial-service regulation, asset custody, finality, reversals, and segregation of duties |

No category is selected. Choosing one requires evidence from a specific buyer workflow, target jurisdiction, instrument, and legal/operating model.

## Important distinctions

- Physical electricity is delivered through the power system; a certificate or energy-attribute instrument records specified generation attributes. These are related but separate records and flows.
- A certificate registry is not automatically an exchange, broker, payment provider, or settlement bank.
- A trade agreement is not proof that the registry transfer or redemption completed.
- A registry transfer is not proof that payment was made.
- A payment record is not proof that the certificate is valid, eligible, or correctly attributed.
- A settlement status must not be described as final until the relevant authority, evidence, and correction/reversal rules are defined.

## Readiness and no-go boundary

The authoritative [Product Readiness](PRODUCT-READINESS.md) record remains **DEFER**. Before any implementation, the project needs an accountable owner, validated participant workflows, a selected market model, jurisdiction-specific legal analysis, authoritative source/registry contracts, defined settlement semantics, security and fraud controls, and independently reconciled evidence.

Do not use this repository to execute trades, issue or transfer certificates, move funds, provide market access, make compliance determinations, or represent a settlement as final. No regulatory authorization, market participation, financial accuracy, or settlement finality is claimed.

## Success hypotheses to test

1. A clearly identified participant group has a recurring coordination or reconciliation problem that existing registries, marketplaces, and internal processes do not adequately solve.
2. The problem spans distinct records that users are permitted to link and share.
3. The buyer values a cross-party audit trail enough to adopt and pay for a separate workflow.
4. A narrow instrument/jurisdiction combination has lawful, reliable source and registry access.
5. The product can improve evidence completeness or exception resolution without taking on unapproved registry, exchange, custody, or payment responsibilities.

Do not treat these hypotheses as validated demand or implementation authorization.
