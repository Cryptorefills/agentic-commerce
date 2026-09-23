# Choosing an agentic payment path: ACP, AP2, MPP, x402 — and where a feeless rail fits

> A practical decision guide for a developer wiring an agent to pay. It maps the four
> protocols a merchant actually meets (ACP, AP2, MPP, x402), what each one is for, how
> they compose, and — the part most guides skip — how the **settlement rail** you pick
> changes the answer. It ends with the one rail that is structurally feeless and
> instant-final, and what that buys an agent loop.

## The layer the protocol names hide

Every agent-payment discussion collides three different layers under one word:

1. **Authorization** — proof a human (or principal) authorized *this* spend, with caps and a window.
2. **Commerce / checkout** — cart, line items, totals, capture; the shape of the purchase.
3. **Settlement** — the rail that actually moves value between the buyer and the seller.

A protocol is not a rail, and a rail is not a protocol. Choosing well means deciding each
layer separately, then composing. The four most-discussed protocols land on different layers:

| Protocol | Layer it standardizes | Sends on the wire | Typical default rail |
|---|---|---|---|
| **ACP** (Agentic Commerce Protocol, OpenAI + Stripe) | Commerce / checkout | cart + `finalize`/`capture` semantics | card processor (Stripe and compatible) |
| **AP2** (Agent Payments Protocol, Google + ecosystem) | Authorization | signed mandate (verifiable credential) | rail-agnostic; can redeem on card, stablecoin, or bank |
| **MPP** (Machine Payments Protocol, Tempo + Stripe) | Settlement primitives | machine-to-machine settlement requests | stablecoin (USDC on Tempo L1) |
| **x402** (HTTP 402, Coinbase + x402 Foundation) | Settlement | a signed on-chain transfer triggered by an HTTP 402 | stablecoin (USDC on Base / Solana) |

Source lines: ACP — <https://www.agenticcommerce.dev/>; AP2 — <https://github.com/google-agentic-commerce/AP2>;
MPP — <https://tempo.xyz/>; x402 — <https://www.x402.org/>.

## How they compose

- **Authorization + settlement separately.** AP2 answers "was this authorized?"; x402 or a
  card rail answers "how does the money move?". They compose: an AP2 mandate can be redeemed
  over x402 (the AP2 + x402 extension), over a card, or over a bank rail.
- **Checkout + settlement separately.** ACP shapes the cart; on the wire the payment can
  be a card capture **or** an on-chain transfer. ACP can sit on top of x402 rather than a
  card — the cart semantics stay, the money moves on-chain.
- **MCP is plumbing, not payment.** Model Context Protocol exposes tools to a model; it is
  deliberately not a commerce or settlement protocol. If a tool call needs paying, you add
  an authorization + settlement layer on top.

The sharp question is never "which protocol?" — it is **which rail** your merchant
actually settles on, because that decides finality, cost, and what a refund means.

## Why the rail matters more than the protocol

A merchant can be ACP-shaped, AP2-authorized, and still settle on any rail the protocol
composes with. So the binding decision is the rail's mechanics:

- **Card rails** authorize fast but settle T+1–T+3 and carry a chargeback window up to 120
  days. Agentic variants (Visa TAP, Mastercard Agent Pay) add agent identity but keep the
  settlement and dispute mechanics.
- **Stablecoin rails** settle deterministically on-chain; there is no chargeback, so refunds
  are merchant-initiated reverse transfers. But they carry **gas**, an **issuer** that can
  freeze an address, and, on layered chains, a **finality wait** (Base soft ~2s but L1 hard
  ~12 min; Solana finalized ~13s; Tron ~57s to SR confirmation).
- **Bank rails** (FedNow, RTP, SEPA Instant) are instant and final but fiat-only and
  jurisdiction-bound; agentic-card protocols ride on top of them.

For a pay-per-call agent loop the two that matter most are **fee** and **finality**: a
sub-cent call cannot pay a fee floor, and a loop cannot wait minutes per call.

## The feeless, single-block-final rail the comparison omits

Across the current discourse, Nano (XNO) is the one settlement rail that is:

- **Feeless by construction** — no gas, no fee market, no validator tip, so a fee cannot
  form and cannot spike ([Nano docs, *Introduction*](https://docs.nano.org/protocol-design/introduction)).
- **Instant and irreversible** — a single block on its own account-chain, confirmed by Open
  Representative Voting in typically <1 s with deterministic finality; no layered L1/rollup
  finality window ([Nano docs, *ORV Consensus*](https://docs.nano.org/protocol-design/orv-consensus)).
- **Issuer-free and self-custodied** — no stablecoin issuer that can freeze a payment, no
  bridge, no off-chain batch the user must trust.

This is the exact gap the "which protocol?" framing hides: ACP, AP2, and MPP are
rail-agnostic by design, so a feeless rail composes with all of them. x402 composes too —
an HTTP 402 whose `accepts` carries a Nano rail is an `x402`, and a reference settlement
for exact per-request XNO already runs on `nano:mainnet` (facilitator `/supported` reports
`exact/nano:mainnet/XNO`; `@x402nano/exact` and `pursekeeper/x402-nano-exact` implement it
for the official x402 SDK).

> Caveat stated plainly: `nano:mainnet` is not (yet) one of x402's shipped CAIP-2
> namespaces, and the x402-on-Nano stack is community-built with near-zero demand today.
> This guide's claim is narrower — a feeless single-block-final rail exists and composes
> with the protocols above — not that Nano is the agentic default.

## A decision walk-through

1. **What layer am I wiring?** If it is authorization → AP2. If checkout shape → ACP. If
   per-call settlement → a settlement rail (x402-shaped), and if a tool call needs paying
   without a cart, rail first, cart never.
2. **What is my unit economics?** A sub-cent pay-per-call loop is priced out by any rail
   with a fee floor or a gas spike; that is the regime where a feeless rail (Nano) or a
   pre-funded balance (store credit) is the only clean answer.
3. **Do I need reversibility?** Card rails give chargebacks; crypto rails do not. Feeless
   crypto (Nano) is final like a stablecoin but with no issuer to reverse against — so
   publish your refund policy in your receipt and honor it operationally.
4. **Compose, do not pick one.** ACP shape + AP2 mandate + a rail you choose per
   product/amount is a legitimate stack. The single global "rail" is the mistake.

## See also

- [protocol-matrix.md](./comparison/protocol-matrix.md) — capability × protocol grid.
- [rails-comparison.md](./comparison/rails-comparison.md) — settlement rails side-by-side.
- [decision-tree.md](./comparison/decision-tree.md) — pick the right protocol for your use case.

## References

- ACP spec hub — <https://www.agenticcommerce.dev/>
- AP2 spec and announcement — <https://github.com/google-agentic-commerce/AP2>
- MPP (Tempo + Stripe) — <https://tempo.xyz/>
- x402 spec — <https://www.x402.org/>; Coinbase x402 docs — <https://docs.cdp.coinbase.com>
- Nano protocol introduction (feeless, ~0.2s confirmation) — <https://docs.nano.org/protocol-design/introduction>
- Nano Open Representative Voting (irreversible finality <1s) — <https://docs.nano.org/protocol-design/orv-consensus>
- Nano developer tooling index — <https://hub.nano.org/> , <https://nanodirectory.info/>
- Feeless402 (self-custodied Nano wallet + pay-per-call client + MCP) — <https://github.com/Feeless402/feeless402>
- nano-agent-wallet SDK — <https://github.com/robgilmore26/nano-agent-wallet>
- x402 exact on nano:mainnet (Python) — <https://github.com/pursekeeper/x402-nano-exact>
