# clavesight

Open-source tools for building an inventory of cryptography, with a focus on
readiness for post-quantum cryptography.

## Background

The public-key algorithms in common use today (RSA, elliptic-curve
cryptography and Diffie-Hellman) are expected to be broken by a sufficiently
large quantum computer. Encrypted traffic recorded now could be decrypted at
that point, so migration to post-quantum algorithms such as ML-KEM and ML-DSA
needs to begin well in advance. Migration is a multi-year effort, and the
first step is an accurate inventory: which systems use which algorithms, and
which of them cannot be upgraded.

## Repositories

| Repository | Description |
|---|---|
| [clavesight](https://github.com/clavesight/clavesight) | Reports the asymmetric cryptography used by servers, clients and machines, and identifies systems that are not ready for post-quantum cryptography. Output is available as text, HTML, JSON or a CycloneDX CBOM (Cryptography Bill of Materials). [Latest release](https://github.com/clavesight/clavesight/releases/latest) |

## Principles

- **Self-contained.** Each tool is a single executable with no database,
  runtime or installation step, and can be run from removable media or a
  network share.
- **Readable output.** Reports are written for the people responsible for
  acting on them, not only for cryptography specialists.
- **Configurable policy.** Findings are assessed against a policy that can be
  inspected and changed. The default policy classifies algorithms vulnerable
  to quantum attack as non-compliant.
- **Standard formats.** Results can be exported as a CycloneDX CBOM for use
  with other tools.

## Licence

Released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
