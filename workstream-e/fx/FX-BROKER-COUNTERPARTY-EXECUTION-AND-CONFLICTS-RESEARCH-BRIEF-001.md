# FX Broker Counterparty, Execution and Conflicts of Interest — Research and Documentary Brief

**Research ID:** E-FX-001-F-01  
**Parent programme:** [Foreign-Exchange Opportunity Intelligence Programme](FX-OPPORTUNITY-INTELLIGENCE-PROGRAMME.md), Track F — Broker-based FX products and trading  
**Related foundation:** [Concept 18 — Financial Markets and Market Infrastructure](../../workstream-a/concepts/financial-markets-and-market-infrastructure.md)  
**Status:** Research brief only — claims not yet independently verified; not approved for publication  
**Origin:** User-provided short transcript about MetaTrader orders, OTC spot FX, broker execution, A-book/B-book models, conflicts of interest and regulatory oversight  
**Intended outputs:** Research record, evidence register entries as claims are verified, and a possible future Lifeconomist documentary

## 1. Purpose

Investigate what happens between a retail trader submitting an order through a trading platform and the resulting transaction or exposure. Identify the legal counterparty, execution arrangement, price formation, internalisation, external hedging, broker revenue model, conflicts of interest, regulatory obligations and the evidence a customer can use to assess a broker.

The investigation must explain the system rather than repeat broker marketing or assume that one execution model is universally superior.

## 2. Core question

When a retail customer clicks BUY or SELL, who is legally and economically on the other side of the trade, how is the order handled, and how does the broker earn revenue or manage the resulting exposure?

## 3. Relationship to existing Lifeconomist research

This is not a new general financial-markets foundation. Concept 18 already covers exchanges and OTC markets, market participants, brokers and dealers, orders, bid/ask prices, execution and infrastructure at a conceptual level.

The FX Opportunity Intelligence Programme already contains Track F for broker-based FX products and trading. This brief deepens that track by focusing on broker counterparty arrangements and execution conflicts. It must remain distinct from:
- Track A: mathematical cross-rates and pricing consistency.
- Track D: customer-facing conversion access and friction.
- Track E: fully funded currency holding and rotation.

The subject may eventually become a standalone documentary because it explains an important institutional layer between a trader's decision and the financial exposure created by a trade.

## 4. Research questions

### A. Identify the product and legal relationship
- Is the customer trading deliverable spot FX, rolling spot forex, a CFD, a future, an option or another derivative?
- What does the customer agreement say about the legal counterparty?
- Is the broker acting as principal, agent, matched principal, arranger or in another legally defined capacity?
- Which exact regulated legal entity contracts with and holds the account for the customer?
- Does the platform brand differ from the contracting entity?

### B. Platform, broker server and order lifecycle
- What role does MetaTrader or another trading platform play?
- How does an order travel from the client terminal to the broker's server and onward, if applicable?
- What execution methods are available: market execution, instant execution, request-for-quote, limit/stop orders or other methods?
- What do the order and execution records show about timestamps, requested price, executed price, partial fills, rejection, requotes and slippage?
- Does the broker operate a single execution venue or aggregate prices and liquidity from multiple sources?

Do not imply that MetaTrader itself is an exchange or that every MetaTrader order follows one universal route.

### C. OTC FX market structure and price formation
- How does decentralised OTC spot FX differ from exchange-traded currency futures?
- Which participants may provide quotes or liquidity: banks, non-bank market makers, dealers, electronic communication networks, prime brokers and other counterparties?
- How do bid/ask quotes, spreads, market depth, volatility, latency and order size affect execution?
- What does the broker's quoted price represent, and how does it relate to external reference prices?
- What disclosures explain price sources, aggregation, execution venues and conflicts?

Distinguish deliverable spot FX from retail rolling-spot and CFD products; product labels and legal treatment vary by jurisdiction.

