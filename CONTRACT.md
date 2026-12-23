# UUID Generator public contract

| Status | Value |
|---|---|
| Contract | 1.0.0-target (proposed) |
| Scope | Complete direct generation and interpretation interface |
| Implementation, release and acceptance | Not established by this document; no operational compatibility or release is claimed. |

This is an owner-side target contract proposal for review under ADR-0012 and ADR-0021, derived from the approved conceptual design. It is not an alternative production interface or permission bypass. Test substitutes are isolated under DEP-05. No implementation source is required to consume the specified facet. Other owner functions remain governed by the conceptual design; this bounded reconciliation does not claim their complete public specification.

## Install and entry point

Target package `@nuxt-layers/uuid-generator`, root only, framework-independent synchronous TypeScript. No Nuxt registration, network, persistence, configuration or service dependency. Use accepted platform Node runtime and supported modern secure-context browsers with native cryptographically secure entropy; v7 additionally requires representable observed wall clock, not trusted UTC. The canonical Error Normalisation catalogue is a type-only dependency.

## Public functions and types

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

RFC 9562 v4/v7 only; v7 default, timestamp milliseconds 0–281474976710655 inclusive, no leap seconds. Every call uses fresh cryptographic entropy; no monotonic guarantees, retries for clock regression, uniqueness guarantee, fallback or retained state. v4 requires no time. Canonical lower-case hyphenated 36-character text and independent 16 octets (network order). Accept mixed case, real Uint8Array views including Buffer and cross-realm views; reject unsafe, detached, shared-memory and proxy/spoofed objects, arbitrary coercion, whitespace, braces, unhyphenated representations and other types. Check input type/readability, expected-version type/support, length/grammar, Nil/Max or variant, decoded version, expected mismatch, in that order. Nil/Max unsupported variant. Nonfinite or fractional versions invalid; integer other than 4/7 unsupported. All returned bytes are independent, no mutation of caller input or other result. Validation proves structure only, not identity, security or existence.

Catalogue schema 1, source uuid-generator, revision "1"; inputCode/code/messageKey identical full namespaced codes. Rejected/no/warning/invalid for invalid-input, malformed, unsupported-variant, unsupported-version, version-mismatch. Failed/conditional/error/unavailable for clock-unavailable and entropy-unavailable; failed/conditional/error/internal for internal. No field or correction. No raw exception, partial result or arbitrary input disclosure. Consumer normalises only using the approved Error Normalisation contract; generator does not do so implicitly.

## Consumer obligations and verification

Booking maps successful generateUuid to text, validates structure and enforces uniqueness in its own store; refuses creation on failure. UUID is not a permission, chronological authority, tenant, receipt or verified time. v7 leaks approximate generation time; choose v4 when inappropriate. No logging, retention or transmission by the library. Verify exact vectors, bits, bounds, error precedence, independent bytes, unavailable entropy/time, repeated timestamps, regression, Node/browser interoperability and bounded synchronous work. No reliance on generated value as proof of uniqueness. Approved design: [UUID Generator](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/libraries/uuid-generator/stateless-library-record.md).
