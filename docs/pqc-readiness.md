# Post-Quantum Readiness

## Purpose

CryptoVerifier is being developed to help organizations evaluate whether TLS environments are prepared for the transition from classical cryptography toward hybrid and post-quantum cryptographic mechanisms.

The goal is to validate observable cryptographic behavior during real protocol negotiation rather than relying only on configuration settings or vendor documentation.

## Hybrid Cryptographic Environments

Post-quantum migration is expected to involve periods where classical and post-quantum mechanisms operate together.

CryptoVerifier development includes test design for hybrid TLS environments where classical cryptography and post-quantum key establishment are used together.

Current areas of interest include hybrid key exchange involving ML-KEM.

## Readiness Validation

PQC readiness testing may include validation of:

- Whether expected hybrid cryptographic groups are available
- Whether hybrid key exchange is negotiated when expected
- Whether classical-only negotiation is accepted or rejected according to policy
- Whether unsupported or disallowed cryptographic parameters are rejected
- Whether TLS behavior matches expected migration policy
- Whether systems demonstrate crypto-agility required for future cryptographic changes

## Classical Fallback

A system may support post-quantum or hybrid cryptography while still permitting classical-only negotiation.

CryptoVerifier is being developed to help identify how systems behave when classical-only negotiation is attempted.

This can help organizations understand whether fallback behavior aligns with expected security policy and transition requirements.

## Negative Testing

PQC readiness cannot be established only by confirming that a successful hybrid handshake is possible.

Testing may also include intentionally unsupported, malformed, or policy-disallowed negotiation attempts to determine whether the system rejects unexpected cryptographic behavior appropriately.

## Crypto-Agility

Post-quantum migration is not only about deploying a specific algorithm.

Organizations also need the ability to adapt cryptographic configurations, protocols, policies, and implementations as standards and requirements evolve.

CryptoVerifier is intended to support evaluation of this broader crypto-agility posture.

## Validation Perspective

The CryptoVerifier validation approach focuses on observable protocol behavior.

The objective is to answer questions such as:

- What cryptographic mechanism was actually negotiated?
- Was hybrid key exchange used?
- Was classical fallback permitted?
- Were disallowed parameters rejected?
- Did observed behavior match expected policy?

## Project Status

CryptoVerifier is under active development.

Supported post-quantum test cases, cryptographic mechanisms, interoperability scenarios, and reporting capabilities may evolve as standards and implementations mature.