### D. Internalisation, external hedging and hybrid models
Research the commonly used industry terms:
- **A-book:** commonly used shorthand for routing or hedging customer exposure externally; the exact meaning and implementation vary.
- **B-book:** commonly used shorthand for retaining some or all customer exposure internally rather than offsetting it externally.
- **Hybrid model:** a broker may internalise some flow and hedge some or all of other flow, or dynamically change its exposure.

Determine what happens to the broker's net exposure, not merely what a marketing label says. Investigate whether the broker offsets individual trades, aggregates customer positions, hedges net exposure, uses affiliates, or retains risk. Establish what can and cannot be inferred from public disclosures.

Avoid asserting that every B-book broker profits directly from every customer loss in a simple one-for-one way. P&L depends on the broker's aggregate book, hedges, spreads, commissions, financing, fees, execution costs and other positions.

### E. Revenue model and conflicts of interest
- Does the firm earn from spreads, commissions, financing/overnight charges, conversion fees, other charges, dealing activity or a combination?
- Under what circumstances could the firm's interests conflict with the customer's?
- What controls, disclosures, governance, monitoring and best-execution obligations apply?
- Does the firm have incentives relating to customer losses, order flow, execution quality or internal risk management?
- What evidence distinguishes an actual unmanaged conflict from a theoretical or disclosed conflict?

Do not equate a conflict of interest with proof of manipulation, fraud or deliberate customer harm.

### F. Slippage and execution quality
- Define positive and negative slippage.
- Explain how volatility, news, gaps, latency, order size, liquidity and execution method can affect fills.
- Determine how execution policies describe price changes, rejection, partial fills and off-market quotes.
- Compare requested, quoted and executed prices using timestamped evidence where available.
- Separate ordinary market slippage from execution failures or misconduct supported by evidence.

Slippage alone is not proof that a broker manipulated a trade.

### G. Regulation and customer verification
- Identify the regulator and legal entity relevant to each jurisdiction being examined.
- Locate primary rules and regulator publications about conflicts of interest, execution quality, best execution, client categorisation, disclosure and dealing as principal.
- Verify the exact claims attributed in the source transcript to the US regulator and ESMA. Find original documents, publication dates, scope and wording.
- Determine whether any ESMA statement about unhedged business models applies to a specific product, period, regulatory intervention or all brokers. Do not generalise without support.
- Investigate what a customer can verify from public registers, terms, execution policies, order confirmations and written broker responses.
- Treat a request for written evidence of hedging as a possible due-diligence question, not as proof that a broker must disclose proprietary counterparty or risk-management details.

A regulator's authorisation does not by itself guarantee execution quality, solvency, profitability or absence of conflicts. Regulatory protection and product restrictions vary by jurisdiction.

## 5. Claims from the source transcript — unverified leads

The transcript makes or implies the following claims. They are leads, not established facts:

1. A MetaTrader order is sent to the broker's trade server rather than directly to a central spot-FX exchange.
2. Spot FX is an OTC market without a single central exchange.
3. In some market-execution arrangements, the customer accepts execution at the available price and may receive a different price from the displayed quote.
4. A broker may act as principal and take the opposite side of a customer trade.
5. A B-book arrangement may retain customer exposure internally; an A-book arrangement may hedge or route exposure externally.
6. Retained customer exposure can create a conflict between the firm's interests and the customer's.
7. ESMA has expressed concern about conflicts associated with certain unhedged business models.
8. ECN, STP and A-book labels do not independently prove how a particular account is executed.
9. Customers should identify the exact regulated entity, read its execution policy and ask questions about hedging arrangements.

Each claim requires primary-source verification and careful qualification before publication.

## 6. Evidence and source plan

