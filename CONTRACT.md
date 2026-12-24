# UUID Generator public contract

| Item | Value |
|---|---|
| Status | Target contract |
| Artefact | `uuid-generator`, stateless technical TypeScript library |
| Package | `@nuxt-layers/uuid-generator`; initial package version proposed as `0.1.0` |
| Contract | `UUIDGenerator`, `1.0.0-target`; discovery interfaces `generate-uuid`, `validate-uuid` |
| Implementation / release / verification | None established; repository contains documentation only |
| Authority | Approved UUID Generator design (see [Resources](RESOURCES.md)); this contract specifies the intended implementation and consumer interface |

## 1. Install

Once implemented and accepted, declare the ordinary dependency `"@nuxt-layers/uuid-generator": "github:nuxt-layers/uuid-generator#master"` in the consumer package manifest, resolving an accepted revision in its lockfile. Use the root native ECMAScript module with compiled JavaScript and TypeScript declarations; no consumer compilation, private paths, CommonJS entry point, Nuxt extension, plugin, registration or initialisation.

Target Node.js 26 or later supported LTS releases with ECMAScript 2022 support. Browser target: vendor-supported stable Chromium (Chrome/Edge), Firefox and Safari releases supporting ECMAScript 2022, genuine Uint8Array and secure-context Web Crypto. The first acceptance records exact supported Node and browser versions, using the Node development baseline and current stable browser releases as reference environments. A successful import does not establish availability of individual native facilities.

The package has a mandatory type-only contract dependency on `ErrorNormalisation` contract version 1, catalogue schema 1. Import its canonical `Catalogue` from `@nuxt-layers/error-normalisation`; declare the compatible type peer (initially the existing 0.1.0 package, subject to owner acceptance) and use it in development. There is no runtime import, projection service, framework or infrastructure dependency. JavaScript execution does not need Error Normalisation. A consumer projecting failures selects its own compatible Error Normalisation implementation. Operational integration requires accepted compatible contracts and candidate evidence.

## 2. Settings

None. No environment variables, runtime settings, defaults to override, tenant configuration or provider injection. An omitted version means 7 for generation and no constraint for interpretation; explicit `undefined` has the same meaning.

## 3. Host passes

Nothing to initialise or compose. Each call supplies only the arguments below. Native cryptographically secure randomness is required for generation; ordinary local wall-clock time is additionally required for v7. Neither is a host port. Interpretation and catalogue access require neither. No database, network, clock assurance, secrets or infrastructure resource is required.

## 4. Client and server functions

All six public interfaces are synchronous root exports. No other entry point, service, HTTP route, event, message, subscription, asynchronous operation, bulk operation, composable or component exists.

```ts
import type { Catalogue } from '@nuxt-layers/error-normalisation'
export type UuidVersion = 4 | 7
export type UuidInput = string | Uint8Array
export type UuidValue = Readonly<{ text: string; bytes: Uint8Array; version: UuidVersion; variant: 2 }>
export type UuidErrorCode = `uuid-generator.${'invalid-input'|'malformed'|'unsupported-variant'|'unsupported-version'|'version-mismatch'|'clock-unavailable'|'entropy-unavailable'|'internal'}`
export type UuidFailure = { source: 'uuid-generator'; revision: string; inputCode: UuidErrorCode; outcome: 'rejected'|'failed' }
export type UuidResult<T> = { ok: true; value: T } | { ok: false; error: UuidFailure }
export declare function generateUuid(version?: UuidVersion): UuidResult<UuidValue>
export declare function validateUuid(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<true>
export declare function parseUuid(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<UuidValue>
export declare function formatUuid(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<string>
export declare function uuidToBytes(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<Uint8Array>
export declare const uuidErrorCatalogue: Catalogue
```

`UuidValue` contains exactly four fields; its text, bytes, version and variant agree at return. The fields are read-only in the type, but the caller owns the independent mutable 16-octet byte copy. Mutating it cannot change the text, library state or any other result. `UuidResult` has exactly the indicated success or failure fields, never partial data.

