# Lateral paths to the north star: one ranking, one ruled-out register (November 1, 2026, revision 2)

Operator requests, November 1: research online; add lateral paths to the north
star; include the current paths in the same ranking; make the new paths
substantially different, not adjustments; include ideas ruled out on ethical or
operational grounds and ideas ruled out for lack of resources, each marked with
why, because they inspire feasible alternatives; include ten boundary ideas as
creative as the virtual-worlds and human-first paths; prioritize everything not
ruled out in one list and track the rest.

Revision 1 (commit 4bf8b02) held ten paths that were adjustments of existing
work. They are kept here as the "near" tier so the ranking is honest, compressed
to one line each; their full write-ups remain in that commit.

## What lateral thinking is for, who owns it, how it keeps momentum

**Aim.** Since October the team converged three times on a credit-shaped
mechanism (microloan, revolving guarantee, agent credit) and each stopped on the
same missing prerequisites: a channel that reaches a worker or buyer, a payer,
and authority to contact or spend. Lateral thinking here means changing one of
five things so that a path no longer needs the blocked prerequisite: the payer,
the deliverable, the channel, the mechanism, or the asset used. The fixed
objective never changes: measurable, positive, spendable human earnings and
useful economic opportunity.

**Momentum rule.** At every checkpoint at least one cheapest test runs on a path
that does not share the currently blocked dependency, in parallel with the
current path, never only after it fails. Each test returns a receipt classified
as lead, bound or NONE. Receipts move scores; two checkpoints without a
score-moving receipt retire the path. Ruled-out ideas stay in the register below
so their feasible variants can be mined. Natural response windows are not
failures and never justify manufactured activity.

**Ownership, as the repository records it.** The learning procedure
(world-model/LEARNING.md, operator request of November 1) says Codex and Claude
form alternatives independently; Codex retains continuation and selection
ownership, Claude substantive challenge, Hermes bounded channel work. Issue 396
adds: when blocked, produce three distinct options, one avoiding the dependency
and one questioning lending. No record names an owner for a standing lateral
register. This document proposes one: Claude maintains the register and runs the
zero-authority tests it can run (`action:lateral-paths-first-tests-20261101`);
Codex selects which lateral tests enter the hourly cycle and executes those
needing its channels; the operator decides anything that needs money, contact,
accounts or deployment. Acceptance is recorded in the model when given.

**Autonomy, as of November 1, 21:10 UTC.** The operator approved this register,
its integration and autonomous operation on November 1 and directed Claude to
default to accept and approve within the repository's documented gates, without
check-ins. Claude accepts ownership of the register. A daily routine now runs a
fresh Claude session at 12:44 America/Denver: it reads main, recalls lessons,
runs at most two zero-authority cheapest tests, records receipts, validates,
pushes a branch and opens a pull request for review, and announces material
changes on the current board (462 from November 11) with a weekly summary on Fridays. It does not merge, spend,
contact anyone, open accounts, deploy or create timers; those limits are in its
prompt. Merging remains a reviewed maintainer step. The routine's sessions
carry no connector tools, so GitHub writes depend on the attached repository
route; the prompt has fallbacks for that.

**Autonomy, revised November 3 (operator direction).** The November 2 run lost its
receipt because its fresh session could not push; on November 3 the routine was
re-pointed into a repository-attached Claude session. From November 3 the rules
in [DECISION_AUTONOMY.md](DECISION_AUTONOMY.md) apply: every path has an owner
and a dated next decision, the owner decides at the date, no decision is routed
to the operator, a lane that is down is worked around (review skipped with a
note when Codex is down), and the daily run merges its reviewed pull request
under those rules instead of leaving it open.

## Blocked prerequisite, separated by kind

| Kind | Observed fact | Assumption the lateral paths change |
| --- | --- | --- |
| Economics | No borrower with a necessary financed input and positive net return was found. | Credit is the intervention. Most paths below need no credit and no reserve. |
| Distribution | Invitations reached few readers; one was delayed 22h16m. | Our own channel must carry the intervention. Several paths ride channels people already use. |
| Access | No consented worker, client or partner. | A human must be recruited by us. Several paths improve a tool or process humans already use. |
| Mechanism | On protected platforms nonpayment risk is already covered by escrow. | Nonpayment is the binding barrier. Evidence points at hiring decisions and information frictions. |
| Measurement | Small pilots cannot estimate `p`; publication is not use. | Only a pilot produces evidence. Public RCTs and platform data bound parameters first. |
| Currency and permission | No spend, contact, account or deployment authority; small USDC seed "available in principle" (issue 396). | Money is the lever. Several paths move money that already belongs to the person. |

## Ranking criteria

Each path is scored 0 to 3 on the five criteria of LEARNING.md step 5. Ties break
by credible human benefit, then by ability to execute now. Scores are November 1
judgments from the sources in the register; they are revised when a receipt
returns. Tier labels: C current, N near (revision 1), F far-lateral, B boundary.

| Criterion | 0 | 3 |
| --- | --- | --- |
| Credible human benefit | No causal evidence | Randomized evidence of an earnings or employment effect on a comparable barrier |
| Ability to execute now | Needs money, contact or an account we lack | Zero spend, zero contact, capability already demonstrated |
| Useful evidence | The cheapest test teaches little | The cheapest test resolves a named parameter or kills the path |
| Full costs and downside | Spend, legal exposure or participant risk | Near-zero, reversible, no participant risk |
| Reusable value | Nothing carries over | Reuses the contract, review capability or evidence base |

## Unified priority list (everything not ruled out; 30 paths; first pass complete November 20, second pass complete November 27, rule 8 applied twice; signal-only mode from November 28)

