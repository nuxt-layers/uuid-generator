# Resources

Normative links bind the implementation; informative links provide context. Project references follow their accepted default branches rather than pinning releases.

## Governing architecture (normative)

| Entry | Governs | Reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development process and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Architecture hierarchy | Governing authority | [README.md](https://github.com/nuxt-layers/architecture/blob/master/README.md) |
| UUID Generator design | Authoritative conceptual design | [stateless-library-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/uuid-generator/stateless-library-record.md) |
| UUID Generator catalogue | Conceptual identity and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/uuid-generator/artefact.json) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Artefact Definition | Conceptual and implementation profiles | [artefact-definition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/artefact-definition.md) |
| ADR-0001 | capability repositories and composition shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0008 | independent layer delivery | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0010 | documentation style | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | content rich text help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | trivial composition | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | development toolchain baseline | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | controlled layer specialisation and composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0019 | framework independent software architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | outcome directed machine assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| architecture standard | Applicable engineering requirements | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| capability standard | Applicable engineering requirements | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| engineering standard | Applicable engineering requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| typescript package standard | Applicable engineering requirements | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| security standard | Applicable engineering requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| privacy standard | Applicable engineering requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |

## Provider and consumer contracts

| Entry | Scope | Reference |
|---|---|---|
| Error Normalisation (normative) | Canonical schema-1 Catalogue type and consumer projection rules | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Booking (informative) | Existing consumer boundary; host projects the UUID result to its opaque ID | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| Infrastructure (normative for resource boundaries) | No provisioned resource required; generation time is not UTC assurance | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Technical references

| Entry | Scope | Reference |
|---|---|---|
| RFC 9562 (normative) | UUID bit layout, variant, versions, representation | [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html) |
| ECMAScript (normative) | JavaScript types and native runtime semantics | [ECMA-262](https://tc39.es/ecma262/) |
| Web Cryptography (normative for browser entropy) | Secure browser random generation | [Web Cryptography API](https://www.w3.org/TR/WebCryptoAPI/) |
| Node.js (informative) | Supported runtime and native cryptographic primitives | [Node.js documentation](https://nodejs.org/docs/latest/api/crypto.html) |

## Shared repository resources

| Entry | Provides | Reference |
|---|---|---|
| Shared repository resources | Canonical common instructions, Git and Node configuration, version catalogue and provisioning/synchronisation | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Development Tools contract | Toolchain synchronisation and verification interface | [CONTRACT.md](https://github.com/nuxt-layers-test/development-tools/blob/master/CONTRACT.md) |