| Discovery interface / export | Return on success | Failure suffixes (full codes in §4.4) |
|---|---|---|
| generate-uuid / `generateUuid` | New UUID value | invalid-input, unsupported-version, clock-unavailable (v7 only), entropy-unavailable, internal |
| validate-uuid / `validateUuid` | Literal true | invalid-input, malformed, unsupported-variant, unsupported-version, version-mismatch, internal |
| validate-uuid / `parseUuid` | Decoded UUID value | Same as validateUuid |
| validate-uuid / `formatUuid` | Canonical string | Same as validateUuid |
| validate-uuid / `uuidToBytes` | Independent 16-octet Uint8Array | Same as validateUuid |
| Supporting metadata / `uuidErrorCatalogue` | Immutable schema-1 catalogue | None |

The four interpretation operations are facets of the existing validate-uuid discovery interface. Catalogue access is a static value, not another service.

### 4.1 Generation

RFC 9562 variant bits 10 (numeric variant 2), versions 4 and 7 only. v4 has 122 secure random bits. v7 has an unsigned big-endian 48-bit Unix millisecond timestamp (0 through 281474976710655 inclusive, epoch 1970-01-01T00:00:00Z excluding leap seconds) and 74 secure random bits. The version occupies the high nibble of octet 6; variant occupies the two high bits of octet 8 (zero-based). All other bits follow RFC 9562. No names, namespace, seed, tenant, machine address or personal identifiers contribute to generation.

Check optional version type first: non-number, non-finite or fractional is invalid-input; finite integer other than 4/7 is unsupported-version. For v7 read time once; absent, failing, non-integral, negative or out-of-range time is clock-unavailable. No clamping or invented time. Then draw fresh secure entropy at most once, bounded to the bits needed for one UUID; missing or failing entropy is entropy-unavailable. v4 never reads time. Use reviewed secure runtime primitives or permissively licensed reviewed implementations, not custom cryptography, weak fallback, or a configurable deterministic entropy source in production. Process creation, restart and cloning must not reuse generator state.

Equal or regressing timestamps are permitted. No monotonic sequence, clock tick wait, retry, automatic version fallback or shared generator state; each call draws fresh randomness. No uniqueness or actual creation-order guarantee. v7 canonical ASCII text order and unsigned lexicographic byte order group by encoded milliseconds, arbitrarily within one millisecond; independent clocks or regression can invert real order. Mixed versions have no chronological ordering. v7 time is not trusted UTC, provenance, expiry or causality; the consumer uses the Clock contract when needed. v4 embeds no time.

### 4.2 Interpretation

Accept primitive text of exactly 36 ASCII characters in hexadecimal 8-4-4-4-12 hyphenated form (any letter case), or a genuine readable Uint8Array view of exactly 16 octets including compatible Node Buffer, cross-realm and non-zero-offset views; read only the view, in network byte order. No whitespace, prefixes, braces, unhyphenated forms, non-hex characters, arrays, ArrayBuffer, DataView or other typed arrays. Reject shared-memory-backed, detached/unreadable, spoofed or proxied views. No coercion, object traversal, caller getters, iterators, conversion methods or proxy traps. Never mutate input or expose a shared byte alias. Return lowercase canonical text, preserving every bit. Validation does not certify randomness, provenance, uniqueness, allocation or existence; structurally valid supported UUIDs with all random bits zero are accepted.

First applicable error decides (the following order applies to every interpretation export):

1. Missing input, unsupported type or unsafe readability: invalid-input.
2. Supplied expected version of wrong type, non-finite or fractional: invalid-input.
3. Finite integer expected version other than 4/7: unsupported-version.
4. Wrong representation length or grammar: malformed (check length before processing contents).
5. Nil (all zero bits), Max (all one bits), or variant other than RFC bits 10: unsupported-variant.
6. Decoded version other than 4/7: unsupported-version.
7. Supported decoded version differs from supplied supported expected version: version-mismatch.

No options object or numeric string is accepted. On unexpected faults not mapped above, return internal; never propagate raw provider exceptions. All returned byte arrays are fresh independent copies even on repeated identical calls. Compare canonical text or all 16 octets for equality, not object identity, full/partial timestamp or truncated identifier.

### 4.3 Minimal independent consumer