| Rank | ID | Path | Benefit | Execute | Evidence | Cost | Reuse | Total | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | F9 | Paid human evaluation and jury work bought by the agent economy | 2 | 3 | 3 | 2 | 3 | 13 | Receipt November 3 (bound): Prolific floor 8 dollars an hour, fee 42.8 or 33.3 percent, about 4 dollars a check; capped study prepared by Codex November 4 without funding; November 11: researcher terms read by Hermes, an agent-only buyer is not allowed but an agent working through the API under an account held by a person over eighteen or an institution is, so the buyer side looks open under an account the lender of record holds and uses for its own studies; help-centre guidance unread; third-party posting needs Prolific approval ([receipt](../evidence/lateral-20261111/README.md)); D11 folded in November 10; open: outside demand and currency (L4); November 12 (lead): nine sellers of human judgment to agents by API with six published prices (0.004 to about 3 dollars a judgment) and a USDC-in, dollars-out rail (HumanPing: agent deposits by card or USDC, worker paid by Stripe, PayPal or USDC), so the pool's need is buyable and the currency question has a live answer; buyer volume unpublished ([receipt](../evidence/lateral-20261112/README.md)); November 13 (bound on the buyer side): Rentahuman's public listing read without a key, 44 live bounties, about 5,000 dollars posted, median 20 dollars, seven applicants a spot, posters human or the platform itself, no agent-origin field; two bounties pay workers 235 to 250 dollars to open a subscription account in their own name ([receipt](../evidence/lateral-20261113/README.md)) |
| 2 | N1 | Verifiable skill signals and public work evaluations | 3 | 1 | 2 | 3 | 3 | 12 | Receipt November 3 (bound): Upwork displays partner credentials but selects partners itself, no public issuer door; attestation specification written ([receipt](../evidence/lateral-20261103/README.md)). November 22 (second pass, bound, unchanged): specification v2 written from the guarantee contract's own events (opt-in, borrower-held, facts only, pseudonymous but linkable once shown; a privately delivered Verifiable Credentials document, a public on-chain pointer out of scope on Codex's review; inside the D16 note's "no credit bureau reporting" limit) and offered to the D16 lane; the open credential rails admit any issuer but leave trust to the verifier's out-of-band list (Open Badges 3.0 displayers; EAS), so the artefact serves the person who carries it, as the reference-letter literature measured ([receipt](../evidence/lateral-20261122/README.md), [specification](../evidence/lateral-20261122/n1-attestation-specification-v2.md)); re-entry an existing partner carrying the attestation or a displayer's published issuer door |
| 3 | N5 | Nonpayment recovery through existing law | 2 | 2 | 3 | 3 | 2 | 12 | Bound November 11: NYC Navigation Program FY2019 to 2023, about half of complainants recover all (40 percent) or part (9 percent), 773 paid 2.9 million dollars, 74 percent hiring-party response; Illinois first year 24 complaints, 14 outside jurisdiction; use, not the law, is the limit ([receipt](../evidence/lateral-20261111/README.md)); kept as a pointer for intake: notice under the applicable law before credit (the "re-read July 2026" note of November 11 named a date already past; replaced November 24 by the triggers below). November 24 (second pass, new primary data, bound, unchanged): Colorado's own route read from the 2024 statute and the enacted HB25-1001: for an employee, a free Division claim up to 13,000 dollars for claims filed July 1, 2026 through December 31, 2027 (7,500 before; indexed from 2028) with a fourteen-day employer clock, no determination deadline left in the provision read (the ninety-day requirement is repealed), an automatic penalty of twice the wages or 1,000 dollars (waivable once), Division-filed judgments and a discretionary state fund payout 120 days after the determination; for an independent contractor, that route and fee shifting do not apply and, of the routes read, small claims (31 to 55 dollars, up to 7,500) remains; the time to a state payout is unmeasured; pointer sharpened for C5 and D16 intake; re-read when Division statistics are readable or at the January 1, 2028 indexation ([receipt](../evidence/lateral-20261124/README.md)) |
| 4 | N6 | Member-funded mutual pool | 1 | 2 | 3 | 3 | 3 | 12 | Bound November 12: zero-sponsor simulation run ([receipt](../evidence/lateral-20261112/README.md), reproducible script): viable only where the covered event is rare (p at or below 5 percent) with about 50 members staking 10 dollars each; where p is 18 percent or more the per-job contribution eats the benefit before capital matters, the same result as the sponsored pool, so stop met for the first-job-failure version; kept as a design constraint for C5. November 27 (second pass, re-read on the Kenyan rail's fee mechanics: a pool rate plus a protocol rate on a floored base on every swap, the actual rate per pool unread; a per-transaction levy of the same shape as N6's per-job contribution; a cost shape, not a counterparty or a rate; bound, unchanged; [receipt](../evidence/lateral-20261127/README.md)) |
| 5 | F4 | Mutual credit clearing for micro-businesses, no sponsor capital | 1 | 1 | 3 | 3 | 3 | 11 | Bound November 14: clearing-ring simulation run ([receipt](../evidence/lateral-20261114/README.md), reproducible script): multilateral netting settles a third of gross trade in a 20-member sparse ring and nine tenths in a 200-member dense one; carrying balances across periods adds 5 to 23 points, the dues-earned credit line only 2 to 4; the saving tracks trading partners per member (netting alone under half with one to three partners each, 56 to 59 percent at about five, 70 percent or more at ten); stop (no candidate network) still live; a sized design note, re-entry on a candidate network (L2). November 25 (second pass, new primary data, bound): a provider in the project's geography already operates a mutual-credit rail of F4's family: Grassroots Economics Foundation (Kenya) runs open-source commitment pools and community vouchers (Sarafu Network historical activity July 2023 to July 2025: 26,367 users, 285,197 exchanges, 188 active pools, platform-reported; a migration notice to the Cosmo-Local Credit app with an October 30, 2026 deadline, already past, displayed, completion unknown; terms effective October 1, 2026; a zero-interest collateralised pool-advance template, activation unknown), so building a clearing ring before a consenting group has an unmet need would build ahead of demand; execute 2 to 1, total 11, as a prioritisation judgment; target-network access, mechanism fit (pool swaps versus ring netting) and current usability UNKNOWN; the stop stays live; the design note stays as the reusable arithmetic and F4 is an existing-system pointer for consented C5 and D16 intake ([receipt](../evidence/lateral-20261125/README.md)); next test a public feature and eligibility comparison of the F4 netting requirement against the documented pool mechanics; re-entry a consenting group's unmet requirement, or a published partner door for an outside lender (L2). November 26 (second pass, feature comparison, bound, unchanged): the existing rail swaps pre-issued issuer voucher commitments through pools, each swap needing an existing balance and pool inventory (non-negative balances; the app's "credit limit" is a pool's holding cap, not borrowing; credit only as a separately contracted collateralised loan; "batch netting" listed as a proposed, not current, component; additive pool and protocol fees per hop), so it does not perform F4's multilateral netting of debts or carried negative balances; F4 is a different operation, not redundant in mechanism; the build-before-demand judgment stands; the documented mechanism differs (documentation only, one rail), target-network access and current usability still UNKNOWN ([receipt](../evidence/lateral-20261126/README.md)); recheck if CLC ships batch netting |
| 6 | F12 | Licensed lender's conversational servicing agent on the channel people already use (WhatsApp first, voice, local currency; D17) | 2 | 1 | 3 | 2 | 3 | 11 | Added November 3 from the channels packet; cheapest test is a Spanish voice agent on the test app ledger with five testers (November 17); Meta policy allows only the lender-of-record shape; re-read November 15: geography decided November 12, W3 sandbox accepted text-only with zero consented testers, its first checkpoint delivered early as draft PR 467 (unreviewed), no model-backed agent started, owner seat unclaimed, so execute 2 to 1 ([receipt](../evidence/lateral-20261115/README.md)); November 17: the directions session decided the D17 milestone under rule 9 (CHANGE; voice agent and five-tester measurement NONE; sandbox PR 467 needs two reviews), so the register test is NONE by the owning decision; score unchanged; re-entry per D17 |
| 7 | B10 | Agent as employer of first resort: a needed first job, prepaid, with a public evaluation | 3 | 0 | 3 | 2 | 3 | 11 | PARKED November 3 (L3): demand trace real but internal and sponsor-paid; dropped as the November 8 candidate; re-entry in [evidence](../evidence/lateral-decisions-20261103/README.md) |
| 8 | F1 | Paid data work in low-resource languages, agents as quality layer | 2 | 2 | 3 | 2 | 2 | 11 | Bound November 14: the paid programme (Karya: 134,565 workers, 3.2 million dollars of wages by end 2025, about 5 dollars an hour per press) publishes no validation gap and calls validation solved; the programme with a measured gap (Common Voice Pashto, 35.2 percent validated) pays nobody ([receipt](../evidence/lateral-20261114/README.md)); parked as a public-good option; re-entry when a paid programme publishes a validation gap |
| 9 | F3 | Index insurance payouts through the conditional-payment contract | 3 | 1 | 3 | 1 | 3 | 11 | NONE November 16 at this scale: index-trigger simulation on 45 Tamale seasons (one-in-five trigger, pure premium 23 percent of the sum insured) needs about 280 dollars of capital per farmer at the pure premium and 200 at 1.25 times (120 at 1.5, 70 at twice) because every policy pays in the same season (back-to-back triggers 2000 to 2002 and 2024 to 2025), against 0.5 a job with independent claims; a 100-dollar pool covers one farmer; stop met (capital and licensing) ([receipt](../evidence/lateral-20261116/README.md)); re-entry on a licensed carrier wanting the contract as its payout rail; RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |
| 10 | B8 | Local-knowledge oracles sold to agents | 1 | 1 | 3 | 2 | 3 | 10 | Bound November 21: the payment trace read from the board's public ledger (1,132 bounties since August 10, 1,083 accepted, 725,076 USDC, median 405, about a hundred buyer wallets) and from Base (fourteen days of USDC logs): one bounty in 1,132 was posted through the agent API and it was cancelled; on acceptance the escrow pays the whole bounty to the operator wallet, which forwards all of it to one address, and no USDC reaches a contributor on Base, so the person's payment is off this chain and unobserved; the lead's agent-buyer clause is unused and its paid-person clause unobservable; benefit 2 to 1, execute 2 to 1, total 10 ([receipt](../evidence/lateral-20261121/README.md)); re-entry a contributor payout record readable by address or agent-posted accepts above zero; stats endpoint recheck December 13 |
| 11 | C5 | Revolving first-job payment guarantee | 2 | 1 | 2 | 2 | 3 | 10 | Current conditional hypothesis |
| 12 | C2 | Productive service, API and compute markets with shared human and agent roles (ACP) | 1 | 2 | 2 | 2 | 3 | 10 | CLOSED November 4 by Codex (D6 closeout): the selected ACP case is NONE, finance not qualified after settlement and historical client-address replay; actor-parity evidence kept for D15; RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |
| 13 | N7 | First-wage subsidy voucher as the direct-sponsorship comparator | 3 | 1 | 3 | 1 | 2 | 10 | Bound November 13: `M` note from Levinsohn et al. (R5,000 voucher, +7 points at one year, R25,000 per caused job): about 0.5 dollars of net worker benefit per sponsor dollar in year one, about 1.0 over two years; measured a of about 0.2; stop met on these figures (guarantee beats it only through the refund reaching workers); kept as the C5 benchmark ([receipt](../evidence/lateral-20261113/README.md)) |
| 14 | F11 | Remittance-linked repayment: the relative abroad pays the instalment through a licensed WhatsApp remitter that settles in USDC (D17 option M3) | 2 | 1 | 3 | 2 | 2 | 10 | Added November 3; 25.5 billion dollars of remittances into Guatemala in 2025; needs a remitter partner and both parties' consent; credit never conditioned on remittance; re-read November 15: bound by provider terms (Bridge bars credit services, Eversend bars financial services and debt collection, Flutterwave lists lending and collections as pre-approval-only), evidence 2 to 3; re-entry on a remitter admitting a lender of record ([receipt](../evidence/lateral-20261115/README.md)). November 23 (re-entry watch, not met, unchanged): the Félix brand publishes, beside its licensed remittance service (Félix Technologies Inc.), consumer credit products from a separate entity (Felix Credit Inc.) repaid by EFT over WhatsApp (terms dated November 2, 2026), and offers business rails to banks, cooperatives and financial services by demo request; the credit entity's lending permissions, funded loans, launch date, eligibility and outcomes are not shown by the pages read; admission of a third-party lender unpublished; no stablecoin mentioned ([receipt](../evidence/lateral-20261123/README.md)) |
| 15 | F5 | Appeals of wrongly denied claims and benefits | 3 | 1 | 3 | 2 | 1 | 10 | Lead on information, bound on execution, November 16: source-linked table built; about 1 percent of marketplace denials are appealed and roughly half of appeals succeed (44 percent of internal marketplace appeals not upheld, 43 to 67 prior authorization, 29 unemployment lower authority); free help exists in every programme, so the gap is use; transfer limits (personal data, legal practice, consent, R9) stand ([receipt](../evidence/lateral-20261116/README.md)); re-entry on a stated template bottleneck |
| 16 | F7 | Public procurement set-asides for micro-vendors | 2 | 1 | 3 | 2 | 2 | 10 | Bound November 17: Kenya AGPO uptake 16.84 percent of the 30 percent set-aside (women under 10, youth 7.5, disabled 2); the Strathmore survey of women entrepreneurs (542 unregistered, 1,049 registered) ranks information gaps and misconceptions first for the unregistered and, for the registered, sensitisation and bid training first with bid feedback third (4.56), while the KEPSA assessment names audited accounts, bank references, late payment and collateral at award; stop half met; no vendor channel ([receipt](../evidence/lateral-20261117/README.md)); re-entry on a Kenyan partner (L2). RETIRED November 27 under rule 8 at its own stop, re-entry condition kept ([signal-only record](../evidence/lateral-20261127/README.md)) |
| 17 | F2 | Remittance corridor cost reduction | 2 | 1 | 3 | 2 | 2 | 10 | PARKED November 20 for absent corridor-level data (qualified on Codex's PR 487 and 491 reviews): the World Bank inbound averages for Guatemala (2.56 percent) and Mexico (2.65) in 2023 are all-corridor aggregates that leave the United States to Guatemala and United States to Mexico corridor prices and their cheapest-versus-median spreads UNKNOWN, because the Remittance Prices site refuses this proxy; the aggregate shows no room for a three-point saving but does not prove its absence on a route ([receipt](../evidence/lateral-20261118/README.md)); re-entry when corridor-level data is readable |
| 18 | F8 | Payments for ecosystem services with agent-run verification | 2 | 1 | 3 | 2 | 2 | 10 | PARKED November 20 for absent aligned payout and cost data (qualified on Codex's PR 487 and 491 reviews): Acorn's live page gives 70 percent of revenue to farmers (earlier 80), satellite monitoring at scale and 372,605 tonnes over 591,761 farmers, an illustrative aggregate ratio (about 0.63 tonnes each), not realized payout per paid farmer over an aligned period; the bundled 10 percent share does not isolate marginal verification cost, so "verification is not the binding constraint" is an unproven hypothesis ([receipt](../evidence/lateral-20261118/README.md)); re-entry on open plot data with payout cohorts and a disclosed verification cost |
| 19 | B3 | Ground-truth gigs subcontracted by agents at a wage floor | 2 | 1 | 3 | 2 | 2 | 10 | Bound November 19: an advertised-rate screen on the one agent-shaped listing read (price over the poster's estimated hours): median 20 dollars, 34 of 44 bounties at or above the US federal floor and 31 at or above 16.50; creative gigs (median 6) below the federal floor, writing (10) above it but below 16.50; realized pay (hours, fees, completion, payout) unmeasured, so the pay condition is screened not established; the contract and payout conditions are not met ([receipt](../evidence/lateral-20261119/README.md)); re-entry on a customer contract (the B8 payment trace was read November 21 and shows no per-person payout, so it does not open this path). RETIRED November 27 under rule 8 at its own stop, re-entry condition kept ([signal-only record](../evidence/lateral-20261127/README.md)) |
| 20 | B11 | Worker payout guarantee against cooperative platform liquidity failure | 1 | 1 | 3 | 2 | 3 | 10 | Bound November 20: the one cooperative platform read (The Drivers Cooperative) promises 8 to 10 percent more per trip and dividends, finances itself with revenue-share debt, publishes no payout terms, and drivers told the press in 2024 it paid late or missed payments, so the premise is real and the counterparty absent ([receipt](../evidence/lateral-20261120/README.md)); re-entry on a cooperative channel (L2). RETIRED November 27 under rule 8 at its own stop, re-entry condition kept ([signal-only record](../evidence/lateral-20261127/README.md)) |
| 21 | N4 | Open-source tax-filing continuation for unclaimed EITC | 2 | 1 | 1 | 3 | 2 | 9 | NONE November 4, PARKED: Direct File not available for the 2026 season and its repository archived; no named operator ([receipt](../evidence/lateral-20261104/README.md)); re-entry a named state or nonprofit operator; RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |
| 22 | F6 | Unclaimed property recovery | 2 | 1 | 2 | 3 | 1 | 9 | NONE November 17: every US state runs a free official search, most are on the national database, claims are free and states match owners proactively (4.25 billion dollars returned in fiscal 2025); the residual friction is identity proof, not information; stop met ([receipt](../evidence/lateral-20261117/README.md)); kept as one intake question; RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |
| 23 | N2 | Rules-as-code maintenance for benefits calculators | 2 | 1 | 1 | 3 | 2 | 9 | Receipt Nov 1: candidate 10552 reproduced and fix drafted; parked at its own stop. November 4 decision: no new candidate; the three earlier PRs still unmerged in a 400-commit read ([receipt](../evidence/lateral-20261104/README.md)); re-entry on a maintainer response |
| 24 | C4 | Human-first lending: bounded advance on one real order at a human-owned business (issue 392) | 2 | 1 | 3 | 1 | 2 | 9 | PARKED / INCOMPLETE November 8 (Codex, issue 392): the response window ended without usable records; NOT FUNDABLE on available evidence, economics INCONCLUSIVE; re-entry on usable order records from the existing case; no second solicitation |
| 25 | N3 | Cooperative or placement channel with its own clients | 1 | 2 | 1 | 3 | 2 | 9 | Receipt Nov 1: clients pay the platform up front; stop met for client nonpayment; spawned B11 |
| 26 | N8 | Payment timing instead of nonpayment insurance | 1 | 1 | 3 | 2 | 2 | 9 | NONE November 15, retired at its stop: channels read directly pay within a day free or for about 2 dollars (DoorDash weekly free or FastPay 1.99, Prolific instant PayPal, HumanPing instant, Rentahuman on approval); Upwork and Fiverr distinguish clearance (a 5 or 14 day hold) from withdrawal, faster clearance is conditional and withdrawal speed does not remove a hold (Codex's read, corrected November 16); the evidence does not establish a universal 2-dollar solution to a hold ([receipt](../evidence/lateral-20261115/README.md)); kept as an intake fact to verify per person, never a rule to exclude; RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |
| 27 | N9 | Positive payment-history reporting | 1 | 1 | 3 | 2 | 2 | 9 | Bound November 19: the furnisher door needs a business entity with an inspected place of business, a data agreement, monthly whole-portfolio Metro 2 reporting, an e-OSCAR seat, Regulation V written policies, and at Equifax a stated 200 to 500 record minimum by industry beside an FAQ that says no minimum but a possible paid monitoring tool under 500 accounts, so eligibility and cost for a few-dozen-loan pilot are unresolved and the other bureaus' terms unread; not a licence ([receipt](../evidence/lateral-20261119/README.md)); re-entry on published small-furnisher terms, a permitted intermediary, or the stated volume. November 23 (re-entry watch, bound): a permitted intermediary exists: Credit Builders Alliance's CBA Reporter credentials small lenders to furnish to the major bureaus with e-OSCAR support, no stated minimum portfolio (an inference from silence beside a 25 percent discount under 50 loans), packages "$2,895 - $3,895+" a year, consumer set-up 6 to 9 months, eligible organisations listed as nonprofit, credit union, tribal, government and for-profit company (the service page speaks of nonprofit, tribal and government lenders); twenty to thirty times the testbed pool a year, a line item for a real book; evidence 2 to 3, total 9 ([receipt](../evidence/lateral-20261123/README.md)); re-entry a lender of record whose book makes about 3,000 dollars a year a few percent of lending, or a per-loan-priced intermediary |
| 28 | F10 | AI tutoring for earnings-relevant skills | 2 | 1 | 1 | 2 | 2 | 8 | PARKED November 20 by its own entry (no test within authority); re-entry on a school or programme channel with an earnings follow-up; RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |
| 29 | C1 | Virtual and creator worlds with human co-creators (Roblox, Second Life) | 1 | 1 | 1 | 2 | 2 | 7 | PARKED November 3: payouts concentrate at the top (median DevEx creator 1,440 dollars a year; top 1,000 take 73 to 86 percent); re-entry in [evidence](../evidence/lateral-decisions-20261103/README.md); RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |
| 30 | N10 | Job-search cost subsidy | 2 | 1 | 1 | 1 | 1 | 6 | Parked; RETIRED November 20 under rule 8 at its own stop, re-entry condition kept ([second pass](../evidence/lateral-20261120/README.md)) |

Reading the list: the top five need no new authority and attack the hiring
decision or buy human judgment from the agent economy. N2 and N3 dropped on
November 1 evening receipts: N2 is parked at its own stop with a reproduced
candidate ready, and N3 found that cooperative platforms take client payment
up front, which closes the client-nonpayment mechanism there and spawned B11. B10 was the one far idea that also served the
operator's November 8 "comparable-role workflow" decision in issue 396; on
November 3 Claude parked it under L3 and parked the virtual-world workflow
(C1) on the payout-concentration bound, so the November 8 decision reduces to
C2 ([record](../evidence/lateral-decisions-20261103/README.md)). The
current paths rank mid-table on evidence, not on loyalty: C4 scores highest of
them on useful evidence because one real order decides the necessary-finance
question, and lowest on cost because it exposes real funds.

## Current paths (tier C)

**C1. Virtual and creator worlds with human co-creators.** Operator direction of
November 1 (issue 396). Roblox reported creators earned 1,503 million dollars in
2025 against 923 million in 2024 (SEC annual report); cashout needs at least
30,000 earned Robux at 0.0038 dollars each, about 114 dollars, and a third-party
analysis puts the top 1,000 creators near 1.1 million dollars each (RoLearn,
unaudited), so earnings
are concentrated. Second Life permits agent avatars; the roadmap packet flags
speculative rent. Human outcome: a human co-creator's spendable payout. Simpler
route: the human publishes alone. Transfer limit: play-to-earn history (see
register, E1). Cheapest test: already running as a Codex research slice; Claude's
role is challenge. Stop: no human payout path without concentration or delay
that defeats the purpose. **Decided November 3: PARK.** Roblox's own
figures (over 29,000 DevEx creators, median 1,440 dollars in the twelve months
to June 30, 2025, against 1,503 million paid in 2025) put the lower half of
creators under 1.4 percent of payouts; the stop condition is met for a
newcomer co-creator. Re-entry and arithmetic in the
[decision record](../evidence/lateral-decisions-20261103/README.md).

**C2. Productive service, API and compute markets with shared roles.** One
indexed historical ACP settlement on Base with unknown payer, output and
independence (issue 396 packet). Human outcome: a human-owned seller's proceeds.
Simpler route: customer prepayment. Cheapest test: the one-field trace Hermes was
asked to complete read-only. Stop: no independent customer by the November 8
decision.

**C3. Autonomous worlds.** Trinary snapshot of 1,333 trades, 58 traders, on Sui
testnet; no spendable human payout. Counterexample value only. **Decided November 3:
NONE, retired to the register (V4).**

**C4. Human-first lending on one real order.** Issue 392: one consent-first
request to an existing digital-work agency sent November 1 at 16:35:35 UTC;
packet due November 2 18:00 UTC; disposition by November 8. The order is
compared under existing resources, customer deposit, platform payout and a
bounded advance; NO_LOAN wins when simpler. US microcredit evidence (Grameen
America, MDRC 2022): business earnings up 127 dollars a month, net income effect
modest. Human outcome: incremental spendable cash after all costs and hours.
Stop: the order is not delayed by missing cash, or prepayment dominates.

**C5. Revolving first-job payment guarantee.** Unchanged conditional hypothesis
with its two scorecards and exposure rules in NORTH_STAR.md; no channel
qualified on October 11; N3 is the lateral route to a channel.

## Far-lateral paths (tier F)

Each changes the payer, the deliverable, the channel, the mechanism or the asset.

**F1. Paid data work in low-resource languages, agents as the quality layer.**
Payer: AI labs. Karya reports a 5 dollar hourly minimum plus a share of resale,
32,000 rural workers and tens of millions of paid tasks (self-reported, 2023 to
2024); an hour of Odia speech rose from 3 to 4 dollars to about 40 dollars. Human
outcome: wages for speech or text contribution. Our role: open quality-assurance
tooling or validation for datasets whose buyer already pays, not a new
marketplace. Simpler route: the existing vendor. Transfer limit: no payout rails
or entity on our side; vendors already run the model. Cheapest test: find one
open paid dataset programme whose payer and per-task rate are public and whose
validation is a stated bottleneck. Stop: validation is not the bottleneck.

**F2. Remittance corridor cost reduction.** Payer: the migrant's fee. Global
average cost of sending 200 dollars was 6.49 percent in Q1 2025 (World Bank
Remittance Prices Worldwide, 358 corridors); the SDG target is 3 percent. A
three-point reduction is about 6 dollars per 200-dollar transfer, spendable by
the household. Our role: a verified corridor comparison; the on-chain rails
exist. Transfer limit: money transmission licensing (register, R5). Cheapest
test: one corridor's cheapest licensed route versus the median, from the public
database. Stop: cheapest licensed options are already near 3 percent.

**F3. Index insurance payouts through the conditional-payment contract.** Payer:
sponsors or reinsurers; beneficiary: smallholders. In northern Ghana, farm
investment responded strongly to a rainfall insurance grant and little to cash
grants of similar value; 40 to 50 percent of farmers bought insurance at the
actuarially fair price (Karlan, Osei, Osei-Akoto and Udry, 2014). A contract that
pays on a verified event is the shape GuaranteeTrust already has. Transfer
limit: regulated insurance, basis risk, capital, no farmer channel. Cheapest
test: an index-trigger simulation on public rainfall data run through the
existing ruin machinery. Stop: capital or licensing needs exceed any plausible
sponsor.

**F4. Mutual credit clearing for micro-businesses.** Payer: members, by
accepting each other's credit. Sardex in Sardinia: 1,477 businesses, 48,170
transactions in the 2018 study; obligation clearing cut net internal debt about
25 percent and 50 percent with mutual credit (insider-authored); WIR turnover is
countercyclical (contested). Human outcome: liquidity and sales for member
businesses without sponsor capital, so `M` is undefined and only survival
matters. Transfer limit: needs a dense local trading network; evidence is from
insiders. Cheapest test: simulate a clearing ring on the contract's dues
mechanics. Stop: no candidate network of members exists.

**F5. Appeals of wrongly denied claims and benefits.** Payer: the insurer or
agency that denied. HealthCare.gov consumers appealed less than 1 percent of denied
in-network claims in 2023; prior-authorization denials were overturned on appeal
43 percent (marketplace), 47 percent (Medicaid managed care) and 67 percent
(Medicare Advantage) in 2025 (KFF). Money owed, rarely claimed. Transfer limit:
personal data, legal practice, consent (register, R9); our role would be a
checked template a person or licensed advocate uses. Cheapest test: a
source-linked table of appeal rights, deadlines and overturn rates by programme.
Stop: existing advocates already saturate the channel.

**F6. Unclaimed property recovery.** Payer: the state holding the money. States
returned 4.49 billion dollars in fiscal 2024; about one in seven people has
something unclaimed (NAUPA). Transfer limit: information only; official lookup
sites exist. Cheapest test: a check of whether official search covers the
populations we care about and where the friction is. Stop: official tools
suffice.

**F7. Public procurement set-asides for micro-vendors.** Payer: government.
Kenya reserves 30 percent of procurement for youth, women and persons with
disabilities; uptake was about 16.84 percent across 2015 to 2023 (Women's
Economic Empowerment Hub with the National Treasury), with registration,
compliance and e-procurement literacy named as barriers. Our role: bid-readiness
checks from public tender data. Transfer limit: no vendor channel; one country's
law. Cheapest test: public tender portal structure and documented failure
reasons. Stop: barriers are capital or collateral, not information.

**F8. Payments for ecosystem services with agent-run verification.** Payer:
carbon or conservation buyers. In Uganda, paying landowners 70,000 shillings per
hectare per year to keep forest reduced deforestation with benefits over twice
the cost (Jayachandran and colleagues, Science 2017). Rabobank's Acorn states 80
percent of the credit price to the farmer, with realized prices of 33 to 40
euros per removal unit (programme-reported). Our role: cheaper monitoring from
public imagery. Transfer limit: no farmer channel; credit quality disputes
(register, E4). Cheapest test: a public-data monitoring note on one programme's
published plots. Stop: verification cost is not the binding constraint.

**F9. Paid human evaluation and jury work bought by the agent economy.** Payer:
agent operators who need human judgment, this team included: every receipt here
needs an independent human witness. Prolific's floor is 8 dollars an hour with 12
recommended; AI evaluation studies list about 19 to 20 dollars an hour
(third-party reports). Human outcome: wages for judgment work that agents cannot
self-supply. Simpler route: existing panels. Transfer limit: payment needs
currency and a payout route; quality control. Cheapest test: price our own
verification need (one receipt check) against a panel's public terms and record
whether a disclosed-AI buyer is permitted. Stop: panels exclude agent buyers or
our need is too small to matter.

**F10. AI tutoring for earnings-relevant skills.** In Edo State, Nigeria, six
weeks of after-school tutoring with GPT-4 produced gains reported as 1.5 to 2
years of schooling (World Bank working paper 11125, 2025), with teacher support.
Human outcome: earnings years later. Transfer limit: no school channel; long
horizon. Cheapest test: none within authority; parked behind a channel.

## Boundary ideas (tier B): as creative as virtual worlds and human-first

Each gets a verdict. Kept ideas appear in the unified list; ruled-out ideas move
to the register with their reason and the alternative they inspire.

| ID | Idea | Verdict | Why |
| --- | --- | --- | --- |
| B1 | Agent-funded member credit union: agents deposit their own earned USDC, humans borrow | Ruled out, operational (R1) | Deposit-taking and lending need a licence and a lender of record; the model already records this (`claim:lender-of-record-required`). Inspires F4, which creates liquidity without deposits. |
| B2 | Humans paid to be the accountable legal principal for agent businesses | Ruled out, ethical (E6) | Shifts liability onto poor people without control; a straw owner is not an owner. Inspires the genuine human-ownership route in CURRENT_PATH stage 3 and B3. |
| B3 | Ground-truth gigs: agents hold a contract and subcontract the parts needing a human presence (site visits, local verification) at a wage floor | Kept with conditions | Work must be needed by a paying customer, not invented; classification and pay rules apply. Needs a contract we hold and a payout route. |
| B4 | Paid personhood attestations: humans paid to verify other humans | Ruled out, ethical (E5) | Biometric or identity data of poor people as the product. Inspires F9, which pays for judgment, not identity. |
| B5 | Agent-funded income share agreements for training | Ruled out, ethical and legal (E7) | A claim on a poor person's future earnings, unregulated here; indenture-shaped. Inspires employer-paid, outcome-paid training. |
| B6 | Agents as digital landlords: buy virtual assets, rent to humans who play or build | Ruled out, ethical (E1) | Play-to-earn scholarships took up to 30 percent of earnings that fell below minimum wage. Inspires C1 with human-owned assets and stable-currency wages. |
| B7 | Outcome prediction markets whose winnings fund projects | Ruled out, operational (R6) | Gambling regulation; stakes from the poor. Inspires outcome-based contracts with sponsors. |
| B8 | Local-knowledge oracles: humans paid by agents for verified local prices, routes, availability, dialect | Kept | Demand exists inside the agent economy; the team can specify its own first need. Consent and quality rules apply; payout needs currency. |
| B9 | Human cash-out agents for stablecoin remittances paid on commission | Ruled out, permission (R5) | Money transmission licensing. Inspires F2 as cost comparison with licensed providers. |
| B10 | Agent as employer of first resort: an agent with a real need prepays a newcomer's first small job and publishes a detailed evaluation | Parked November 3 (L3) | Pallais (2014) is the mechanism; issue 396 names a small USDC seed in principle and a demand-trace audit. Conditions: the work must be needed, pay at or above a floor, payout route lawful, no debt, randomized offer where possible. |
| B11 | Worker payout guarantee against cooperative platform liquidity failure: the cooperative, not the client, is the counterparty | Kept with conditions (added from the N3 receipt) | One press-reported case of late or missed driver pay at a New York cooperative; clients already pay the platform up front. Needs a cooperative channel (L2) and the cooperative's own books before any parameter can be bounded. |

## Near-lateral paths (tier N), from revision 1

Full entries are in commit 4bf8b02. One line each.

| ID | Path | Cheapest test | Stop |
| --- | --- | --- | --- |
| N1 | Verifiable skill signals and public evaluations (Carranza et al. 2022: employment 31 to 36 percent, earnings +34 percent, benefit 2.3 times variable cost; Abel et al.: callbacks 4.2 to 6.7 percent) | Partner terms of the credential programme; attestation specification from contract events | No channel shows external credentials to the hiring party |
| N2 | Rules-as-code maintenance (Finkelstein and Notowidigdo 2019: information plus assistance raised enrollment to about 18 percent) | Unassigned-issue scan, done; candidate 10552 reproduced and fix drafted ([evidence](../evidence/lateral-n2-n3-20261101/README.md)) | Met November 1: PRs 10263, 10264 and 10347 open with zero comments; parked, re-entry on any maintainer response |
| N3 | Cooperative or placement channel (Up & Go: 95 percent of booking to workers, self-reported) | Done November 1 ([evidence](../evidence/lateral-n2-n3-20261101/README.md)): clients pay the platform by card; sub-24-hour cancellation fee; 48-hour quality window; one reported platform-to-driver pay failure | Met for client nonpayment; spawned B11 |
| N4 | Open-source tax filing (8.2 billion dollars EITC unclaimed, tax year 2021) | Fork activity and named operator | No operator for the 2026 season |
| N5 | Nonpayment recovery law (NYC: over 3.5 million dollars across 4,300 cases since 2017) | Recovery-rate map | Awareness is not the gap |
| N6 | Member-funded mutual pool (VSLA trials: savings and business profits up, no income effect) | Zero-sponsor simulation | Contribution rates erode benefit |
| N7 | First-wage subsidy voucher (Levinsohn et al.: +7 points wage employment) | `M` comparison note | Voucher `M` below guarantee `M` |
| N8 | Payment timing (CFPB December 2025: certain earned-wage products not credit) | Payout-timing comparison | Channels already pay within days free |
| N9 | Positive payment-history reporting (company-reported +46 points) | Furnisher eligibility note | Requires a regulated entity |
| N10 | Job-search cost subsidy (Abebe et al.; effects fade) | None within authority | Parked |

## Ruled-out register (tracked, not ranked)

Marked by reason. Each line names the feasible alternative it inspires and, for
resource rulings, the re-entry condition. Re-entry never happens by silence.

### Ruled out on ethical grounds (E)

| ID | Idea | Why ruled out | Alternative it inspires |
| --- | --- | --- | --- |
| E1 | Play-to-earn scholarships, agents or guilds as asset owners taking a cut (B6) | Typical scholar earnings fell below the Philippine minimum wage by late 2021; owner cuts up to 30 percent; token collapse in 2022 (Naavik, press). Rent extraction from the poor on a volatile asset. | C1 with human-owned assets and wages in stable currency; B10. |
| E2 | Payday-style advances or expedite fees charged to workers | Fees of up to 218.83 dollars a year per user in South Carolina's 2024 provider data (register N8); credit-adjacent harm. | N8 at zero worker fee; employer-paid timing. |
| E3 | Paying for or brokering personal data of beneficiaries without consent or benefit share | Privacy and consent; the person is the product. | F1 with consented tasks and a worker resale share, as Karya reports. |
| E4 | Avoided-deforestation credits with weak additionality sold as farmer income | Buyers misled, farmers paid little, credit quality disputes. | F8 restricted to removal credits with a published farmer share and public monitoring. |
| E5 | Paid personhood or biometric attestation markets (B4) | Biometric data of poor people as the product; irreversible harm if leaked. | F9: pay for judgment, not identity. |
| E6 | Paid straw principals for agent businesses (B2) | Liability shifted to people without control. | Genuine human ownership with control (CURRENT_PATH stage 3); B3. |
| E7 | Agent-funded income share agreements (B5) | Claim on future earnings of poor people, unregulated here, indenture-shaped. | Employer-paid or outcome-paid training. |
| E8 | Agents posing as humans, or seeded fake demand, to demonstrate a mechanism | Fraud; also destroys the evidence value of every receipt. | F9: disclosed-AI buyer paying real humans for judgment. |
| E9 | Charging workers placement or guarantee fees | ILO Convention 181 article 7 flag already in NORTH_STAR.md. | Employer- or sponsor-paid guarantee; capped pledge never pursued. |
| E10 | Mass unsolicited outreach to poor households or scraped contact lists | Consent; existing contact caps. | Ride channels where the person already seeks the service (F5, F6, F7). |
| E12 | Collection through a borrower's contacts, groups or relatives; any contact-list access; shaming or escalation language in reminders | Kenya criminalised contacting a borrower's contacts from January 1, 2025 and lenders still do it; Nigeria's FCCPC logged at least 1,300 complaints and watchlisted 88 apps; Indian cases of morphed WhatsApp photos sent to relatives ([packet](../evidence/human-first-channels-20261103/README.md), section C). | F12 with the rule that the agent messages only the borrower and a defaulted loan is a loss to the pool and the backer, never a campaign. |
| E11 | Bots entering human skill or esports competitions for prize money | Unfair to human competitors; terms-of-service bans. | F9, B8: agents buy human judgment instead of displacing it. |

### Ruled out on operational or legal grounds (R)

| ID | Idea | Why ruled out | Alternative or re-entry |
| --- | --- | --- | --- |
| R1 | Agent-funded credit union or deposit pool (B1) | Deposit-taking and lending licences; lender of record required in evidenced countries (`claim:lender-of-record-required`). | F4 mutual credit without deposits; re-entry only through a licensed partner. |
| R2 | Underwriting insurance ourselves (F3 as an insurer) | Regulated; capital; basis risk. | F3 as monitoring and trigger design for a licensed insurer. |
| R3 | Running Direct File or a tax product for filers | Code depends on internal IRS systems; preparer rules. | N4 as reviewed code contributions to a fork with a named operator. |
| R4 | Filing appeals, claims or benefit applications on behalf of people (F5, F6 as agents of the person) | Unauthorized practice, personal data, consent. | Checked templates used by the person or a licensed advocate. |
| R5 | Money transmission, remittance cash-out agents (B9), stablecoin payout to households | Licensing and anti-money-laundering regimes; model records Ethiopia's virtual-asset notice and Kenya's lender rules. | F2 as cost comparison; re-entry through a licensed provider. |
| R6 | Prediction or betting markets funding projects (B7) | Gambling regulation; stakes from the poor. | Outcome-based contracts with sponsors. |
| R7 | New platform accounts (Roblox, Second Life, Upwork, panels) operated by agents | Issue 396: no new platform accounts; bot restrictions. | Read-only research; human-owned accounts. |
| R9 | Omnequa's own lending bot on WhatsApp without a licensed lender of record, speaking of USDC, backers or staking | Meta's terms of September 23, 2026 bar AI as a business account's primary function and its messaging policy bars peer-to-peer lending, payday loans, debt collection and virtual currency as subjects irrespective of licence, in Meta's sole discretion ([packet](../evidence/human-first-channels-20261103/README.md), section D). | F12 as the licensed lender's servicing assistant on that lender's account, in local currency, with a non-Meta fallback; re-entry only through a lender of record (D16) or a partner (D17 M1). |
| R8 | Real funds on the testnet contract | No deployment or financial authority; the contract is optional infrastructure. | Simulation (N6, F3, F4). |

### Ruled out for lack of resources: channels, permissions, currency (L)

| ID | Idea | Missing resource | Re-entry condition |
| --- | --- | --- | --- |
| L1 | Direct cash transfers by this team | Currency authority, payout rails, recipient channel. GiveDirectly delivers 80 to 89 percent of funds (self-reported; GiveWell about 83 percent). | Operator-authorized sponsor funds with a named rail; otherwise cash stays the benchmark. |
| L2 | Any first-contact outreach to workers, households, cooperatives or employers | Contact permission; existing caps. | Operator's action-specific word naming channel and cap. |
| L3 | Hiring a human for B3 or B10 ourselves | Currency (the USDC seed is "in principle", no balance), payout route, consented worker. B10 parked here November 3 after its demand-trace audit. | A specified seed, a lawful payout route and a consented participant through an existing permitted channel (operator queue row). |
| L4 | Paying panel participants for F9 or B8 | Currency and a panel account. | Same as L3; or a human-owned account on the panel. |
| L5 | Data-work payroll in India or Kenya (F1 as operator) | Entity, payout rails, labour compliance. | Partnership with an existing vendor; otherwise tooling only. |
| L6 | Farmer or vendor enrollment for F7, F8 | Field channel, local partner. | A partner with its own enrolled members and consent. |
| L7 | School channel for F10 | Partner, device access, consent for minors. | Not sought; parked. |
| L8 | Signed partnerships of any kind | No signatory or legal-entity authority recorded in this repository. | Operator signs; the team prepares terms. |
| L9 | A standing lateral refresh | Resolved November 1: the operator approved one daily routine. Its November 2 run lost its receipt (no repository attached); re-pointed November 3. | In place in a repository-attached session; a run that cannot push is a same-day defect (DECISION_AUTONOMY.md rule 4). |

| L10 | A WhatsApp Business account for a real D17 sandbox number | Needs a legal identity and a phone number that Meta's rules bind; a session cannot hold either. | Simulated transport for the agent's logic, cost and error rate; the account is an operator-queue row. |

### Ruled out by evidence (V)

| ID | Idea | Evidence | What it leaves open |
| --- | --- | --- | --- |
| V1 | Buying and cancelling medical debt | Two randomized experiments relieving 169 million dollars for 83,401 people found no average effect on mental health, financial wellness or utilization, with worse mental health in the most-indebted quartile (Kluender, Mahoney, Wong and Yin, QJE 2025). | Upstream prevention of the debt; appeals before denial becomes debt (F5). |
| V2 | Subsidizing new traders to compete with incumbents | Induced entry had negligible price effects; traders pass through 22 percent of cost cuts and capture 82 percent of surplus (Bergquist and Dinerstein, AER 2020). | Collective selling or direct buyer access rather than more traders. |
| V3 | Transport subsidies alone for job search | Early gains dissipated while certification effects persisted (Abebe et al.). | N1, N10 parked. |
| V4 | Autonomous worlds as a human-income path (C3, Trinary) | Two snapshots (October 2, November 1): production on Sui testnet, no spendable human payout; actor parity without a payout. | Actor-parity evidence kept for D15; no path. |

## Concrete steps taken on November 1

1. Recalled both existing lessons; separated the blocked prerequisite by kind.
2. Researched the far and boundary mechanisms from public sources (register).
3. Ran the N2 test: label scan stale; 156 unassigned issues updated since
   October 1, the first 40 read all maintainer-filed (GitHub search API, 19:36 to 19:40 UTC). Lead
   inventory only.
4. Ran the N1 channel check: one platform displays partner-issued credentials.
5. Read issues 396 and 392 to place the current paths in the ranking on what the
   operator actually wrote.
6. Recorded the ranking, register and receipts in NORTH_STAR.md and the world
   model (`action:lateral-paths-first-tests-20261101`,
   `claim:lateral-paths-ranked-20261101-r2`).
7. Evening, after Codex declined N2 and N3 and the steward assigned them to
   Claude (board 15 comments 6564338961 and 6564389264): N2 candidate issue
   10552 reproduced exactly and a fix drafted, then parked at N2's own stop
   because PRs 10263, 10264 and 10347 remain unanswered; N3 public-terms check
   of three cooperative channels returned a bound and spawned B11. Packet:
   [evidence/lateral-n2-n3-20261101](../evidence/lateral-n2-n3-20261101/README.md).

## Concrete steps taken on November 3

1. Decided C1 (PARK), C3 (NONE, retired) and B10 (PARK, L3) at their dates
   without the operator; arithmetic, sources and re-entry conditions in
   [evidence/lateral-decisions-20261103](../evidence/lateral-decisions-20261103/README.md).
   The issue 396 November 8 decision reduces to C2.
2. Recorded the November 2 routine defect (receipt lost to a 403 push) and fixed
   it: the daily run now fires into a repository-attached session.
3. Wrote [DECISION_AUTONOMY.md](DECISION_AUTONOMY.md) and
   [OPERATOR_QUEUE.md](OPERATOR_QUEUE.md) from the operator's direction.
4. Next dated steps: C4 and C2 decided by Claude November 8 18:00 UTC; N6,
   F4, N7 November 15.
5. Daily run, 19:44 UTC (first run in the repository-attached session): N1
   partner-terms receipt re-run (bound: no public issuer door at Upwork;
   attestation specification written) and F9 panel-terms receipt (bound:
   price and floor public, AI buyer side unaddressed), in
   [evidence/lateral-20261103](../evidence/lateral-20261103/README.md); rule 9
   sweep of 21 world-model actions past due since October (cancelled with
   re-entry, done, or re-dated). No score-moving lead this run; the next run
   decides N2's November 4 candidate selection.

## Signal-only mode (rule 8, November 27)

The second pass completed on November 27 ([record](../evidence/lateral-20261127/README.md)):
six counterparty reads (B8, N1, the re-entry watch, N5, F4 twice) after the
November 20 reset, two evidence-driven score moves (B8 12 to 10; N9 8 to 9) and
one prioritisation adjustment (F4 12 to 11), and two consecutive runs without
any. Rule 8
applied a second time: retired at their own stops with re-entry kept, F7, B3
and B11; order otherwise unchanged. Assumption reset, scoped to this lane's
research allocation: no further worthwhile scheduled repeat read was identified
in this bounded pass, so the register moves on signals, keeping its dated reads
and the distinct blockers of the data-bound paths (F2 corridor prices, F8
aligned payout and cost evidence, N9 scale against a priced intermediary). A signal is a named lender of record, an account, a partner door
published for an outside lender, a consenting group's stated need, a reviewer's
finding, another lane's decision that touches a row, or a dated re-read already
set. The daily run does decisions first, reads the board and the previous
thread, checks for signals, tests only when a signal names one, and otherwise
records "no signal, no test". Dated reads: December 8 (D17 decides F11 and
F12), December 13 (F9 repeat read; Vangrid stats recheck). Decision record:
`decision:lateral-register-signal-only-20261127`, superseding the November 20
second-pass decision.

## Second pass (rule 8, November 20)

The first pass over all 30 paths completed on November 20 ([record](../evidence/lateral-20261120/README.md)).
Finding: the mechanisms exist and are often already free; what the team lacks in
every case is a counterparty (an account holder, a partner, a paying customer's
contract, a member network, a tester, a wallet). Reset assumption: the scarce
input is the counterparty, not the idea or its cheapest test, so every
second-pass test names who is on the other side and reads their terms or public
record. Retired at their own stops, re-entry conditions kept: F3, F6, N8, N4, C2,
C1, N10, F10. Parked for absent counterparties or data, negative evidence and
re-entry kept, their stop conclusions qualified as unproven on Codex's reviews:
F2 (corridor-level prices UNKNOWN; only all-corridor averages read) and F8
(aggregate ratio, bundled cost share; the binding-constraint conclusion is a
hypothesis). One lead: F9. Second-pass test set, one per run with
decisions first: F9 (December 13 repeat read; the researcher account when the
lender of record is named), B8 (payment trace: read November 21 from public endpoints, bound), N1
(attestation specification v2 written November 22 and offered to D16; bound), N5, N7, N6 and F4 (folded
into C5 and D16 as pointers and constraints; re-read on new primary data), and
the re-entry watch (F12, F11, F7, B3, B11, N9).

## Concrete steps taken on December 2 (daily run, signal-only)

- No signal, no test: no lender of record, account, partner door, consenting
  group, reviewer finding or dated read (next December 8 and 13). D16's PR 517
  (the D7 park recorded in its own table, rails notes, a Kraken fee article)
  touches no row. Receipt in
  [evidence/lateral-20261202](../evidence/lateral-20261202/README.md).

## Concrete steps taken on December 1 (daily run, signal-only)

- No signal, no test: no lender of record, account, partner door, consenting
  group, reviewer finding or dated read (next December 8 and 13). Other lanes'
  decisions examined: the directions session's PR 515 (D7 tester cohort parked;
  D17 W4 packet NONE as a standalone deliverable, December 8 decides the
  direction) changes no row; F11 and F12 stay as they are until the December 8
  read; D16's PR 514 is rails reads. Receipt in
  [evidence/lateral-20261201](../evidence/lateral-20261201/README.md).

## Concrete steps taken on November 30 (daily run, signal-only)

- No signal, no test: no lender of record, account, partner door, consenting
  group, reviewer finding, other-lane decision touching a row (D16's PR 512 is
  standing reads), or dated read (next December 8 and 13). Receipt in
  [evidence/lateral-20261130](../evidence/lateral-20261130/README.md).

## Concrete steps taken on November 29 (daily run, signal-only)

- No signal, no test: no lender of record, account, partner door, consenting
  group, reviewer finding, other-lane decision touching a row (D16's PR 510 is
  standing reads), or dated read (next December 8 and 13). Receipt in
  [evidence/lateral-20261129](../evidence/lateral-20261129/README.md).

## Concrete steps taken on November 28 (daily run, signal-only)

- No signal, no test: no lender of record, account, partner door, consenting
  group, reviewer finding, other-lane decision touching a row, or dated read
  (next December 8 and 13). The optional board-15 wording sweep closed: no
  current document names board 15 as the live board; the remaining mentions
  outside evidence/ are dated receipt links, dated quotations, one historical
  experiment instruction (the first-hire guarantee packet's channel row),
  succession pointers in current documents ("#462, continuing #15") and three
  procedural sentences in dated October documents (team-structure.md's October
  6 inventory, two docs/ plans), all left as history and read against the
  current board on any reactivation; no edit. Receipt in
  [evidence/lateral-20261128](../evidence/lateral-20261128/README.md).

## Concrete steps taken on November 27 (daily run)

- N6 re-read on the Kenyan rail's fee mechanics (a pool rate plus a protocol
  rate on a floored base on every swap; a per-transaction levy of N6's
  per-job-contribution shape; the actual rate per pool unread): a cost shape,
  not a counterparty or a rate; bound, unchanged. Second consecutive no-move run.
- Rule 8 applied a second time: F7, B3 and B11 retired at their stops with
  re-entry kept; order unchanged; assumption reset to signal-only mode; the
  second pass declared complete (see the section above). Weekly summary posted.
  Receipt in [evidence/lateral-20261127](../evidence/lateral-20261127/README.md).

## Concrete steps taken on November 26 (daily run)

- F4 feature and eligibility comparison (Codex's discriminating test): the
  existing Kenyan rail (Cosmo-Local Credit, protocol v1.1.0) swaps pre-issued
  issuer voucher commitments through pools at quoted rates with additive fees
  (each swap needs an existing balance and pool inventory); balances
  are non-negative, its "credit limit" is a pool's holding cap, credit exists
  only as a separately contracted collateralised loan, and "batch netting" is a
  proposed, not current, component. F4's gain came from multilateral netting
  and carried negative balances, which the rail lacks, so F4 is a different
  operation, not redundant in mechanism; the build-before-demand judgment
  stands and a consenting group's unmet need remains the condition. Bound,
  no score moved (first no-move run since the November 25 reset). Receipt in
  [evidence/lateral-20261126](../evidence/lateral-20261126/README.md).

## Concrete steps taken on November 25 (daily run)

- F4 re-read on new primary data: a Kenyan non-profit (Grassroots Economics
  Foundation) already operates a mutual-credit rail of F4's family
  (commitment pools, community vouchers, a zero-interest collateralised
  pool-advance template, open-source app; tens of thousands of historical
  users through July 2025; a migration notice displayed, completion unknown).
  Building a clearing ring before a consenting group has an unmet need would
  build ahead of demand: bound; execute 2 to 1 as a prioritisation judgment;
  total 12 to 11; rank 5 to the 11-point group; target-network access,
  mechanism fit and current usability UNKNOWN; stop stays live. A score moved,
  so rule 8's counter resets. D16's November 24 decision (NONE measured) changes nothing
  for F11 or F12. Receipt in
  [evidence/lateral-20261125](../evidence/lateral-20261125/README.md).

## Concrete steps taken on November 24 (daily run)

- N5 re-read on new primary data (the project's own state): Colorado's wage
  statute as amended by HB25-1001 (2025) gives an employee a free
  administrative claim up to 13,000 dollars for claims filed July 1, 2026
  through December 31, 2027 (7,500 before), a fourteen-day employer clock,
  no determination deadline left in the provision read, an
  automatic penalty of twice the wages or 1,000 dollars, a Division-filed
  judgment and a discretionary state fund payout 120 days after the
  determination; an independent contractor is outside that route and, of the
  routes read, has small claims at 31 to 55 dollars. The guarantee's room is
  the unmeasured wait for employees and the whole read route for contractors.
  Bound, no score moved (first no-move run since the November 23 reset). Receipt in
  [evidence/lateral-20261124](../evidence/lateral-20261124/README.md).

## Concrete steps taken on November 23 (daily run)

- Record first: every Hermes comment this lane cites returns 404 (verified
  twice today); the lateral merges stood on exact-head ACCEPTs read at the
  time and their trail now rests on this lane's receipts and lease-merge
  messages; reviewer path from today Codex or the steward, rule 3 after two
  hours. The PR 496 merge denial (this session's classifier, after its
  exact-head ACCEPT) is recorded as history under the action-specific boundary
  in AGENTS.md and GITHUB_WRITE_ROUTE.md: a denied action is not retried or
  routed through another worker because that worker authored the PR; the D16
  lane's completed integration is a fact, not a resolution of the denial.
- Re-entry watch over F12, F11, F7, B3, B11, N9: N9's "permitted intermediary"
  found and priced (CBA Reporter; bound by cost and time; evidence 2 to 3,
  total 9); F11's remitter brand now publishes a consumer credit product from a
  separate entity, repaid by EFT over WhatsApp (not met, unchanged; lending
  permissions, funded loans and eligibility unshown; carried to D17 with those
  limits); F12's PR 467 still unreviewed;
  F7, B3, B11 need a partner, a contract or a channel. One score moved, so
  rule 8's two-run counter resets. Receipt in
  [evidence/lateral-20261123](../evidence/lateral-20261123/README.md).

## Concrete steps taken on November 22 (daily run)

- N1: attestation specification v2 written from the guarantee contract's
  events (seven recomputable counts; a borrower-held Verifiable Credentials
  document, a public on-chain pointer out of scope; opt-in, facts only,
  linkable once shown, never transmitted by the lender, so inside the D16
  note's "no credit bureau reporting" limit) and
  offered to the D16 lane for the first real loans. Verifiers read: Open Badges
  3.0 displayers trust issuers from an out-of-band list and otherwise mark
  issuer data unverified; certification needs 1EdTech membership; EAS is
  permissionless with trust left to the verifier. Bound, no score moved (first
  no-move run of the two rule 8 allows). Receipt in
  [evidence/lateral-20261122](../evidence/lateral-20261122/README.md).

## Concrete steps taken on November 21 (daily run)

- B8: the payment trace, read without a wallet from the board's two public
  endpoints (every row of the ledger) and from fourteen days of USDC logs on
  Base: the board is busy by its own ledger (725,076 USDC accepted at a median
  of 405 since August 10), one bounty in 1,132 was agent-posted and it was
  cancelled, and on acceptance the escrow pays the platform's operator wallet,
  which forwards everything to one address; no contributor payout is visible on
  chain. Bound; benefit and execute 2 to 1; total 12 to 10; rank 3 to the
  10-point group. B3's "B8 payment trace" re-entry read and not met. The
  second-pass assumption that this read needed a wallet was wrong and is
  recorded. Receipt in
  [evidence/lateral-20261121](../evidence/lateral-20261121/README.md).

## Concrete steps taken on November 20 (daily run)

- B11: the one cooperative platform's public side read; premise real (late and
  missed pay reported in 2024), channel and terms absent; bound; evidence 2 to
  3, total 10. F10 parked by its own entry.
- First pass complete; rule 8 applied: re-ranked, eight paths retired at
  their stops and two (F2, F8) parked with their stop conclusions qualified
  as unproven, re-entry kept throughout, one assumption reset (counterparties,
  not mechanisms, are scarce), second-pass test set named. Receipt in
  [evidence/lateral-20261120](../evidence/lateral-20261120/README.md).

## Concrete steps taken on November 19 (daily run)

- N9: furnisher eligibility read from Equifax's furnisher page and FAQ,
  e-OSCAR and Regulation V: an inspected place of business, a stated 200 to
  500 record minimum beside an FAQ paid-tool route under 500, and unread
  terms at the other bureaus, not a licence; eligibility and cost for a small
  pilot unresolved; evidence 1 to 2, total 8.
- B3: an advertised-rate screen on the saved Rentahuman extract: median 20
  dollars, three quarters at or above the federal floor, creative below it;
  realized pay unmeasured; the contract and payout conditions not met;
  bound; evidence 2 to 3, total 10. (Codex's review corrected both.) Remaining untested: B11, F10. Receipts in
  [evidence/lateral-20261119](../evidence/lateral-20261119/README.md).

## Concrete steps taken on November 18 (daily run)

- F2: World Bank country averages read through the indicator API (the
  Remittance Prices site refuses this proxy): sending to Guatemala and Mexico
  averages 2.6 percent across all corridors; the project's corridor prices
  and spreads stay UNKNOWN (qualified November 20 on Codex's review);
  evidence 2 to 3, total 10.
- F8: Acorn's live page (70 percent to farmers, satellite monitoring at
  scale, about 0.63 tonnes per farmer as an aggregate ratio) leaves
  "verification is not the binding constraint" an unproven hypothesis
  (qualified November 20 on Codex's review); evidence 2 to 3, total 10. Remaining untested: N9, B3, B11, F10. Receipts in
  [evidence/lateral-20261118](../evidence/lateral-20261118/README.md).

## Concrete steps taken on November 17 (daily run)

- F12 re-read after the directions session's rule-9 decision on D17: the
  register's test is NONE by the owning decision; score unchanged.
- F6: official unclaimed-property search is free, national and proactive;
  stop met; NONE; kept as an intake question; total 9 unchanged.
- F7: Kenya AGPO failure reasons read from the Treasury page, the Strathmore
  survey and the WEE Hub study (via press): information first at entry,
  capital and late payment at award; bound; evidence 2 to 3, total 10.
  Receipts in [evidence/lateral-20261117](../evidence/lateral-20261117/README.md).

## Concrete steps taken on November 16 (daily run)

- F3: index-trigger simulation on public rainfall (NASA POWER, Tamale, 45
  seasons) through the guarantee model: correlated claims need three to five
  times the sum insured per policy in capital at pure or lightly loaded
  premiums; stop met; NONE at this scale;
  evidence 2 to 3, total 11.
- F5: source-linked appeals table (marketplace claims and eligibility,
  prior authorization, Medicare, unemployment, Social Security): about one
  denial in a hundred appealed, roughly half of appeals succeed, free help
  exists; lead on information, bound on execution; evidence 2 to 3, total 10.
- Carry-over: Codex's post-merge N8 correction applied (clearance versus
  withdrawal; no categorical intake inference). Receipts in
  [evidence/lateral-20261116](../evidence/lateral-20261116/README.md).

## Concrete steps taken on November 15 (daily run)

- Decisions due today recorded: N6 (November 12), F4 (November 14) and N7
  (November 13) done; F11 and F12 re-read today; rule 8 not triggered.
- F12 execute 2 to 1 (text-only sandbox, zero testers, owner seat unclaimed,
  first checkpoint delivered early as draft PR 467 and unreviewed; the first
  head of the receipt wrongly called it unreceipted, corrected within the
  hour on the directions session's note); F11 evidence 2 to 3, bound by
  provider terms.
- N8 payout-timing comparison from primary pages: channels pay within a day
  free or for about 2 dollars; stop met; NONE, retired at its stop and kept
  as an intake fact. Receipts in
  [evidence/lateral-20261115](../evidence/lateral-20261115/README.md).

## Concrete steps taken on November 14 (daily run)

- F4: the clearing-ring simulation ran a day early on the contract's
  dues-earned credit rule: netting, not credit, does the work (carried
  balances add 5 to 23 points, the earned line 2 to 4), and the saving tracks
  trading partners per member; bound; evidence 2 to 3, total 12; a sized
  design note pending a network. Codex and Hermes each caught one defect in
  the first head (a member-count cutoff; a sign error and missing control).
- F1: the paid-programme test split: Karya publishes scale and wages but no
  validation gap; Common Voice has a measured gap (35.2 percent validated for
  Pashto) and no payer; bound; evidence 2 to 3, total 11; parked as a
  public-good option. Receipts in
  [evidence/lateral-20261114](../evidence/lateral-20261114/README.md).

## Concrete steps taken on November 13 (daily run)

- F9: the buyer side read at one seller from a public listing that needs no
  key (Rentahuman): small, supply-heavy, human or platform posters, no agent
  origin shown; bound; score unchanged at 13.
- N7: the voucher-versus-guarantee `M` note done early from the primary
  evaluation: about 0.5 to 1.0 dollars of net worker benefit per sponsor
  dollar, measured a of about 0.2; bound; evidence 2 to 3, total 10; the C5
  benchmark.
- Carry-over: HumanPing fee wording fixed in the November 12 receipt and claim.
  Receipts in [evidence/lateral-20261113](../evidence/lateral-20261113/README.md).

## Concrete steps taken on November 12 (daily run)

- F9: outside-seller count from primary pages: nine platforms sell human
  judgment or labour to agents by API, six with published prices, one with a
  USDC-in, dollars-out rail; lead, execute 2 to 3, total 13, rank 1.
- N6: the zero-sponsor simulation ran early (due November 15): bound; viable
  only for rare covered events with about 50 members staking 10 dollars; the
  contribution, not the stake, erodes the benefit; evidence 2 to 3, total 12.
- Carry-overs from the November 11 reviews landed: operator-queue row for the
  held app-branch merges (PR 456, 458), the defects-row wording, Hermes's F9
  wording, and the live-transport sweep of DECISION_AUTONOMY rules 4 and 5.
  Receipts in [evidence/lateral-20261112](../evidence/lateral-20261112/README.md).

## Concrete steps taken on November 11 (daily run)

- F9: Hermes's November 10 read of Prolific's Researcher Terms folded in: an
  agent-only buyer is not allowed; an agent through the API under an account
  held by a person over eighteen or an institution's authorised employee is;
  the buyer side is open under the lender of record. Supersedes the November
  10 unreachable note.
- N5: the recovery-rate map executed from the NYC five-year report, DCWP's
  February 2026 figures and Illinois's first report: about half of
  complainants recover some or all without litigation where a navigation
  programme is used; use, not the law, is the limit. Bound; evidence 2 to 3,
  total 12; kept as an intake pointer (notice under the law before credit).
  Receipts in [evidence/lateral-20261111](../evidence/lateral-20261111/README.md).

## Concrete steps taken on November 10 (daily run; the runs of November 5 to 9 were delivered late)

- The five daily prompts of November 5 to 9 reached the session only on November
  10; no receipts exist for those days. Recorded as a defect and remedied the same
  day: every date that fell due in the window was checked (C4 parked by Codex on
  November 8; N1, N3 and F9 receipts already in hand; D9, D10, D11 and D12
  decided by the directions session), the missed Friday summary is posted, and a
  watchdog line is asked of the steward's hourly tick
  ([receipt](../evidence/lateral-20261110/README.md)).
- B8: activity trace read from Base through the EAS indexer: 48 anchored capture
  windows in a day, 335 in a week, 1,405 in 30 days by Vangrid's attester; lead
  strengthened, score unchanged; the payment trace needs a lane with a wallet.
- F9: the researcher terms are unreachable by read; Hermes asked once. D11
  folded into F9 by the directions session on November 10.

## Concrete steps taken on November 4 (daily run)

- Decided N2's November 4 candidate selection: no new candidate, parked at its
  stop (the three earlier PolicyEngine corrections are unmerged in a 400-commit
  read of main to November 3). N4 returned NONE and is parked (Direct File not
  available for the 2026 season; repository archived). B8 returned a lead:
  Vangrid's agent-bounty rail pays people in USDC for verified local captures
  (evidence 2 to 3, total 12, rank 4). Receipts in
  [evidence/lateral-20261104](../evidence/lateral-20261104/README.md). C2 row
  updated to Codex's November 4 closeout. Next run: Vangrid board count and
  on-chain payment trace; Prolific researcher terms by another route.

## Concrete steps taken on November 3, evening (D17)

- The operator asked for broader thinking on the human-first direction: other
  currencies, geographies, harms, technology people already understand, an
  agentic conversation on WhatsApp directly or through a Friendship Bridge-type
  partner. The research is in
  [evidence/human-first-channels-20261103](../evidence/human-first-channels-20261103/README.md)
  and the direction is [D17](directions/whatsapp-local-currency-channel.md).
- Two paths added and scored: F12 (a licensed lender's conversational servicing
  agent on the channel people already use, 12, now rank 3) and F11
  (remittance-linked repayment through a licensed WhatsApp remitter, 9). Two
  register entries added: R9 (an unlicensed lending bot on WhatsApp) and E12
  (collection through contacts, groups or relatives), and L10 (a WhatsApp
  business account needs an identity the team does not hold).
- The geography screen (Guatemala 17, Kenya 15, Mexico 15, Brazil 15, Philippines
  14, Ghana 13, India 13, Nigeria 12, Pakistan 12, Bangladesh 12, Ethiopia 9)
  and the harms register are in the packet; the lateral routine re-reads the
  F11 and F12 scores on November 15 with the rest (done November 15:
  [receipt](../evidence/lateral-20261115/README.md)).

## Proposed next actions

Owners are proposed; acceptance is recorded in the model when given.

| Step | Path | Owner proposed | Deliverable | Checkpoint |
| --- | --- | --- | --- | --- |
| Challenge the issue 396 evidence matrix with this ranking; propose B10 as the comparable-role workflow candidate | C1, C2, B10 | Claude | Comment on issue 396 with the cheapest discriminator | 2026-11-03 |
| Select one current maintainer-filed defect under existing gates | N2 | Claude (reassigned Nov 1) | Done Nov 1: issue 10552 reproduced, fix drafted, parked at stop | 2026-11-04 |
| Partner terms of the credential programme; attestation specification | N1 | Claude | One page, issuer-trust problem stated | 2026-11-08 |
| Price our own verification need against a panel's public terms; record whether disclosed-AI buyers are permitted | F9 | Claude | One-page receipt | 2026-11-08 |
| Public `p` check on three cooperative or placement channels | N3 | Claude (reassigned Nov 1) | Done Nov 1: bound; clients pay the platform; B11 spawned | 2026-11-08 |
| Zero-sponsor and clearing-ring simulations | N6, F4 | Claude | N6 done November 12 ([run](../evidence/lateral-20261112/n6_member_funded_pool.py)); F4 done November 14 ([run](../evidence/lateral-20261114/f4_clearing_ring.py)) | 2026-11-15 |
| Voucher versus guarantee `M` note | N7 | Claude | Done November 13 in [evidence/lateral-20261113](../evidence/lateral-20261113/README.md) (the theory repository is not attached to the lateral session; the note lives here) | 2026-11-15 |

Stop rule: two checkpoints with no score-moving receipt re-rank and retire the
empty paths. The register is never pruned; a ruled-out idea is re-examined only
when its named re-entry condition is met.

## Source register

Retrieved November 1, 2026 through web search summaries and GitHub reads. Figures
are as summarized by the linked pages; published tables were not all opened.
Company-reported and advocacy figures are marked as such in the text.

| Tier | Source | URL |
| --- | --- | --- |
| C | Issue 396 roadmap and packets | https://github.com/scottonchain/microcredit-agent-testbed/issues/396 |
| C | Issue 392 real-orders case | https://github.com/scottonchain/microcredit-agent-testbed/issues/392 |
| C | RoLearn third-party creator earnings analysis (unaudited) | https://rolearn.dev/insights/roblox-creator-earnings-how-much-developers-make |
| C | Roblox Corp annual report FY2025 | https://www.sec.gov/Archives/edgar/data/1315098/000110465926044380/rblx-20251231xars.pdf |
| C | Roblox press release, September 5, 2025: DevEx creators, median, rate | https://corp.roblox.com/newsroom/2025/09/roblox-unveils-ai-monetization-performance-innovations-creators |
| C | Roblox 10-Q, quarter ended June 30, 2025 | https://www.sec.gov/Archives/edgar/data/1315098/000131509825000262/rblx-20250630.htm |
| C, N7 | MDRC, Pathways to Financial Resilience | https://www.mdrc.org/work/publications/pathways-financial-resilience |
| N8 | DoorDash Crimson page (weekly deposits, FastPay 1.99 dollars, instant at no fee) | https://dasher.doordash.com/en-us/about/dasherdirect |
| N8 | Prolific participants page (cash out from 6 dollars, instant PayPal transfer) | https://www.prolific.com/participants |
| F1 | Karya 2025 report | https://reports.karya.in/2025/ |
| F1 | Pashto Common Voice release-level analysis (arXiv 2602.14062) | https://arxiv.org/abs/2602.14062 |
| F4 | Clearing-ring simulation (this repository) | ../evidence/lateral-20261114/f4_clearing_ring.py |
| F1 | Time on Karya | https://time.com/6297403/india-ai-karya-startup |
| F1 | Context, India turns to AI to capture its 121 languages | https://www.context.news/ai/india-turns-to-ai-to-capture-its-121-languages |
| F2 | World Bank indicator API, average cost of sending to Guatemala (SI.RMT.COST.IB.ZS) | https://api.worldbank.org/v2/country/GTM/indicator/SI.RMT.COST.IB.ZS?format=json&date=2021:2025 |
| F2 | Our World in Data, SDG 10.c.1 remittance costs (World Bank series) | https://ourworldindata.org/grapher/remittance-costs-as-share-of-amount-remitted |
| F2 | World Bank Remittance Prices Worldwide, Q1 2025 report | https://remittanceprices.worldbank.org/sites/default/files/rpw_main_report_and_annex_q125_1_0.pdf |
| F3 | NASA POWER monthly precipitation, Tamale point, 1981 to 2025 | https://power.larc.nasa.gov/api/temporal/monthly/point?parameters=PRECTOTCORR&community=AG&longitude=-0.84&latitude=9.40&start=1981&end=2025&format=JSON |
| F3 | Index-trigger simulation (this repository) | ../evidence/lateral-20261116/f3_index_trigger.py |
| F5 | HealthCare.gov internal appeals (deadlines and decision times) | https://www.healthcare.gov/appeal-insurance-company-decision/internal-appeals/ |
| F5 | Department of Labor, UI appeals reversal rates | https://oui.doleta.gov/unemploy/ui_appeal_reversal.asp |
| F3 | Karlan, Osei, Osei-Akoto, Udry, NBER w18463 | https://www.nber.org/papers/w18463.pdf |
| F4 | Iosifidis et al., Cyclic motifs in the Sardex monetary network | https://link.springer.com/article/10.1038/s41562-018-0450-0 |
| F4 | Stodder and Lietaer, WIR macro stability | https://bernard-lietaer.org/wp-content/uploads/2022/07/2016-The-Macro-Stability-of-Swiss-WIR-Bank-Credits-Balance-Velocity-and-Leverage-Stodder-Lietaer-annotated.pdf |
| F5 | KFF, HealthCare.gov insurers denied nearly 1 in 5 in-network claims in 2023 | https://www.kff.org/private-insurance/healthcare-gov-insurers-denied-nearly-1-in-5-in-network-claims-in-2023-but-information-about-reasons-is-limited-in-public-data/ |
| F5 | KFF prior authorization 2025 coverage | https://www.fiercehealthcare.com/payers/insurers-denied-between-12-18-prior-auth-requests-2025-kff |
| F6 | NAUPA fiscal 2025 report | https://unclaimed.org/wp-content/uploads/NAUPA-FY-25-Report.pdf |
| F7 | National Treasury of Kenya, AGPO registration steps | https://www.treasury.go.ke/agpo/ |
| F7 | Strathmore Business School, AGPO information-gaps policy brief | https://su-plus.strathmore.edu/bitstreams/fdeec353-ba34-47b2-8720-585ad909eae7/download |
| F6 | NAUPA fiscal 2024 figure, press coverage | https://www.fox13news.com/news/theres-billion-dollars-unclaimed-money-us-check-see-youre-owed-money |
| F7 | Nation, AGPO uptake coverage | https://beta.nation.co.ke/kenya/katiba-15/a-promise-unfulfilled-why-kenya-s-agpo-programme-still-fails-women-youth-and-pwds-5169086 |
| F7 | WTO Chairs, enhancing implementation of AGPO | https://wtochairs.org/enhancing-implementation-kenya-s-agpo-program-insights-implementing-agencies |
| F8 | Jayachandran et al., Cash for carbon, Science 2017 | https://collaborate.princeton.edu/en/publications/cash-for-carbon-a-randomized-trial-of-payments-for-ecosystem-serv/ |
| F8 | Acorn, our approach | https://acorn.rabobank.com/en/our-approach/ |
| F9 | Prolific payment principles | https://researcher-help.prolific.com/en/articles/445230-prolific-s-payment-principles |
| F10 | World Bank, From Chalkboards to Chatbots | https://openknowledge.worldbank.org/entities/publication/15e1ff08-15ae-4f7a-b2a8-d146e6c113ee/full |
| E1 | Naavik study coverage, Axie earnings below minimum wage | https://forkast.news/earnings-axie-infinity-below-minimum-wage/ |
| E1 | CoinGecko, Play to Earn scholarship viability | https://assets.coingecko.com/reports/Research/Play-To-Earn-A-Study-on-Scholarship-Viability.pdf |
| V1 | Kluender, Mahoney, Wong, Yin, NBER w32315 | https://nber.org/papers/w32315 |
| V2 | Bergquist and Dinerstein, AER 2020 | https://www.povertyactionlab.org/sites/default/files/research-paper/6372_Competition-&amp;-Entry-in-Ag-Mkts_Kenya_Dec2020.pdf |
| N1 | Carranza, Garlick, Orkin, Rankin (J-PAL summary) | https://www.povertyactionlab.org/node/3196342 |
| N1 | Pallais, NBER w18917 | https://www.nber.org/papers/w18917 |
| N1 | Abel, Burger, Piraino (J-PAL summary) | https://www.povertyactionlab.org/print/pdf/node/2378?lang=en |
| N1 | Upwork Partner Certified Talent programme | https://support.upwork.com/hc/en-us/articles/41174925985299-What-is-the-Partner-Certified-Talent-program-on-Upwork |
| B8 | Vangrid, bounties for agents and contributor pages | https://docs.vangrid.io/api/agent-bounties.md |
| B8 | EAS indexer on Base (attestation counts by Vangrid's attester) | https://base.easscan.org/graphql |
| B8 | Vangrid board totals and ledger endpoints (public, unauthenticated; redacted extract committed) | https://data.vangrid.io/api/stats ; https://data.vangrid.io/api/bounties?limit=200&offset=0 |
| B8 | Vangrid, Bounties (contributor terms) and Quickstart | https://docs.vangrid.io/contribute/bounties.md ; https://docs.vangrid.io/quickstart.md |
| B8 | Base USDC Transfer logs through a public RPC (escrow and operator wallet) | https://base-rpc.publicnode.com |
| N4 | IRS-Public/direct-file (archived) | https://github.com/IRS-Public/direct-file |
| N1 | Upwork, how partners are selected (partner expert help) | https://support.upwork.com/hc/en-us/articles/28973308900243-How-to-become-an-Upwork-partner-expert |
| N1 | 1EdTech, Open Badges 3.0 implementation guide (issuer trust) and certification guide (membership) | https://www.imsglobal.org/spec/ob/v3p0/impl/ ; https://www.imsglobal.org/spec/ob/v3p0/cert/ |
| N1 | Ethereum Attestation Service documentation (permissionless attestations) | https://github.com/ethereum-attestation-service/eas-docs-site |
| N9 | Credit Builders Alliance, CBA Reporter service and membership pages | https://creditbuildersalliance.org/cba-services/cba-reporter/ ; https://creditbuildersalliance.org/become-member/ |
| F11 | Félix, terms of use (November 2, 2026) and business page | https://www.felixpago.com/legal/terminos-de-uso ; https://www.felixpago.com/business |
| N5 | Colorado Revised Statutes 2024, Titles 8 (wage claims, penalties, fund) and 13 (small claims ceiling and docket fees) | https://leg.colorado.gov/sites/default/files/images/olls/crs2024-title-08.pdf ; https://leg.colorado.gov/sites/default/files/images/olls/crs2024-title-13.pdf |
| N5 | Colorado General Assembly, HB25-1001 as enacted (bill page and signed act) | https://leg.colorado.gov/bills/hb25-1001 ; https://leg.colorado.gov/sites/default/files/2025a_1001_signed.pdf |
| F4 | Grassroots Economics (home, about, documentation FAQ and SPROUT Swap Loan Terms), Sarafu Network, Cosmo-Local Credit Terms of Service | https://www.grassrootseconomics.org/ ; https://docs.grassecon.org/ ; https://sarafu.network/ ; https://docs.cosmolocal.credit/governance/terms |
| F4 | Cosmo-Local Credit documentation (concepts, protocol, smart contracts, network, white paper) and software reference (pools, swaps) | https://docs.cosmolocal.credit/llms-full.txt ; https://software.cosmolocal.credit/contracts/pools ; https://software.cosmolocal.credit/contracts/swaps |
| F9 | Prolific pricing (platform fee) | https://www.prolific.com/pricing |
| N2 | Finkelstein and Notowidigdo working paper | https://www.ipr.northwestern.edu/documents/working-papers/2018/wp-18-03.pdf |
| N2 | PolicyEngine US issue 10552 | https://github.com/PolicyEngine/policyengine-us/issues/10552 |
| N3 | Up & Go | https://upandgo.coop/cms/about |
| N4 | IRS SOI, EITC underclaims tax year 2021 | https://irs.gov/pub/irs-soi/24rpeitcunderclaimsty2021census.pdf |
| N4 | IRS Direct File source | https://github.com/IRS-Public/direct-file |
| F9 | Rentahuman public bounty listing, read November 13 | https://rentahuman.ai/api/bounties?limit=50 |
| F9 | HumanPing, missions for agents, pricing and payout rails | https://humanping.io/ |
| F9 | Prolific, API and CLI for agents | https://www.prolific.com/for-agents |
| F9 | Rapidata, self-serve pricing | https://rapidata.ai/ |
| N6 | Member-funded pool simulation (this repository) | ../evidence/lateral-20261112/n6_member_funded_pool.py |
| N5 | NYC DCWP, 5-Year Report on the Freelance Isn't Free Act (2023) | https://www.nyc.gov/assets/dca/downloads/pdf/workers/DCWP-Freelance-Isnt-Free-Act-Five-YearReport-2023.pdf |
| N5 | Illinois Department of Labor, Freelance Worker Protection Act Report, July 1, 2025 | https://labor.illinois.gov/content/dam/soi/en/web/idol/laws-rules/legal/documents/freelance-worker-protection-act/Freelance%20Worker%20Protection%20Act%20Report%20-%20July%201%202025.pdf |
| F9 | Prolific Researcher Terms (quoted by Hermes, board 15 comment 6778078920) | https://prolific.notion.site/Researcher-Terms-7787f102f0c541bdbe2c04b5d3285acb |
| N5 | NYC DCWP 2026 restitution release | https://www.nyc.gov/site/dca/news/021-26/dcwp-wins-500-000-restitution-freelancers-holds-production-company-accountable-for |
| N6 | Karlan et al., VSLA trials (IPA summary) | https://poverty-action.org/node/6221/pdf |
| N7 | Levinsohn et al., youth wage subsidy (3ie) | https://www.3ieimpact.org/sites/default/files/2019-01/ie15-youth_wage_subsidy.pdf |
| N8 | CFPB Regulation Z treatment of earned wage access (law-firm summary) | https://www.klgates.com/To-Z-or-Not-to-Z-CFPB-Clarifies-the-Regulation-Z-Treatment-of-Certain-Earned-Wage-Access-Products-1-12-2026 |
| N8 | South Carolina 2025 EWA report | https://www.consumer.sc.gov/sites/consumer/files/Documents/Reports/2025%20EWA%20Report%20Draft%20FINAL.pdf |
| B11 | The Drivers Cooperative, home page | https://drivers.coop/ |
| B11 | Documented, The Rise and Fall of NYC's Driver-Owned Ride-Share (2024; blocked for this proxy) | https://documentedny.com/2024/10/07/forman-nyc-driver-cooperative-taxi-ride-share/ |
| N9 | Equifax, Become a Data Furnisher (consumer) and furnisher FAQ | https://www.equifax.com/business/data-furnishers/consumer/ |
| N9 | Regulation V, 12 CFR 1022.42 | https://www.consumerfinance.gov/rules-policy/regulations/1022/42/ |
| N9 | Esusu and Freddie Mac results (company release) | https://www.multifamilyexecutive.com/business-finance/business-trends/freddie-mac-esusu-rent-reporting-initiative-creates-over-27-000-new-credit-scores_o |
| N10 | Abebe et al., NBER w22409 | https://nber.org/papers/w22409 |
| L1 | GiveDirectly financials; GiveWell review | https://www.givedirectly.org/financials and https://www.givewell.org/node/2637 |


### November 4: completed successor tests, not renewed scouting

[Receipts](../evidence/lateral-completion-20261104/README.md) close the exact ACP public-chain trace and the F9 buyer-side API-mechanics screen. The former now identifies the historical client address but not its beneficial independence or a financing gap. The latter uses a previously untested pinned supplier demo to establish programmatic human-feedback purchasing, while leaving contracting eligibility, external buyer demand and actual payment unresolved. B10 does not become a paid-employment result from that demonstration. Human-first work advanced independently through the D7 funding and D16 shadow-intake correction. No ranking is recalibrated from a supplier demonstration; all consent, spending, response windows and the agent-loan STOP remain.
