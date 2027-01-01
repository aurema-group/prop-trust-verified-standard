# Sepolia Testnet Proof of Concept — 1 January 2027

On 1 January 2027, the PTVSAPRISInjector contract — the v1 deployment of the PTVSClaimInjector family — was deployed on the public Sepolia testnet and executed a complete injection cycle as a **testnet proof of concept**. This is not a production deployment.

- Contract: https://sepolia.etherscan.io/address/0xa1c7c5a0a017E780292c9a829319F51372526880
- Deployment transaction: https://sepolia.etherscan.io/tx/0x9dd823968bc69ab9ded0e7a38c3ff6e6d60b53b03c0c524846b647840bb6d2f3
- Injection transaction (executeParametricTrigger): https://sepolia.etherscan.io/tx/0x5e550dfdd7b4c8eb7f26de74fb0835c3605953793701756c52e82163356bea3f

A synthetic, unsigned QFER (Qualified Forensic Evidence Record) with no real asset behind it was hashed, and its SHA-256 — bf691d8bf1d3e297798345b8e7a4dcbe449bb5a4419786af4d498c1e308d925d — was written on-chain through a PTCE-authorized trigger; the emitted YieldRatingAdjusted event carries exactly that hash, and the stored state read back independently matched (rating 2, circuit breaker false, PTCE nonce 0 → 1). The full technical note is published by the Physical Forensics Oracle Initiative: https://forensics-oracle.org/news/ptvsclaiminjector-sepolia-testnet-proof-of-concept/

## Reproducibility

The contract as committed in this repository does not compile as-is against a single OpenZeppelin version (two interfaces are declared inside the contract body, and the v4 ReentrancyGuard import path is mixed with the v5 Ownable constructor spelling). The proof of concept was compiled from a local build copy only — interfaces hoisted to file level byte-identical, OpenZeppelin pinned at 4.9.6, solc 0.8.26, no logic change. The repository source was not modified. The build copy and its compilation artifact accompany this record (PTVSAPRISInjector.build.sol and PTVSAPRISInjector.artifact.json in this folder).

## Blocking findings before any real-value environment

Two audit findings are **blocking** before any real-value environment (acceptable only for this synthetic testnet proof of concept):
1. The ECDSA signature does not bind escrow, policy or beneficiary parameters.
2. The signature is recovered over a raw digest, without personal_sign domain separation.

Governance of the standard: PropTrust Association (in formation, Zug, Switzerland). The official PTCE registry is https://registry.proptrust-association.ch/.
