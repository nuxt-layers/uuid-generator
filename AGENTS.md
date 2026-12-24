# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

UUID Generator is a direct-use stateless technical library. Implement only RFC 9562 v4/v7 generation, validation, parsing and representation conversion, plus the immutable canonical error catalogue. Use the approved design and [CONTRACT.md](CONTRACT.md); never allocate entities, infer authority or trusted time, add Nuxt, storage, network, state, telemetry or public test sources. Keep secure entropy and bounded operation-specific failure behaviour identical across Node and browsers; import only the canonical Error Normalisation type. Follow the TypeScript Package, Security and Privacy standards listed in [RESOURCES.md](RESOURCES.md).

Prepare independent contract verification including hostile inputs, fixed-size work, unavailable primitives, error mapping and record-owner collision behaviour. The repository currently has no production code; do not infer acceptance from documentation. Reconcile package exports, genuine lockfile and toolchain declarations when implementation is authorised.
