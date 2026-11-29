# CryptoVerifier Test Categories

## Overview

CryptoVerifier is being developed around a set of controlled cryptographic validation tests designed to evaluate observable TLS behavior, policy enforcement, interoperability, and post-quantum readiness.

The categories below describe the major areas of testing currently under development.

## TLS Protocol Tests

This test category is intended to evaluate which TLS protocol versions are accepted or rejected by a target environment.

Potential validation goals include:

- Confirming expected TLS versions are supported
- Confirming deprecated or disallowed TLS versions are rejected
- Identifying unexpected protocol fallback behavior
- Comparing observed protocol behavior with expected policy

## Cryptographic Group and Key Exchange Tests

This test category is intended to evaluate how cryptographic groups and key exchange mechanisms behave during TLS negotiation.

Potential validation goals include:

- Confirming expected groups are available
- Observing negotiated key exchange behavior
- Testing whether disallowed groups are rejected
- Identifying unexpected negotiation outcomes

## Hybrid Post-Quantum Tests

This test category is intended to evaluate environments using hybrid classical and post-quantum cryptographic mechanisms.

Areas of current interest include:

- Hybrid key exchange involving ML-KEM
- Expected hybrid negotiation behavior
- Classical-only negotiation attempts
- Hybrid versus classical fallback behavior
- Policy enforcement during post-quantum migration

## Policy Enforcement Tests

This test category is intended to evaluate whether cryptographic policy is enforced during protocol negotiation.

Examples may include:

- Attempting to use policy-disallowed parameters
- Testing unsupported cryptographic groups
- Testing deprecated protocol configurations
- Verifying rejection behavior
- Comparing expected and observed policy enforcement

## Negative Tests

Negative testing intentionally introduces unsupported, malformed, unexpected, or policy-disallowed conditions.

The goal is to determine whether the system under test rejects unexpected behavior safely and consistently.

Negative testing may include:

- Invalid or unexpected TLS parameters
- Unsupported cryptographic groups
- Disallowed protocol versions
- Invalid `key_share` behavior
- Negotiation conditions expected to fail

## Classical-Only Negotiation Tests

This test category is intended to evaluate environments expected to support hybrid post-quantum operation by attempting classical-only negotiation.

Potential findings may include:

- Classical-only negotiation rejected as expected
- Classical fallback accepted according to policy
- Unexpected classical fallback
- Inconsistent hybrid enforcement

## Interoperability Tests

Cryptographic modernization often involves multiple implementations, operating systems, libraries, applications, and network components.

Interoperability testing can help identify differences in how those environments negotiate or enforce cryptographic behavior.

## Crypto-Agility Tests

Crypto-agility testing focuses on the ability of an environment to adapt as cryptographic requirements change.

Potential areas of evaluation include:

- Changes in supported cryptographic groups
- Policy-driven configuration changes
- Migration between classical and hybrid mechanisms
- Response to deprecated algorithms or protocols
- Readiness for future cryptographic transitions

## Validation Outputs

Potential validation outputs may identify:

- Expected behavior
- Configuration findings
- Policy enforcement findings
- Interoperability findings
- Post-quantum readiness findings
- Crypto-agility and modernization considerations

## Project Status

CryptoVerifier is under active development.

Test coverage, automation, supported environments, cryptographic mechanisms, and result formats may evolve as the project matures.
