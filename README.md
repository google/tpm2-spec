# tpm2-spec

`tpm2-spec` is a pure, executable Lean 4 formal model of the Trusted Computing
Group (TCG) *Trusted Platform Module 2.0 Library* Specification, **Version 185**
(Part 1 Architecture, Part 2 Structures, Part 3 Commands), with end-to-end
scenarios and machine-checked theorems.

## Overview

- **Pure formal model (`TPM/`)**: Zero-dependency Lean 4 state-transition model
  (`step : State → Event → State × Option Response`) over an abstract
  `CryptoOps` interface, covering 111 non-deprecated TPM 2.0 v185 commands and
  40 active algorithms and curves.
- **Machine-checked theorems (`TPM/Theorems/`)**: Formal proofs of core TPM
  properties including DRBG freshness, PCR replay soundness, monotonic clock
  behavior, error framing, startup gating, and policy-backed `TPM2_Unseal`.
- **Wire format (`TPM/Codec.lean`)**: Pure Lean 4 encoding and decoding for
  Part 2 structures and Part 3 command and response buffers.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for instructions on how to contribute.

## License

This project is licensed under the Apache License, Version 2.0. See
[LICENSE](LICENSE) for details.

## Disclaimer and Security

This is not an officially supported Google product.

Eligibility for the [Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security) is determined by the [Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules).