Illustrative target interfaces; the following code needs only the package root:

```ts
import { generateUuid, validateUuid, parseUuid, formatUuid,
  uuidToBytes, uuidErrorCatalogue } from '@nuxt-layers/uuid-generator'
const candidate = generateUuid() // version 7; generateUuid(4) avoids time disclosure
if (candidate.ok) {
  const text = candidate.value.text
  const valid = validateUuid(text, 7)
  const parsed = parseUuid(text)
  const canonical = formatUuid(text.toUpperCase())
  const bytes = uuidToBytes(text)
  // Owner must validate allocation and commit atomically; candidate is not reserved.
  // Each result must be checked before consuming its value.
}
```

If generation fails, refuse allocation. Example source-side error projection (consumer responsibility, not UUID Generator runtime):

```ts
import { normaliseError } from '@nuxt-layers/error-normalisation'
if (!candidate.ok) {
  const { source, revision, inputCode, outcome } = candidate.error
  // Check source and matching catalogue revision before mapping.
  if (source === uuidErrorCatalogue.source && revision === uuidErrorCatalogue.revision) {
    const safe = normaliseError(undefined, inputCode, uuidErrorCatalogue, { outcome })
    // Only safe.public may cross the trust boundary, subject to disclosure authority.
  }
}
```

The positional normalisation form is published and retained by Error Normalisation; on a source/revision mismatch use the generic fallback by calling it with an undefined input code and the canonical catalogue (never map or expose the original code). A consumer can use its target request-record form when the provider has accepted it. Consumer disclosure defaults to generic; separate diagnostic authorisation is necessary. Retry advice does not establish commitment or execution authority.

### 4.4 Error catalogue

The immutable catalogue (including every definition and the definitions array) always exists on a supported runtime, with `schemaVersion: 1`, `source: 'uuid-generator'`, initially `revision: '1'` and exactly the eight definitions below. Each defines `inputCode`, `code`, `messageKey` (all identical to the full code), `category`, `retry`, `severity`. No field or correctionMessageKey; no message parameters. The outcome is supplied by the occurrence in UuidFailure, not stored in the definition. Every failure carries the catalogue source and revision and the applicable code and outcome.

| Full code | Meaning | Category | Outcome | Retry | Severity |
|---|---|---|---|---|---|
| uuid-generator.invalid-input | Wrong argument type or unsafe input | invalid | rejected | no | warning |
| uuid-generator.malformed | Invalid length or grammar | invalid | rejected | no | warning |
| uuid-generator.unsupported-variant | Other variant or Nil/Max | invalid | rejected | no | warning |
| uuid-generator.unsupported-version | Requested or decoded unsupported version | invalid | rejected | no | warning |
| uuid-generator.version-mismatch | Supported expected version differs | invalid | rejected | no | warning |
| uuid-generator.clock-unavailable | Clock absent, failing or unrepresentable | unavailable | failed | conditional | error |
| uuid-generator.entropy-unavailable | Secure randomness absent or failing | unavailable | failed | conditional | error |
| uuid-generator.internal | Unexpected fault | internal | failed | conditional | error |

Conditional advice means a fresh call only after valid time, restored secure randomness or correction of the unexpected fault, respectively, and only if safe within the consumer's own policy. No UUID or partial value on failure; a result does not attest to a business transaction. No raw input, identifier, provider text, stacks or causes in errors or projection parameters. No implicit normalisation or logging. Invalid or unknown mapping uses the Error Normalisation generic fallback.

## 5. Permissions

No identity, authentication, authorisation, entitlement, policy, tenant, organisation, group, accounts or grants are owned or requested. All calls are scope-neutral local technical operations. No scope switching, inheritance or shared mutable caller state. A generated UUID grants neither access nor existence or ownership evidence, and must not serve as a credential, bearer secret or authentication challenge.

The caller establishes the installation and resource scope via the applicable IAM contracts; the record owner authorises every protected operation independently, including direct and HTTP calls. A client-generated identifier requires server-side validation, authorisation and allocation. Ownership, memberships, hierarchy or equality of identifiers do not imply cross-scope authority. Refuse absent or unauthorised context.

