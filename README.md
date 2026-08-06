# swap-receipts

**Verifiable receipts and public transparency logs for cryptocurrency swap services.**

Status: draft. The specification is being written in the open.

## The problem

Custodial swap services can expose users to quote, settlement, and selective-treatment
disputes. Publicly verifiable receipts would give users and monitors evidence beyond
screenshots or reputation reports.

## The idea

This draft adapts RFC 6962-style transparency logs to swap-service receipts.

A service that adopts the standard:

1. **Signs an order receipt.** The draft receipt covers the quote, amounts, service-side addresses, and settlement. The proposed signature set is Ed25519 plus ML-DSA-65.
2. **Appends receipts to an RFC 6962-style transparency log** and publishes signed checkpoints. Verifiers that retain or independently witness checkpoints can test inclusion and append-only consistency.
3. **Publishes a signed canary** that verifiers can check for freshness.

A user gets one command:

```
receipt-verify <receipt.json> --log https://service.example/log
```

The planned verifier checks signatures, log inclusion, checkpoint consistency, and canary freshness. A failed check identifies a verification problem; interpreting its cause still requires the receipt, checkpoints, and service context.

## What this changes

* Receipt alteration becomes detectable when the verifier has the signed receipt and a trusted key.
* Split-view or removed-log behavior can be detected when checkpoints are retained or witnessed independently.
* Reviewers and aggregators can audit a service's log instead of taking its word.
* Operators can publish evidence about the orders their implementation records.

## What this does not do

This is an audit layer, not an escrow. It cannot prevent theft, prove off-log events,
or establish who caused a failed settlement. It does not replace atomic swaps. Key
distribution, checkpoint witnessing, log availability, and receipt completeness are
part of the threat model that the draft still needs to specify.

## Reference implementation

A version of the receipt and transparency-log design is implemented in
[Umbra](https://github.com/beepboop2025/umbra-xmr-bridge). This repository's stated
goal is to extract the design into a vendor-neutral specification, standalone Rust
crate, and verifier CLI; those items remain planned deliverables below.

## Planned deliverables

1. **Specification with test vectors.** Wire format, signing rules, log structure, checkpoint format, canary rules, verification algorithm. CC0.
2. **`swap-receipts` Rust crate and `receipt-verify` CLI**, published on crates.io.
3. **Integration guide, threat model, adoption kit** for existing services.

## For swap service operators

If you run a service and would consider adopting this once the spec exists, open an issue or reach out. Adoption interest, even informal, directly shapes whether this gets funded and what the integration guide prioritizes.

## License

CC0 1.0 Universal. See [LICENSE](LICENSE).
