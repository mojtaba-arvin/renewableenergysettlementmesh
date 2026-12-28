# RenewableEnergySettlementMesh Capability Scope

**Candidate scope only. Nothing in this document describes an implemented capability. Product implementation remains DEFERRED.**

## Candidate capability areas

| Area | Potential user outcome | Evidence required before implementation |
|---|---|---|
| Participant and counterparty context | Understand who is involved and in what capacity | Verified legal/entity identity, role definitions, eligibility, authority, and jurisdiction |
| Instrument and certificate context | Distinguish product, scheme, geography, vintage, technology, and attribute | Authoritative scheme definitions, registry rules, source rights, and eligibility criteria |
| Transaction coordination | Track agreed terms, quantities, delivery windows, and responsibilities | Validated buyer/seller workflow, contract semantics, and participant authority |
| Registry evidence | Link issuance, transfer, cancellation, or redemption evidence | Registry contracts, approved access, stable identifiers, source provenance, and correction rules |
| Delivery evidence | Establish whether the agreed energy or attribute obligation was fulfilled | Defined delivery event, authoritative evidence, timestamps, tolerances, and exception rules |
| Financial settlement evidence | Reconcile invoices, payment references, fees, taxes, and balances | Defined settlement asset/currency/precision, regulated-role analysis, payment evidence, and segregation of duties |
| Reconciliation and disputes | Surface mismatches and preserve a reviewable exception history | Reconciliation policy, accountable reviewers, correction/reversal process, and dispute authority |
| Audit and reporting | Produce a traceable view of transaction and evidence status | Access controls, audit requirements, retention, privacy, and validated reporting purpose |

## Candidate user journey

1. A participant identifies the market, instrument, jurisdiction, and intended workflow.
2. The participants and their authority/eligibility are established under the applicable rules.
3. The parties agree transaction terms, including product/instrument, quantity, vintage or delivery period, price, fees, and delivery/settlement conditions.
4. Physical-energy delivery and certificate/attribute obligations are tracked as separate but potentially related records.
5. The authoritative registry or scheme records the relevant issuance, transfer, cancellation, or redemption event.
6. The commercial parties exchange delivery, invoice, and payment evidence according to their agreements.
7. The parties reconcile contractual obligations against registry and financial evidence.
8. Exceptions, corrections, reversals, and disputes are recorded and resolved by the actor authorized to decide them.
9. A final status is shown only when the applicable rules and required evidence support that status.

This is a conceptual user journey, not a workflow implemented by this repository.

## Evidence classes must not be conflated

- **Generation evidence:** records that a facility generated energy over a defined period.
- **Metering/verification evidence:** evidence accepted by the relevant scheme or authority to establish generation.
- **Energy-attribute certificate:** an instrument representing defined attributes under a specific scheme and rulebook.
- **Registry event:** an authoritative record such as issuance, transfer, cancellation, or redemption.
- **Trade agreement:** commercial terms agreed between counterparties.
- **Delivery evidence:** evidence that a defined contractual delivery obligation was met.
- **Invoice/payment evidence:** records relevant to financial obligations and payment.
- **Reconciliation decision:** a documented conclusion about whether the relevant obligations and records match.
- **Dispute/correction record:** an exception, challenge, reversal, or correction handled by the authorized party.

These records have different owners, legal meanings, timestamps, and authority. A record in one class is not automatic proof of another.

## Explicit non-goals

Unless a future, separately authorized product definition establishes otherwise, the concept does not include:

- Operating an accredited or authoritative certificate registry.
- Issuing, transferring, cancelling, or redeeming certificates or energy attributes.
- Operating a regulated energy exchange or market venue.
- Acting as broker, dealer, custodian, clearing house, market operator, or payment service provider.
- Taking custody of money, certificates, or other assets.
- Executing power trades or physical energy dispatch.
- Guaranteeing renewable-energy claims, additionality, compliance, or emissions outcomes.
- Providing legal, tax, financial, or regulatory advice.
- Certifying that a counterparty, facility, certificate, or transaction is compliant or fraud-free.
- Treating a payment notification, registry event, or internal status as settlement finality without authoritative rules and evidence.

## Product-form decision criteria

Choose a product form only after comparing:

- Who is the accountable buyer and operational user?
- Which actor owns the authoritative record?
- Which party is legally permitted to perform each activity?
- Does the workflow need to create authoritative records or only coordinate existing ones?
- Does the product handle assets/funds or merely reconcile evidence?
- What is the jurisdiction-specific licensing and market-operator boundary?
- Which existing registries, marketplaces, and portfolio tools already satisfy the workflow?
- What measurable exception, reconciliation, or evidence-completeness problem remains?

## Guardrails for any future concept validation

- Distinguish physical electricity from energy-attribute instruments.
- Keep registry, trade, delivery, invoice, payment, and reconciliation evidence separate.
- Record the source, authority, timestamp, scope, and permitted purpose of each evidence item.
- Do not infer certificate validity, ownership, eligibility, transfer completion, or retirement from a marketplace listing.
- Do not describe a transaction as settled until the relevant delivery and financial obligations are defined and evidenced.
- Preserve the ability to represent missing, disputed, reversed, corrected, or stale evidence.
- Require the relevant qualified human or authority to resolve legal, eligibility, and material financial exceptions.
- Keep data access, sharing, retention, and redistribution within documented rights.

The existing [Product Readiness](PRODUCT-READINESS.md) record remains authoritative for all DEFER gates.
