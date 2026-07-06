<!-- AUTHORED-BY Claude Fable 5 -->

# Agent Authorization Credentials — unofficial CCG-shaped draft

**Spec:** [`index.html`](./index.html) (ReSpec) — *Agent Authorization Credentials*: a W3C
Verifiable Credentials 2.0 profile making every hop of an ODRL agent-delegation chain a signed,
revocable, status-listed artifact.

**Status:** unofficial editor's draft, shaped for the
[W3C Credentials Community Group work-item process](https://w3c-ccg.github.io/workitem-process/).
**Not** an adopted CCG work item (that step — a proposal to the group with co-editors from more
than one organisation — is pending and maintainer-gated). Not a W3C Standard; not on the W3C
standards track. AI-assisted drafting is disclosed in the SOTD.

## The pairing

This note is the **credential half** of the agent-authorization keystone pair:

| Half | Governs | Spec | Reference implementation |
|---|---|---|---|
| **This note** | *issuance + integrity* — who signed a hop, is it intact, current, unrevoked | `index.html` | [`@jeswr/solid-vc`](https://github.com/jeswr/solid-vc) |
| **ODRL Agent-Delegation Profile** | *validity + scope* — does the assembled policy chain permit the request | [`solid-odrl/docs/delegation-profile.md`](https://github.com/jeswr/solid-odrl) (`https://w3id.org/jeswr/odrl-delegation`) | [`@jeswr/solid-odrl`](https://github.com/jeswr/solid-odrl) `evaluateDelegated` |

A conforming verifier runs **both**, in that order, fail-closed (spec §Verification). The
worked accountability scenario follows the
[Accountable Web of Agents](https://github.com/jeswr/agentic-solid-vision) vision paper §4.

## What it specifies

- the **AgentAuthorizationCredential** shape (issuer = subject = the delegating principal's
  WebID; `svc:authorizes` = the agent; `svc:policy` = the ODRL Agreement, content-bound);
- **policy content binding** — embedded Agreement (recommended) or `relatedResource` digest;
  bare IRI references are rejected;
- **issuance** — Data Integrity `eddsa-rdfc-2022`/`ecdsa-rdfc-2019`, `assertionMethod`,
  issuer-controlled keys, one hop per credential;
- the **four-phase verification algorithm** (credential gates → cross-binding → status ∪
  revocation → `evaluateDelegated`), with the credential-validity ≠ authorization layering
  spelled out;
- the **Bitstring Status List ↔ `odrld:Revocation` mapping**, both directions, disagreement
  resolving closed (union of revocations), unavailability resolving closed;
- the **PROV attribution** a verifier emits;
- Security + Privacy Considerations (mid-chain key compromise, status availability, stale-replay
  vs the evaluator's `now`, issuer–key binding, layer conflation);
- an honest **implemented-vs-proposed inventory** against `solid-vc@3c1219b` and
  `solid-odrl feat/delegation-profile@18df183`.

No new namespace is introduced: the only vocabulary the note defines is the formal definition of
the five existing `svc:` agent-authz terms; the chain/revocation terms belong to the ODRL
delegation profile.

## Machine-readable companion

`spec.statements.ttl` is the **machine-readable normative-statement companion** (Turtle
sidecar): every normative statement as an anchored `spec:Requirement` with a verbatim
quote, RFC 2119 level, conformance-class binding, E/A-int/A-exist/P testability tag,
links into the [`agentic-solid-conformance`](https://github.com/jeswr/agentic-solid-conformance)
agent-authz-credential vector suite, and honest test-gap accounting. **Complementary —
`index.html` remains the sole normative text.** The companion pins the spec source commit
it was extracted from (`sc:specVersion`); a change to the spec's normative text and a
re-extracted companion must land in the same commit. Format/shapes/validator:
[`jeswr/spec-companion`](https://github.com/jeswr/spec-companion). Validate from a sibling
`spec-companion` checkout:

```sh
node ../spec-companion/tools/validate.mjs spec.statements.ttl --spec-html index.html
```

## Viewing

Open `index.html` in a browser (ReSpec renders client-side from `https://www.w3.org/Tools/respec/`),
or serve the directory statically. Design rationale per decision: [`DECISIONS.md`](./DECISIONS.md).

## Provenance

Drafted by Claude Fable 5 (AI-assisted; awaiting maintainer review) against primary sources
verified 2026-07-03: VC Data Model 2.0 (W3C REC 2025-05-15), VC Data Integrity 1.0 (REC
2025-05-15), Data Integrity EdDSA Cryptosuites 1.0 (REC 2025-05-15), Bitstring Status List 1.0
(REC 2025-05-15), the CCG work-item process, and the two reference implementations.
