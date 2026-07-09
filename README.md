# swap-receipts

**Verifiable receipts and public transparency logs for cryptocurrency swap services.**

Status: draft. The specification is being written in the open. A [Monero CCS proposal](https://github.com/beepboop2025/umbra-xmr-bridge/blob/main/docs/ccs-proposal-draft.md) to fund the work is in preparation.

## The problem

When you swap XMR for BTC through an instant exchanger, you are trusting a black box. If it quotes one rate and settles another, keeps your deposit, or quietly starts seizing funds for some class of users, you cannot prove any of it. You cannot even prove you were quoted a rate at all. Every exit scam in this space has worked because there was no public record to check against.

Reputation threads are the only defense today. They are anecdotal, they arrive after the money is gone, and they cannot distinguish a cheated user from a lying one.

## The idea

Certificate Transparency solved this exact problem for TLS certificates. Nobody has applied it to swap services. This project does.

A service that adopts the standard:

1. **Signs a receipt for every order.** The receipt covers the quote, the amounts, the addresses involved on the service side, and the settlement. Signatures are ed25519 plus ML-DSA-65, so receipts stay verifiable in a post quantum world.
2. **Appends every receipt to an RFC 6962 transparency log** and publishes signed checkpoints. The service cannot rewrite history or show different users different logs without producing cryptographic evidence against itself.
3. **Publishes a canary** and fails loud rather than silent.

A user gets one command:

```
receipt-verify <receipt.json> --log https://service.example/log
```

It checks the signatures, checks inclusion in the log, and checks log consistency. If the service cheated, the verification fails and the receipt itself is the evidence.

## What this changes

* Selective cheating becomes detectable. Omitting or altering a receipt breaks the log's consistency proofs.
* A service that goes rogue leaves a public, timestamped evidence trail.
* Reviewers and aggregators can audit a service's log instead of taking its word.
* Honest services get a way to prove they are honest, which today they simply do not have.

## What this does not do

This is an audit layer, not an escrow. It does not stop a service from stealing; it makes theft provable and attributable. It does not replace atomic swaps; it covers the custodial instant exchangers people actually use every day, where atomic swaps do not reach. The threat model document will spell out the boundaries precisely.

## Reference implementation

The scheme is running in production inside [Umbra](https://github.com/beepboop2025/umbra-xmr-bridge), a cross chain bridge, live at [umbra-xmr.com](https://umbra-xmr.com). You can create an order and verify its receipt against the public log today. The work funded by the CCS proposal extracts that code into a vendor neutral spec, a standalone Rust crate with no backend dependencies, and the verifier CLI above.

## Planned deliverables

1. **Specification with test vectors.** Wire format, signing rules, log structure, checkpoint format, canary rules, verification algorithm. CC0.
2. **`swap-receipts` Rust crate and `receipt-verify` CLI**, published on crates.io.
3. **Integration guide, threat model, adoption kit** for existing services.

## For swap service operators

If you run a service and would consider adopting this once the spec exists, open an issue or reach out. Adoption interest, even informal, directly shapes whether this gets funded and what the integration guide prioritizes.

## License

CC0 1.0 Universal. See [LICENSE](LICENSE).
