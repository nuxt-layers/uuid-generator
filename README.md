# UUID Generator

A framework-independent TypeScript library for RFC 9562 UUIDv4 and UUIDv7 generation, validation, parsing and conversion. UUIDv7 is the default; UUIDv4 avoids encoding generation time. Consumers own allocation, uniqueness constraints, access and lifecycle.

**Target contract only; no implementation, installable package or operational acceptance is established.** Develop consuming code against [CONTRACT.md](CONTRACT.md), using isolated contract-conformant test substitutes until the implementation is accepted. The intended package is `@nuxt-layers/uuid-generator`, consumed directly from its root in Node.js or supported browsers, without Nuxt, infrastructure, runtime configuration or a provider service. Error Normalisation supplies the catalogue type, not an execution dependency.

- [Public contract](CONTRACT.md): signatures, usage, validation, failures, security and acceptance.
- [Resources](RESOURCES.md): governing design, standards and shared tools.
- [Contributing](CONTRIBUTING.md) and [agent instructions](AGENTS.md).
- [Changelog](CHANGELOG.md).
