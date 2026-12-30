# entropa-public

**On crates.io from this repository:** [`entropa-core`](https://crates.io/crates/entropa-core) up to 0.1.5 and [`entropa-node`](https://crates.io/crates/entropa-node) 0.1.5.

This repository holds the early versions of two packages on [crates.io](https://crates.io). Versions 0.1.2 to 0.1.5 of both were published from here by GitHub Actions with crates.io Trusted Publishing (no stored tokens); 0.1.0 and 0.1.1 were uploaded by hand. `entropa-core` 0.2.0 and the newer crates (`entropa-winsec`, `entropa-egress`, `entropa-witness`, `entropa-approvals`) are built from [entropa-gate](https://github.com/aimozart/entropa-gate); their first upload was by hand.

## What the crates are for

- **`entropa-core`**: post-quantum (PQC) signatures (ML-DSA, NIST FIPS 204, checked byte for byte against the official NIST test vectors), canonical hashing, and a verifiable, append-only chain of signed blocks. It is a pure, offline library.
- **`entropa-node`**: a mempool and a proposer-selection and consensus engine built on `entropa-core`.

## History (the design in these crates is historical)

Entropa began in 2026 as a post-quantum, tamper-evident network for recording what AI agents do, built as a small blockchain-style chain. These two crates are that first design, published for anyone to use or learn from. The project later moved to a simpler, stronger design: a signed, append-only Merkle log that separate witnesses can sign, with no consensus network. That work is [entropa-gate](https://github.com/aimozart/entropa-gate) (Apache-2.0); it is not published from this repository. An early node build from it ([0.2.0](https://github.com/aimozart/entropa-gate/releases/tag/node-v0.2.0), Linux x86_64, with checksums, not signed with a release key) is on its releases page.

## How the current project works
https://entropa.space/method

## Licence

The crates are published under the MIT licence (`LICENSE-MIT`). Not FIPS-validated; the NIST test vectors prove correctness against the standard's reference values, not certification. Provided as is, no warranty, use at your own risk.
