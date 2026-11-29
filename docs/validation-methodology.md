# CryptoVerifier Validation Methodology

## Purpose

CryptoVerifier is being developed to independently validate cryptographic behavior in TLS environments.

The objective is not simply to determine whether encryption is enabled, but to determine whether the cryptographic behavior observed during testing matches expected security policy, protocol configuration, and modernization requirements.

## Validation Approach

CryptoVerifier is being developed to apply controlled test cases against a target TLS environment and observe the resulting protocol and cryptographic behavior.

The validation process generally follows this model:

1. Define the expected cryptographic behavior or policy.
2. Execute controlled TLS test cases against the target environment.
3. Observe the protocol behavior and negotiated cryptographic parameters.
4. Compare observed behavior with the expected policy or configuration.
5. Identify validation results, inconsistencies, or modernization findings.

## Types of Validation

Current development and test design areas include:

### TLS Protocol Validation

Testing whether supported and disallowed TLS protocol versions behave as expected.

### Key Exchange and Group Validation

Evaluating cryptographic groups and key exchange behavior during TLS negotiation.

### Policy Enforcement Testing

Testing whether cryptographic parameters that should be disallowed are rejected appropriately.

### Negative Testing

Using intentionally invalid, unsupported, or policy-disallowed test conditions to evaluate whether expected protections are enforced.

### Post-Quantum and Hybrid Testing

Evaluating hybrid TLS key exchange behavior involving post-quantum mechanisms such as ML-KEM.

### Classical-Only Negotiation Testing

Testing whether environments intended to support hybrid post-quantum operation behave appropriately when classical-only negotiation is attempted.

## Observed Behavior

The CryptoVerifier validation approach focuses on externally observable cryptographic behavior.

Depending on the test case, observations may include:

- TLS protocol negotiation
- Cryptographic group selection
- Key exchange behavior
- Acceptance or rejection of test parameters
- Negotiated security parameters
- Policy enforcement behavior
- Hybrid versus classical negotiation outcomes

## Validation Results

Observed behavior can be evaluated against expected cryptographic policy or configuration.

Potential results may include:

- Expected behavior observed
- Unexpected configuration behavior
- Policy enforcement findings
- Interoperability findings
- Post-quantum readiness findings
- Crypto-agility and modernization findings

## Independent Validation

CryptoVerifier is intended to provide an independent testing perspective rather than relying solely on the configuration reported by the system under test.

This distinction is important because a configured setting does not necessarily demonstrate that the expected cryptographic behavior is occurring during actual protocol negotiation.

## Project Status

CryptoVerifier is under active development.

The validation methodology, supported test cases, output formats, and automation capabilities may evolve as the project progresses.
