# RenewableEnergySettlementMesh — Product Discovery Questions

**Status: discovery backlog. No participant segment, buyer, instrument, jurisdiction, or willingness-to-pay finding is validated. Product implementation remains DEFERRED.**

Use these questions for structured interviews with market participants and qualified domain experts. Do not answer them on behalf of prospective users or infer demand from public vendor marketing.

## 1. Participant, buyer, and user

- Who experiences the problem most often: generator, buyer, utility, supplier, broker, trader, registry operator, platform operator, portfolio manager, or settlement team?
- Who uses the workflow, who pays, and who is accountable for the resulting transaction or settlement decision?
- Which party owns the authoritative record at each stage?
- Who has authority to bind a counterparty, transfer an attribute, accept delivery, approve an invoice, or resolve a dispute?
- What is the most recent real example of a delayed, disputed, duplicated, or incomplete transaction record?
- What is the current workaround, how much time/cost does it create, and what happens if the records do not reconcile?

## 2. First instrument and market

- Which instrument is the first target: I-REC(E), Guarantee of Origin, U.S. REC, national EAC, PPA-related attribute, or another product?
- Which geography, market rulebook, and registry are in scope?
- Which generation technologies, vintage periods, geography attributes, and eligibility labels matter?
- Are the relevant instruments fungible or do local rules create material differences?
- Which market participants are eligible, and who determines that eligibility?
- What market/registry rules define issuance, transfer, cancellation, redemption, and claims?

## 3. Product form and workflow boundary

- Is the unmet need registry operation, exchange/marketplace, RFQ/trading, procurement, portfolio visibility, transaction orchestration, delivery reconciliation, or financial settlement?
- Does the user need an authoritative record created, or is a reference to an existing registry event sufficient?
- Which steps are handled today by the registry, broker, exchange, bank, ETRM, ERP, or spreadsheet?
- Where do duplicate records, missing identifiers, delayed confirmations, and inconsistent statuses appear?
- What should the product explicitly not do?
- Would a workflow extension or integration into an existing platform solve the problem better than a separate product?

## 4. Transaction and delivery semantics

- What is the unit of the product and how are quantities, units, vintages, and rounding defined?
- What constitutes a valid trade agreement and which terms are mandatory?
- What counts as delivery: physical energy, certificate transfer, registry-account credit, redemption, or another event?
- Which actor supplies the authoritative delivery evidence?
- What happens when registry transfer and commercial delivery are not simultaneous?
- What corrections, cancellations, reversals, substitutions, and dispute procedures are permitted?
- What event or authority establishes finality, if any?

## 5. Financial settlement

- Which asset and currency are settled, and at what precision?
- Who calculates price, fees, taxes, collateral, and other obligations?
- Who issues invoices and confirms payment?
- Does the workflow need to move money, or only reconcile external payment evidence?
- Who is legally permitted to hold funds, provide payment services, clear trades, or act as a market operator?
- How are partial payment, late payment, refunds, chargebacks, defaults, and reversals handled?
- What segregation-of-duties and approval controls are required?

## 6. Registry/source authority and data rights

- Which registries and sources are authoritative for each data field and lifecycle event?
- Who owns each source and what are the exact permitted purposes?
- Are API access, storage, transformation, display, reconciliation, redistribution, and derived analytics each permitted?
- What identifiers can lawfully link a facility, certificate, participant, trade, and payment record?
- How are source corrections, outages, stale data, and conflicting records represented?
- Can the product operate without copying registry data, by retaining references and evidence pointers only?
- What retention, privacy, confidentiality, and audit restrictions apply?

## 7. Trust, risk, and governance

- Which decisions are automated, which require a human, and which remain with a registry, market operator, bank, or regulator?
- What evidence is required before a transaction can be marked delivered, reconciled, or settled?
- How should disputed, incomplete, reversed, or stale records appear?
- Who can challenge or correct a record, and who adjudicates the challenge?
- What fraud, double-counting, sanctions, counterparty, and operational risks matter in the selected market?
- Which legal/regulatory requirements apply to the product's exact role in each jurisdiction?

## 8. Commercial model and distribution

- Who is the economic buyer and what existing process or system cost would this replace?
- Is the value a participant SaaS workflow, enterprise integration, marketplace fee, registry software license, data service, or something else?
- Which existing vendor or system would the buyer replace, complement, or keep?
- What measurable outcome justifies purchase: shorter reconciliation time, fewer exceptions, lower operating cost, or stronger evidence completeness?
- What pricing model matches the workflow and market structure?
- Which channel can reach the first validated segment without implying endorsement by a registry or market authority?

## 9. Validation protocol

For every interview or pilot hypothesis, record:

- Participant role and recruitment context, without placing names or personal data in this public repository.
- The most recent concrete example and the systems/records involved.
- Current workaround, cost, frequency, and decision impact.
- Which source or authority the participant trusts and why.
- A falsifiable hypothesis and success/failure threshold.
- Contradictory evidence and differences by instrument, jurisdiction, and participant type.
- Whether each finding is observed, self-reported, inferred, or unknown.

Do not upload confidential contracts, participant names, bank/payment records, certificate account details, transaction volumes, facility identifiers, or other sensitive material to this public repository. Publish only consented, anonymized aggregate findings after a separate privacy review.

## 10. Discovery exit criteria

Do not move from discovery to implementation until an accountable owner records:

- One initial participant/user and validated recurring workflow.
- One buyer and a credible commercial hypothesis.
- One instrument and jurisdiction with a clear market rulebook.
- A chosen product form and explicit non-goals.
- A source/registry rights register and approved purpose for each required data class.
- A defined transaction, delivery, and settlement boundary.
- A legal/regulatory assessment of the intended role.
- A measurable pilot protocol with independently reconciled expected results.

These are evidence gates, not an instruction to implement immediately. The current DEFER decision remains in [Product Readiness](PRODUCT-READINESS.md).
