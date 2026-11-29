# CryptoVerifier

Independent TLS cryptographic validation and post-quantum readiness testing under development.

CryptoVerifier is a Worksters-developed cybersecurity capability being developed to independently test observable TLS cryptographic behavior, protocol configuration, policy enforcement, and post-quantum readiness.

The project is focused on helping organizations determine whether cryptographic controls are operating as intended — not simply whether encryption is enabled.

## Why CryptoVerifier

Modern systems increasingly depend on complex cryptographic configurations, evolving standards, hybrid post-quantum mechanisms, and legacy infrastructure that may not provide clear evidence of what is actually being negotiated or enforced.

CryptoVerifier is being developed to provide independent validation of that behavior.

## Conceptual Validation Flow

**Target TLS Environment**  
↓  
**CryptoVerifier Test Engine**  
↓  
**TLS Protocol Validation**  
**Key Exchange & Group Testing**  
**Policy Enforcement**  
**Post-Quantum / Hybrid Testing**  
**Negative Test Cases**  
↓  
**Observed Cryptographic Behavior**  
↓  
**Validation Results**  
↓  
**Configuration Findings**  
**Policy Compliance Findings**  
**PQC Readiness Findings**

## Validation Areas Under Development

Current development and test design include:

- TLS protocol versions
- Cryptographic groups and key exchange behavior
- Hybrid post-quantum key exchange
- Classical-only negotiation attempts
- Policy-disallowed cryptographic parameters
- Negative `key_share` behavior
- Configuration and policy enforcement
- Crypto-agility and migration readiness

## Post-Quantum Readiness

CryptoVerifier is being designed to help organizations evaluate the transition from classical cryptography toward hybrid and post-quantum cryptographic environments.

Current development includes test cases for TLS 1.3 hybrid key exchange involving ML-KEM, including expected negotiation behavior, classical-only attempts, and policy-enforcement scenarios.

The objective is to provide independent evidence that expected cryptographic policies and negotiation behavior are actually occurring.


## Use Cases

CryptoVerifier is intended to support use cases including:

- Cryptographic modernization assessments
- Post-quantum readiness testing
- TLS policy validation
- Interoperability testing
- Legacy-system modernization
- Security engineering and test environments
- Compliance and cryptographic assurance activities
  
## Technical Documentation

Additional technical documentation is available in the `docs` directory:

- [Validation Methodology](docs/validation-methodology.md)
- [Post-Quantum Readiness](docs/pqc-readiness.md)
- [Test Categories](docs/test-categories.md)

## Example Output

An illustrative machine-readable validation result is available here:

- [Sample Validation Result](examples/sample-result.json)

The example is intentionally synthetic and does not represent a customer or operational environment.

## Project Status

CryptoVerifier is currently under active development.

This repository initially provides public technical documentation and selected project information. Additional demonstrations, test artifacts, examples, and public components may be released as development progresses.

Core or proprietary components may remain non-public.

## Developed by Worksters

CryptoVerifier is developed by **Worksters, Inc.**, a cybersecurity engineering company focused on cryptographic validation, secure legacy modernization, secure communications, and post-quantum readiness.

Learn more at **[worksters.com](https://www.worksters.com)**.