The caller owns the returned identifiers and associated records, privacy, lawful processing, retention and disclosure. UUIDv7 discloses approximate generation time; select v4 where inappropriate. Either can be personal data when linked to records. No retained inputs/outputs, transmission, per-call telemetry, persistence or logging. Consumer may report only minimised operation, version, safe classification and authorised correlation through Logging/Observability; no raw UUID, entropy, input or provider exception. The owner remains responsible for any mandatory Audit evidence before completing protected actions. Caller diagnostic delivery failure cannot change the library result.

## 6. Screens

Not applicable: no routes, components, native help, message resources, presentation or administrative controls.

## 7. Headless surface

Consumers own accessible presentation, localisation and help, using the approved public error projection and stable message keys, with a generic localised fallback. Canonical ASCII UUID representation is locale-independent; the library produces no translatable display text. Authorise display or disclosure of identifiers separately from validation.

## 8. You will hit this

### 8.1 Allocation, lifecycle and concurrency

The record owner chooses the version before allocation and commits the candidate using an atomic uniqueness constraint in its defined scope. On collision reject allocation, never overwrite or merge; a new candidate is allowed only within the owner's bounded retry budget. A repeated accepted business command reuses its authoritative assigned ID; resolve uncertain commitment through owner idempotency and reconciliation, not regeneration. A new generation call is independent and not idempotent. Imports, migrations and restores preserve valid assigned identifiers, with owner-managed collisions and referential integrity. No library sequence or state to restore. Exchange canonical text or network-order bytes with the source's authorised resource type and scope; validate and resolve against the correct record owner, not a global registry.

Each call is synchronous, constant work and temporary memory, limited to 36 text characters or 16 octets after length checks, at most one bounded secure random draw and (v7 only) one wall-clock observation. No queues, shared locks, accumulating state, waiting, background completion, timeout, cancellation or partial result. No library-owned transactions, reservations, durable state, migrations, cache, lifecycle or shutdown. Resource exhaustion must not cause insecure fallback. Missing time affects only v7; missing entropy affects only generation. Interpretation and catalogue access remain available. A restored primitive serves a subsequent independent call without restart. No provider substitution.

### 8.2 Relationships and compatibility

- Error Normalisation provides the schema-1 `Catalogue` type; UUID Generator consumes it at design/type level; owns only its eight definitions, not error projection. No runtime dependency, permission, service availability or ordering requirement. The caller supplies trusted data and controls its disclosure when projecting. Missing compatible types prevent a conforming typed build, not local JavaScript operation; an unaccepted projection provider cannot be treated as operational. No circular dependency.
- Booking consumes the existing `generate-uuid` facet via its own host-supplied `generateUuid(): MaybePromise<ID>` binding. The host maps the success result's canonical text to Booking's opaque ID and refuses creation on failure (never invents a value). Booking owns validation of returned IDs, allocation, unique constraints, scope and business outcome. The library does not export Booking's adapter shape, an async service or a persistence interface. The previously proposed UUID functions and error codes remain unchanged. Booking's operational provider compatibility remains unaccepted until independent implementation and acceptance. Other record owners consume the same generation/validation discovery facets; a consumer asking for a specific version must pass it and verify the returned version, and an ID-only receiving port projects canonical text only after success. Existing direct consumers (including Identity, Message Queue, Policy and Scheduler) use the preserved target exports. No consumer is required to adopt a new signature. The canonical capability identifier is `UUIDGenerator`, contract major 1. Consumer-side target bindings use that identifier and the existing discovery facets; publication does not indicate runtime availability. Membership's owner repository is inaccessible; its generation and validation binding is specified in its accepted conceptual design, and its owner root contract must be published when access is restored. No additional provider operation is inferred. The owning PR records the reconciliation inventory; complete consumer contracts and independently accepted operational bindings remain their owners' responsibility.
- Clock owns trusted time; Cryptographic owns application cryptographic protection; IAM owns identity and access; Logging, Observability and Audit own their respective evidence services. None is a UUID Generator dependency. Consumers use their contracts as appropriate, not through this library.
- Version 1 target preserves the previous target signatures, input encodings, default, catalogue meanings and discovery IDs. Compatible releases preserve observable behaviour; incompatible representation, default, type, failure or security semantics require a new contract version and coordinated owner/consumer acceptance and migration. Change catalogue revision when definitions change while preserving stable code meaning. No deprecated surface exists. The initial package version is not proof of provider acceptance.

