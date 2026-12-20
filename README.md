# Vishnu Govind

I design control architectures for institutions adopting programmable finance. The question underneath all of it is how an authorised action becomes executed, settled, reconciled and provable across systems that each see only part of the story.

Independent architect at [Universal Ventures](https://universal-ventures.vercel.app/), Utrecht. Background in financial engineering and risk, mechanism design and tokenised-asset infrastructure.

## The problem this work keeps returning to

A signature, a confirmed block, an API 200 or a matching ledger line is local evidence. None of them proves that the institution's mandate held, that the money and the asset moved together, or that the books agree. The repositories below apply one rule at different boundaries. When evidence is missing, stale or contradictory, the system says ABSTAIN instead of passing.

```text
Mandate → Authority → Economic decision → Execution → Settlement
        → Financial state → Liquidity and exposure → Reconciliation
        → Assurance → Institutional decision
```

The map of the whole lifecycle lives in [Institutional Digital Finance Architecture](https://github.com/vishnugovind10/institutional-digital-finance-architecture). It is a documentation-led index; the repositories it links are independent and not integrated with one another.

## Start here

| Repository | What it shows | Evidence |
|---|---|---|
| [continuity-control-plane](https://github.com/vishnugovind10/continuity-control-plane) | Authorised intent to observed execution to verified consequence, with signed mandates, maker-checker approvals, reservation ledger, reconciliation and governed recovery | v0.3.1, 5 releases, 177 tests, CI, [workspace](https://continuity-control-plane.vercel.app) |
| [open-monetary-state-transition-standard](https://github.com/vishnugovind10/open-monetary-state-transition-standard) | Whether two forms of the same currency are actually compatible for settlement, with portable verification | v0.7, 7 releases, 205 tests, [Explorer](https://open-monetary-state-transition-stan.vercel.app) |
| [institutional-settlement-state-machine](https://github.com/vishnugovind10/institutional-settlement-state-machine) | Settlement as a state vector across trade, cash, asset, custody, finality, reconciliation and evidence | 25 tests, 14 ADRs, [explorer](https://institutional-settlement-state-mach-three.vercel.app) |
| [institutional-digital-asset-assurance](https://github.com/vishnugovind10/institutional-digital-asset-assurance) | Go-live decisions for tokenised products where evidence expires, returning GO, CONDITIONAL GO, NO-GO or ABSTAIN | 17-control registry, 5 scenarios, CI |
| [proof-of-control](https://github.com/vishnugovind10/proof-of-control) | Custody beyond proof of reserves, testing control, withdrawal availability and recovery under failure | 7 scenarios, 16 tests, CI |

## By problem

Settlement, collateral and money. [institutional-digital-collateral-stack](https://github.com/vishnugovind10/institutional-digital-collateral-stack) runs one workload from T+30 to continuous settlement and shows the binding constraint moving. [payflow-control-plane](https://github.com/vishnugovind10/payflow-control-plane) treats cross-border routing as a treasury decision under hard gates. [temporal-liquidity-risk](https://github.com/vishnugovind10/temporal-liquidity-risk) isolates failure from synchronised demand.

Tokenised asset integrity. [rwa-interoperability-assurance](https://github.com/vishnugovind10/rwa-interoperability-assurance) tests supply and entitlement consistency across networks, custody and the register. [navbridge](https://github.com/vishnugovind10/navbridge), [control-probe](https://github.com/vishnugovind10/control-probe) and [haircut](https://github.com/vishnugovind10/haircut) cover NAV divergence, reserve controls and haircut risk.

Evidence on confidential ledgers. [canton-observer](https://github.com/vishnugovind10/canton-observer), [canton-proofpack](https://github.com/vishnugovind10/canton-proofpack), [liquid-proofpack](https://github.com/vishnugovind10/liquid-proofpack) and [liquid-witness](https://github.com/vishnugovind10/liquid-witness) ask what an outside party can verify when the ledger hides state.

Agents near money. [agentic-financial-consequence](https://github.com/vishnugovind10/agentic-financial-consequence) checks the outcome of an authorised agent action, not just the request. [agent-coordination-integrity](https://github.com/vishnugovind10/agent-coordination-integrity) and [warrant](https://github.com/vishnugovind10/warrant) make agent commitments and constraints independently verifiable.

Trust transition. [pqc-trust-continuity-lab](https://github.com/vishnugovind10/pqc-trust-continuity-lab) tests downgrade, negotiation truthfulness and historical evidence through post-quantum migration.

## How to read these repositories

All of them run on synthetic data. They are reference implementations, specifications and diagnostic tools, each with a scope section stating what it does not do. None claims production deployment, customers or certification. Older repositories from earlier trading and market-microstructure work remain public for history.

## Writing

Longer arguments behind the repositories are on [Medium](https://vishnugovind10.medium.com/), including [Same currency does not mean same money](https://vishnugovind10.medium.com/same-currency-does-not-mean-same-money-7a1f0e08301b) and [47 days stale](https://vishnugovind10.medium.com/47-days-stale-why-a-tokenized-products-go-live-decision-needs-a-fourth-answer-f9f3a2337ade).

## Contact

Architecture reviews, advisory mandates and collaboration on institutional settlement, digital money and assurance: [LinkedIn](https://www.linkedin.com/in/vishnu-govind/).
