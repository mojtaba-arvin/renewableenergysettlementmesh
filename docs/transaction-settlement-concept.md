# RenewableEnergySettlementMesh — Transaction and Settlement Evidence Concept

**Conceptual product document only. This is not a technical architecture, data schema, algorithm, or implementation plan. Product implementation remains DEFERRED.**

## Purpose

The concept is to make the relationship between commercial terms, physical-energy delivery, energy-attribute instruments, registry events, and financial settlement evidence understandable to the parties involved.

These are related but distinct records. The product must not collapse them into one status or imply that evidence from one system proves events owned by another authority.

## Three separate but related flows

### 1. Physical electricity

Physical electricity is generated, injected into the grid, transmitted, and consumed under the applicable power-market arrangements. Grid operation and physical delivery are governed by the relevant market/system operators and contracts.

A certificate or energy-attribute record does not itself deliver electricity.

### 2. Energy attributes and certificates

Depending on the scheme and jurisdiction, a generation facility and its production data may be verified, after which an authorized issuer/registry may issue an energy-attribute instrument. That instrument may be transferred between eligible registry participants and eventually cancelled, redeemed, or retired under scheme rules.

The exact lifecycle, terminology, evidence, and authority vary by instrument and jurisdiction. A marketplace listing is not proof of issuance, ownership, transfer, or redemption.

### 3. Commercial and financial settlement

Counterparties may agree a trade or procurement contract with product, quantity, vintage, delivery, price, fees, taxes, and timing terms. They then exchange delivery, invoice, and payment evidence under their agreement and applicable rules.

A registry transfer is not proof of payment. A payment notification is not proof that a certificate was validly transferred or redeemed. A trade agreement is not proof that either obligation was completed.

## Conceptual lifecycle

The following is a product-level relationship model. It does not prescribe software components or technical execution order.

```mermaid
flowchart LR
    subgraph Physical["Physical electricity flow"]
        G["Generation"] --> M["Metering / verification"]
        M --> Grid["Grid delivery and consumption"]
    end

    subgraph Attribute["Energy-attribute evidence flow"]
        M --> V["Scheme / issuer validation"]
        V --> I["Certificate or attribute issuance"]
        I --> T["Registry transfer"]
        T --> R["Redemption / cancellation / retirement"]
    end

    subgraph Commercial["Commercial and settlement evidence"]
        A["Trade agreement"] --> O["Delivery and settlement obligations"]
        O --> D["Delivery evidence"]
        D --> P["Invoice and payment evidence"]
        P --> C["Reconciliation, correction, or dispute"]
    end

    T -. "may evidence an agreed attribute delivery" .-> D
    R -. "may support a permitted claim" .-> C
```

The relationship between these flows depends on the instrument, contract, and market rules. The diagram does not imply that every market uses the same process or that this repository connects to any of these systems.

## Evidence concepts

| Concept | What it may establish | What it does not establish by itself |
|---|---|---|
| Generation/metering evidence | A quantity of generation over a stated period, subject to the source and verification rules | Certificate issuance, ownership, transfer, or payment |
| Scheme/issuer decision | Eligibility under a defined program and rulebook | Completion of a trade or financial settlement |
| Certificate/attribute record | Defined attributes and status within a particular scheme | Physical delivery of electricity or payment |
| Registry event | An authoritative issuance, transfer, cancellation, or redemption event | Contractual delivery or financial settlement unless the contract/rules say so |
| Trade agreement | Terms agreed by the counterparties | Performance of delivery or payment obligations |
| Delivery evidence | Performance of a defined delivery obligation | Completion of all financial obligations |
| Invoice/payment evidence | A billed or paid amount, subject to source authority | Certificate validity, eligibility, or registry finality |
| Reconciliation decision | A reviewable conclusion about whether defined records and obligations match | Legal adjudication or market finality beyond the reviewer's authority |
| Dispute/correction record | A challenge, exception, reversal, or correction and its disposition | That the original record was necessarily fraudulent or invalid |

## Status language

A future product should avoid one ambiguous “settled” flag. Depending on the selected market, separate statuses may be needed for:

- Commercial terms agreed.
- Physical delivery evidenced.
- Certificate/attribute issued.
- Certificate/attribute transferred.
- Certificate/attribute redeemed/cancelled/retired.
- Invoice issued.
- Payment evidenced.
- Obligations reconciled.
- Dispute open or resolved.
- Correction/reversal pending or completed.
- Finality established by the relevant authority or contract.

The authoritative meaning of each status must be agreed with the relevant market/registry and legal participants before use.

## Exception and dispute concepts

A reviewable record should distinguish at least:

- Missing evidence.
- Evidence from an unrecognized or unauthorized source.
- Mismatched quantities, units, vintages, dates, or counterparties.
- Duplicate or conflicting registry references.
- Late or partial delivery.
- Payment mismatch, delay, or reversal.
- Certificate cancellation, invalidation, or correction.
- Participant eligibility or authority challenge.
- Dispute pending, resolved, or escalated to the designated authority.

The person or institution authorized to resolve each exception remains market- and jurisdiction-specific.

## Product boundary

The concept may eventually help parties coordinate evidence and reconciliation across existing systems. It does not currently:

- Operate a registry, issuer, exchange, broker, clearing house, market operator, bank, or payment service.
- Create, issue, transfer, redeem, cancel, or retire certificates.
- Execute power trades or dispatch electricity.
- Hold funds or assets.
- Decide legal eligibility, regulatory compliance, or claims validity.
- Guarantee that a trade is delivered, paid, or final.

The authoritative [Product Readiness](PRODUCT-READINESS.md) record remains DEFER. No production integration, market participation, or settlement claim is authorized.