### 8.3 Test substitutes and acceptance

A test-only substitute implements the exact signatures and all observable results/fault precedence, uses valid fixed RFC vectors and independent byte copies, distinguishes supported versions and failures, and exposes the identical immutable catalogue. Exercise collisions, time regression and unavailable primitives by controlled isolated fixtures; never introduce a public provider injection API, production alias or operational security bypass. Unsupported fixture behaviour must not be reported as successful. Do not assert statistical uniqueness or treat deterministic fixtures as secure entropy evidence.

Representative contract vectors (failure names use the full prefix in §4.4):

| Input or condition | Required observation |
|---|---|
| `parseUuid('F81D4FAE-7DEC-4D0C-A765-00A0C91E6BF6')` | Canonical lowercase text, version 4, variant 2; bytes f8 1d 4f ae 7d ec 4d 0c a7 65 00 a0 c9 1e 6b f6 |
| `parseUuid('017f22e2-79b0-7cc3-98c4-dc0c0c07398f')` | Same text, v7, variant 2, timestamp 1645557742000 in first six octets |
| `validateUuid('00000000-0000-4000-8000-000000000000')` | true (structural validity only) |
| `validateUuid('00000000-0000-7000-8000-000000000000', 4)` | version-mismatch |
| Nil or Max, even with supported expected version | unsupported-variant |
| `validateUuid('00000000-0000-1000-8000-000000000000', 7)` | unsupported-version before mismatch |
| Unsafe byte view + unsupported expected version | invalid-input |
| Malformed text + expected version 5 | unsupported-version before malformed |
| Wrong length or grammar with supported expected version | malformed |
| Generation at time 0 or maximum, fresh secure random fields | v7 with exactly that timestamp |
| Time invalid and entropy missing | v7 clock-unavailable; v4 entropy-unavailable |
| Same-millisecond or regressing clock | independent v7 successes if primitives work; no monotonic guarantee |
| Mutate one returned byte array | no change to original input, text, other results or later calls |

Acceptance requirements, to be demonstrated later through the root alone:

- G2: complete implementation of all six exports/types, error catalogue with canonical shared type, runtime baseline and prepared independent verification; no hidden dependencies or unfinished behaviour.
- G3: RFC vectors and independent decoders, exact bits and timestamp bounds, round-trip both encodings; all variants/unsupported versions, Nil/Max, malformed inputs, expected-version precedence, zero random fields, cross-realm and offset views, detached/shared/spoofed/proxy inputs, no caller callbacks, mutation or aliasing. Verify every reachable error and matching catalogue definition, revision, severity, retry, default denial and approved disclosure through the canonical type and projection contract; verify generic fallback for unknown mappings. Verify secure entropy, clock/entropy failure isolation, restoration, regression, restart and workers, no insecure fallback, retention, hidden state, network or telemetry.
- G3: independent Node and browser consumers using only this document, without Nuxt, storage or network. Record exact runtime, hardware, candidate/dependency revision, workload and measurement method. On a general-purpose development machine with at least four logical CPU cores and 8 GiB RAM, warmed isolated consumer, native production time and entropy, no unrelated competition: for each generation mode and each interpretation operation (both representations), five runs of at least 10,000 calls per run; require median throughput at least 10,000 operations/second and p95 call duration at most 1 ms, no correctness degradation. Repeat four independent workers issuing 10,000 calls each, same per-worker p95, complete results, no imposed contention or cross-worker state. These are acceptance targets, not real-time guarantees.
- G4: representative record owner demonstrates forced actual collision under its uniqueness constraint with no overwrite, stable identity on repeated committed command, rejection of invalid IDs, scope/installation isolation and independently authorised access across personal, organisational and tenant contexts. An authorised export/import preserves IDs and ownership. Record exact accepted provider/host revision and evidence; no test-only substitute establishes operational acceptance.
