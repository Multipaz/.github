# Abstract

Multipaz is a multiplatform open-source SDK, UI toolkit, and server framework for real-world digital credentials across the three-party trust model (Issuer, Holder, and Verifier), supporting ISO/IEC 18013-5 mdoc/mDL, IETF SD-JWT VC, OpenID4VCI, OpenID4VP, W3C Digital Credentials API, Face Matching, and Zero-Knowledge Proofs across Android, iOS, Web, and JVM servers.

# Context

Multipaz originated at Google as the Android `identity-credential` reference library for mobile driving licenses (mDL) and ISO/IEC 18013-5 credentials. To foster vendor-neutral, cross-platform collaboration across the entire digital identity ecosystem, Google donated the project to the OpenWallet Foundation (OWF), where it was rebranded to **Multipaz**, expanded into a full Kotlin Multiplatform (KMP) framework targeting Android, iOS, Web (JS/Wasm), and JVM servers, and advanced to an **OpenWallet Foundation Growth** project. With the OpenWallet Foundation shutting down, the maintainers propose transitioning Multipaz to LF Decentralized Trust (LFDT) as an Incubating project.

Multipaz addresses the complete lifecycle of real-world digital credentials across all three roles of the classic three-party identity model:
1. **Holder (Wallet):** Provisioning, hardware-backed key management (`SecureArea`), secure storage, consent UI, and credential presentment both in person (over NFC and Bluetooth Low Energy) and online/in-app (via the W3C Digital Credentials API and custom URI schemes).
2. **Verifier (Relying Party / Reader):** Proximity mdoc readers (via NFC engagement, NFC Concurrent Channel Engagement / NFCv2, BLE, and USB CCID NFC readers) and online/native verifiers supporting ISO/IEC 18013-7 and OpenID4VP 1.0 with Digital Credentials Query Language (DCQL).
3. **Issuer:** Standards-based credential issuance servers and client flows supporting OpenID for Verifiable Credential Issuance (OpenID4VCI), Cloud Secure Area (CSA) remote key attestation and signing, and credential status/revocation management.


# Motivation

Implementing real-world digital identity solutions—such as Mobile Driving Licenses (mDLs), EU Digital Identity (EUDI) Personal Identification Data (PID) and attestations, Photo IDs, National IDs, and Digital Payment Credentials—requires navigating a complex, rapidly evolving matrix of specifications, cryptographic schemes, hardware security APIs, and transport protocols:

- **Cross-Platform Fragmentation:** Wallet and reader developers typically maintain separate native implementations for Android, iOS, Web, and backend servers. Duplicating intricate CBOR/COSE (RFC 8949 / RFC 9052), JOSE/SD-JWT (RFC 9901), X.509 PKI, VICAL/RICAL trust list validation, and state-machine logic across platforms is expensive and error-prone.
- **Hardware Security and Anti-Cloning:** High-assurance credentials require binding device keys to dedicated secure hardware (Android Keystore/StrongBox, iOS Secure Enclave) or Cloud Secure Areas (HSM-backed remote key management) with rigorous attestation verification and biometric/PIN user authentication.
- **Proximity and Online Convergence:** Users expect a seamless, unified experience whether tapping their phone against an NFC terminal at a transit gate or retail point-of-sale, presenting an mDL via BLE at an airport checkpoint, or sharing a credential with a website or native app via the W3C Digital Credentials API.
- **Privacy and Selective Disclosure:** Protecting user privacy requires not only selective disclosure in mdoc and SD-JWT VC formats, but also emerging privacy-preserving techniques such as rotating single-use credentials, unlinked presentations, and Zero-Knowledge Proofs (ZKP) per ISO/IEC 18013-5 Second Edition.