Prioritise primary sources:
- US Commodity Futures Trading Commission (CFTC): retail forex customer advisories, dealer/counterparty disclosures and relevant rules.
- US National Futures Association (NFA): member and firm background checks, forex dealer disclosures and relevant rules.
- US Securities and Exchange Commission (SEC), where the product or entity falls within its remit.
- European Securities and Markets Authority (ESMA): product-intervention measures, Q&A, supervisory statements and official publications relevant to CFDs, rolling spot forex and conflicts of interest.
- Relevant national competent authorities, such as the FCA for UK-authorised firms, and the applicable regulator in any other jurisdiction studied.
- Broker customer agreements, order execution policies, conflicts-of-interest policies, costs-and-charges disclosures and order confirmations.
- MetaQuotes documentation for the technical role of MetaTrader client terminals and trade servers. Platform documentation cannot establish a particular broker's actual routing or hedging.
- BIS and central-bank material for OTC FX market structure and dealer activity.
- Independent academic and market-structure research for execution, internalisation and dealer risk management.

For Nigeria-specific treatment, separately investigate the CBN and any other competent Nigerian authority relevant to the particular product, entity and customer. Do not assume that a foreign regulator's protections apply to a Nigerian customer.

For every evidence item record: issuing body, exact title, date, jurisdiction, product scope, relevant passage, URL, access date, what it establishes, what it does not establish and confidence/status.

## 7. Provisional documentary structure

Working title: **Your Forex Broker Is on the Other Side of Your Trade — What Does That Mean?**

Possible narrative:
1. The click: what happens when a trader submits BUY or SELL?
2. The platform: distinguish trading software from the broker and the market.
3. The market: OTC spot FX versus exchange-traded currency products.
4. The counterparty: who legally sells or buys from the customer?
5. The broker's book: internalised, externally hedged and hybrid exposure.
6. The economics: spreads, commissions, financing, dealing revenue and risk.
7. The conflict: when interests may diverge and what controls are expected.
8. The execution: bid/ask, slippage, rejection, partial fills and volatility.
9. The labels: ECN, STP, A-book and B-book — what they do and do not prove.
10. The verification: legal entity, regulator register, customer agreement, execution policy and available evidence.
11. The conclusion: understand the counterparty and execution arrangement before judging the trading opportunity.

This is a provisional outline, not a final script. Do not present the speaker's personal preference for A-book or Tier 1 regulation as a universal professional standard without defining the criteria and examining trade-offs.

## 8. Editorial and analytical guardrails

- Separate legal counterparty, execution venue, liquidity provider, platform provider, clearing/settlement provider and custodian.
- Separate spot FX, rolling spot, CFDs and exchange-traded futures/options.
- Do not treat all OTC trading as unregulated or opaque.
- Do not imply all retail forex brokers use the same execution model.
- Do not infer a broker's actual hedging from its brand, platform, ECN/STP/A-book label or a generic website claim.
- Do not claim a B-book broker earns exactly the customer's loss on every trade without examining the full book and hedges.
- Do not claim all slippage is misconduct.
- Do not claim A-book automatically means better execution, lower cost, no conflict or safer counterparty risk.
- Do not claim a top-tier regulator guarantees customer funds or trading outcomes.
- Distinguish verified facts, legal interpretations, industry shorthand, broker claims, hypotheses and unknowns.
- Use jurisdiction-specific examples and state the relevant customer/entity relationship.
- No recommendation to trade, choose a broker or risk capital follows from this research brief.

## 9. Research completion criteria

The brief can move toward a documentary script only when:
1. The target product and jurisdiction are explicitly defined.
2. The order lifecycle and legal counterparty are supported by primary evidence.
3. A-book, B-book and hybrid terminology is explained with limitations.
4. Broker revenue and exposure mechanics are accurately distinguished.
5. Regulatory claims are traced to original documents and their exact scope.
6. Execution and slippage are explained without overstating misconduct.
7. Customer verification steps are practical and do not promise access to confidential information.
8. All material claims have source records and confidence labels.
9. The final narrative distinguishes what is known, what varies by broker and what remains unobservable.

**Current decision:** Preserve this as a future research and documentary subject under Track F. Do not interrupt the active Lifeconomist Episode 1 production to investigate it now.