Multipaz addresses these challenges by providing a single, cohesive, permissively licensed (Apache 2.0) Kotlin Multiplatform framework:
- **Write Once, Run Natively Everywhere:** Core cryptographic, data-encoding, credential-storage, and protocol logic is written once in common Kotlin and compiled natively to JVM bytecode (Android and backend servers), native ARM64/x64 binaries via Kotlin/Native (iOS), and JavaScript/WebAssembly (Web browsers).
- **Production-Grade Native UI Components:** `multipaz-compose` (Compose Multiplatform) and `multipaz-swiftui` (native SwiftUI) provide ready-to-use, customizable consent prompts, credential carousels, QR scanners, and NFC/BLE presentment flows localized into more than 20 languages.
- **Active Standards Leadership & Battle-Tested Interoperability:** Multipaz maintainers actively contribute to ISO/IEC JTC1 SC17 WG10, OpenID Foundation (DCP and DCHP working groups), W3C, and IETF. Multipaz serves as a proving ground for new standards—such as ISO/IEC 18013-5 Second Edition, NFC Concurrent Channel Engagement (NFCv2) with sub-500ms and double-tap presentment, Zero-Knowledge Proofs via Google Longfellow-ZK, transaction data binding, and Post-Quantum Cryptography (ML-DSA, ML-KEM)—and is regularly validated at international interoperability events (including the France, Bangkok, and Geneva ISO interop events).

Transitioning Multipaz from the OpenWallet Foundation to LF Decentralized Trust ensures long-term, vendor-neutral governance, preserves continuity for downstream adopters, and anchors a flagship mobile and multiplatform credential SDK within the LFDT community.

# Solution

## Architecture Overview

Multipaz is structured with strict boundaries between UI-agnostic core libraries, platform-native UI toolkits, protocol and server modules, developer tooling, and reference applications:

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                   Applications & Reference Deployments                     │
│  ┌───────────────────────────────────┐  ┌───────────────────────────────┐  │
│  │ Multipaz Wallet                   │  │ Samples & TestApp             │  │
│  │ (Android, iOS, Web)               │  │ (Compose & SwiftUI)           │  │
│  └───────────────────────────────────┘  └───────────────────────────────┘  │
│  ┌───────────────────────────────────┐  ┌───────────────────────────────┐  │
│  │ Multipaz Web Tools                │  │ Reference Issuers, Verifiers  │  │
│  │ (tools.multipaz.org)              │  │ & Utopia Backends             │  │
│  └───────────────────────────────────┘  └───────────────────────────────┘  │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                   Native UI & Platform Integration Layer                   │
│  • multipaz-compose (Compose Multiplatform UI components)                  │
│  • multipaz-swiftui (Native SwiftUI components)                            │
│  • multipaz-dcapi-credman (Android) & multipaz-dcapi-ios (iOS)             │
│  • multipaz-facenet (Biometric Face Matching & Active Liveness)            │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                   Protocols, Document Types & ZKP Layer                    │
│  • multipaz-openid4vci & multipaz-openid4vci-server                        │
│  • multipaz-verifier & multipaz-verifier-server                            │
│  • multipaz-csa & multipaz-csa-server (Cloud Secure Area)                  │
│  • multipaz-doctypes (mDL, EU PID, Photo ID, Aadhaar, Payment) & utopia    │
│  • multipaz-longfellow (Google Longfellow-ZK Zero-Knowledge Proofs)        │
│  • multipaz-cbor-rpc (Multiplatform CBOR-RPC)                              │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                      Core Multiplatform SDK (multipaz)                     │
│  • Multiplatform Crypto, CBOR, COSE, JOSE, X.509, PKCS#12, VICAL/RICAL     │
│  • Credential Store & Formats (ISO/IEC 18013-5 mdoc, IETF SD-JWT VC)       │
│  • SecureArea (Android Keystore/StrongBox, iOS Secure Enclave, Cloud, SW)  │
│  • Transports & Presentment (NFC, NFCv2 CCE, BLE, USB, W3C DC API, OID4VP) │
└────────────────────────────────────────────────────────────────────────────┘
```

## Key Components and Modules

### 1. Core SDK (`multipaz`)
Written in Kotlin Multiplatform targeting Android, iOS, JVM (server/desktop), and Web (Kotlin/JS and Wasm):
- **Data Encoding & Cryptography:** Strongly typed CBOR (RFC 8949) parser/encoder with Concise Diagnostic Notation (CDN) support, COSE (RFC 9052), JOSE/JWT, X.509 certificate chain generation and validation, PKCS#12 (RFC 7292) container support, and VICAL/RICAL trust list processing.
- **`SecureArea` Key Management:** Pluggable hardware-backed and software cryptographic key storage supporting key attestation, biometric/passcode user authentication, pre-unlocked key providers for double-tap NFC flows, and key agreement/signing:
  - `AndroidKeystoreSecureArea` (TEE and StrongBox hardware security modules on Android)
  - `SecureEnclaveSecureArea` (Apple Secure Enclave on iOS)
  - `CloudSecureArea` (remote HSM/server-backed key management with anti-cloning guarantees)
  - `SoftwareSecureArea` (cross-platform in-memory/persistent passphrase-protected keys)
- **Credential Formats & Document Store:** Complete lifecycle management for ISO/IEC 18013-5:2021 (and Second Edition draft) `mdoc` credentials and IETF `SD-JWT VC` (RFC 9901) credentials, including credential rotation, status list revocation checking (`RevocationChecker`), and local privacy-preserving event logging (`EventLogger`).
- **Face matching extension points:** Abstract interfaces for face matching implementations to plug in. These interfaces are optionally used for credential matching.
- **Proximity & Online Presentment:**
  - **In-Person (ISO/IEC 18013-5):** QR and NFC engagement (static, negotiated, and ISO/IEC 18013-5 Second Edition **NFC Concurrent Channel Engagement / NFCv2**), single-tap and double-tap NFC APDU presentment, BLE peripheral/central GATT and L2CAP data transfer, and external USB-connected NFC readers.
  - **Online & In-App:** W3C Digital Credentials API and custom URI scheme integrations supporting ISO/IEC 18013-7:2025 (Annex A and Annex C) and OpenID4VP 1.0 (including HAIP profiles, DCQL queries, and cryptographic transaction data binding).

### 2. UI Toolkits & OS Integrations
- **`multipaz-compose` & `multipaz-swiftui`:** Rich, platform-authentic UI components for Jetpack Compose / Compose Multiplatform and native iOS SwiftUI, including unified proximity/online consent prompts, transaction confirmation sheets, document carousels and vertical lists, QR code generators/scanners, and selfie/liveness capture. Localized into 21+ languages via the repository's custom `lokalize` build plugin.
- **`multipaz-dcapi-credman` & `multipaz-dcapi-ios`:** Deep OS integrations enabling wallet apps to register credentials with Android's Credential Manager (`DigitalCredentials`) and Apple's iOS `IdentityDocumentProviderExtension` for seamless W3C Digital Credentials API presentment in browsers and native apps.
- **`multipaz-facenet`:** On-device and server-side biometric face matching and active liveness verification using MediaPipe BlazeFace and MobileFaceNet (for testing and development and only).

### 3. Document Types, ZKP, and Protocol Modules
- **`multipaz-doctypes` & `multipaz-utopia`:** Pre-built schemas, claim metadata, localized labels, and sample data for standardized document types including ISO/IEC 18013-5 mDL, EU PID (mdoc and SD-JWT VC), ISO/IEC 23220 Photo ID, Aadhaar, Digital Payment Credentials, and Utopia reference credentials.
- **`multipaz-longfellow`:** Integration of the [Google Longfellow-ZK](https://github.com/google/longfellow-zk) library into Multipaz, enabling Zero-Knowledge Proof generation and verification for ISO/IEC 18013-5 Second Edition credentials so holders can prove attributes without revealing linkable signatures or raw claims.
- **`multipaz-openid4vci` & `multipaz-verifier`:** Client and high-level `VerificationSession` libraries for OpenID4VCI issuance and multi-protocol credential verification.
- **`multipaz-server` Suite (`multipaz-backend-server`, `multipaz-openid4vci-server`, `multipaz-verifier-server`, `multipaz-csa-server`, `multipaz-records-server`, `multipaz-server-frontend`, `multipaz-server-deployment`):** Ktor-based JVM backend services and container deployment configurations for running standalone or integrated issuers, verifiers, Cloud Secure Areas, and authoritative registries.

### 4. Developer Tools & Companion Repositories
- **`multipazctl`:** JVM command-line utility for generating IACA root certificates, Document Signer (DS) certificates, reader root/leaf certificates, and inspecting credential structures.
- **Multipaz Web Tools (`multipaz-tools` / [tools.multipaz.org](https://tools.multipaz.org)):** A 100% client-side, in-browser developer suite compiled to Kotlin/JS for inspecting ISO mdoc MSOs, CBOR/COSE payloads, Concise Diagnostic Notation (CDN), SD-JWT VCs, PKCS#12 files, `.mpzpass` containers, and testing W3C Digital Credentials API verifier requests without any PII leaving the developer's browser.
- **Multipaz Wallet (`multipaz-wallet`):** End-to-end reference wallet application for Android, iOS, and Web, backed by a wallet server that enforces hardware verified-boot/attestation checks in production ([wallet.multipaz.org](https://wallet.multipaz.org)) while offering a developer-friendly instance ([dev.wallet.multipaz.org](https://dev.wallet.multipaz.org)).

## Security and Privacy

Security and user privacy are foundational to Multipaz:
- **Hardware-Backed Keys & Memory Hygiene:** Private keys are generated and used inside hardware-isolated environments (`SecureArea`) whenever supported by the platform. For software keys and shared secrets, Multipaz implements explicit memory zeroing and lifecycle disposal.
- **Anti-Cloning & Device Attestation:** Through `CloudSecureArea` and platform attestation verification (Android Key Attestation with Verified Boot `GREEN` enforcement, Apple App Attest), issuers and wallet backends can cryptographically verify device integrity and prevent credential cloning.
- **Privacy by Design:** Multipaz supports selective disclosure, element-level device key authorization, unlinkable single-use credentials, Zero-Knowledge Proofs (`multipaz-longfellow`), and PII-free default logging.
- **Strict Input Validation:** All external CBOR, COSE, JOSE, X.509, and network payloads undergo strict schema and cryptographic validation prior to use.

## Interoperability and Testing

- **Automated Testing & Static Analysis:** Every pull request is gated by GitHub Actions running host unit tests across KMP targets (`./gradlew check`), server tests, and Detekt static analysis enforcing coding standards and 100% public API KDoc documentation coverage. Android instrumented device tests (`./gradlew connectedCheck`) and iOS simulator builds validate platform-specific hardware and UI paths.
- **International Interoperability Events:** Multipaz is continuously tested against dozens of independent wallet, reader, and issuer implementations at major international test events, including the **ISO/IEC SC17 WG10 Interop in La Ciotat, France (2026)**, the **Global Digital ID & Verifiable Credential Summit in Bangkok (August 2026)**, and the **IATA / Aptitude ISO Photo ID and mdoc Interoperability Event in Geneva (August 2026)**.
- **Public Reference Endpoints:** To help the broader ecosystem test interoperability 24/7, the project operates live, publicly accessible reference services:
  - **Developer Portal & Docs:** [developer.multipaz.org](https://developer.multipaz.org)
  - **Online Verifier (OpenID4VP & ISO 18013-7):** [verifier.multipaz.org](https://verifier.multipaz.org)
  - **OpenID4VCI Issuer Portal:** [issuer.multipaz.org](https://issuer.multipaz.org)
  - **In-Browser Developer Tools:** [tools.multipaz.org](https://tools.multipaz.org)
  - **Prebuilt Android APKs (Wallet, TestApp):** [apps.multipaz.org](https://apps.multipaz.org)
  - **Multipaz Wallet Backends:** [wallet.multipaz.org](https://wallet.multipaz.org) and [dev.wallet.multipaz.org](https://dev.wallet.multipaz.org)

## Adoption, Applications, and Use Cases

Multipaz is used in production applications, national/regional digital identity ecosystems, and cross-vendor interoperability testbeds:

| Organization or Project | Type of Use                                                                                                                                                            | Public Evidence or Reference |
| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------| --- |
| **Google Wallet** | Production Android digital wallet platform using Multipaz for secure credential management and presentation. Also used for ID Pass issuance.                           | [Showcase](https://developer.multipaz.org/showcase) / [Google Play](https://play.google.com/store/apps/details?id=com.google.android.apps.walletnfcrel) |
| **Scytáles AB** | Uses Multipaz to power secure credential verification for the official EU Digital Identity (EUDI) Wallet reference implementation.                                     | [Showcase](https://developer.multipaz.org/showcase) / [GitHub Reference](https://github.com/search?q=org%3Aniscy-eudiw+multipaz&type=code) |
| **Khaklin Technologies** | Uses Multipaz (JVM target) as the holder library in a test wallet presenting SD-JWT VC credentials over OpenID4VP to `polaris-oid4vp` (OpenID4VP 1.0 + HAIP verifier). | [ADOPTERS.md](https://github.com/openwallet-foundation/multipaz/blob/main/ADOPTERS.md) / [`polaris-id`](https://github.com/EgorKhaklin/polaris-id/tree/main/lab/interop/multipaz) |

# References

- [Multipaz Core Repository](https://github.com/openwallet-foundation/multipaz)
- [Multipaz Wallet Repository](https://github.com/openwallet-foundation/multipaz-wallet)
- [Multipaz Samples Repository](https://github.com/openwallet-foundation/multipaz-samples)
- [Multipaz Developer Website Repository](https://github.com/openwallet-foundation/multipaz-developer-website)
- [Multipaz Utopia Repository](https://github.com/openwallet-foundation/multipaz-utopia)
- [Multipaz Developer Portal & Documentation](https://developer.multipaz.org/)
- [Multipaz API Reference (KDocs)](https://developer.multipaz.org/kdocs/index.html)
- [Multipaz Maven Central Artifacts](https://central.sonatype.com/artifact/org.multipaz/multipaz)
- [Multipaz Web Developer Tools](https://tools.multipaz.org/)
- [Multipaz Online Verifier](https://verifier.multipaz.org/) and [Issuer Portal](https://issuer.multipaz.org/)
- [ISO/IEC 18013-5:2021 — Personal identification — ISO-compliant driving licence — Part 5: Mobile driving licence (mDL) application](https://www.iso.org/standard/69084.html)
- [ISO/IEC TS 18013-7:2025 — Mobile driving licence (mDL) add-on functions](https://www.iso.org/standard/82772.html)
- [IETF RFC 9901 — Selective Disclosure for JSON Web Tokens (SD-JWT)](https://datatracker.ietf.org/doc/rfc9901/)
- [IETF SD-JWT-based Verifiable Credentials (SD-JWT VC)](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/)
- [OpenID for Verifiable Credential Issuance (OpenID4VCI)](https://openid.net/sg/openid4vc/) and [OpenID for Verifiable Presentations (OpenID4VP)](https://openid.net/sg/openid4vc/)
- [W3C Digital Credentials API](https://w3c-fedid.github.io/digital-credentials/)
- [Google Longfellow-ZK Library](https://github.com/google/longfellow-zk)
- [LFDT Project Lifecycle](https://lf-decentralized-trust.github.io/governance/governing-documents/project-lifecycle/)
