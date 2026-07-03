<!-- AUTHORED-BY Claude Fable 5 -->

# Design decisions — agent-authz-credential-spec

One entry per non-obvious design call: what was chosen, the alternatives, and why. Newest at the
bottom. Companion to `@jeswr/solid-odrl`'s `docs/DECISIONS.md` (the policy half's record).

## D1. Unadopted CCG-shaped draft — `CG-DRAFT` ReSpec status + an explicit "not adopted" SOTD

**Chosen:** ReSpec `specStatus: "CG-DRAFT"`, `group: "cg/credentials"`, with an SOTD stating in
bold that the document is NOT an adopted CCG work item and naming the adoption prerequisite
(the [CCG work-item process](https://w3c-ccg.github.io/workitem-process/): a proposal plus
co-editors from more than one organisation — a maintainer-gated step).
**Alternatives:** (a) `specStatus: "unofficial"` (the ReSpec watermark form); (b) wait for CCG
adoption before drafting.
**Why:** matches the sibling `solid-webauthn-reauth-spec` house pattern (CG-DRAFT shape + honest
SOTD), keeps the document byte-compatible with what a CCG work item would publish (no rework at
adoption), and the SOTD carries the honesty that the status field alone cannot. (b) inverts the
process — CCG proposals are made *with* a draft in hand.

## D2. The split: this note = issuance + integrity; the ODRL profile = validity + scope

**Chosen:** exactly the layering the delegation profile's §10 pre-committed to. This note never
restates chain semantics (depth, intersection, prohibition strictness, duty accumulation) — it
cites them; the profile never does signature/status work — it requires it of the caller (§5).
The verification algorithm's Phase D is a black-box call to an `evaluateDelegated`-conforming
evaluator.
**Alternatives:** one merged spec; or duplicating the chain rules here "for readability".
**Why:** duplicated normative text drifts; a single citation boundary means a fix lands in one
place. The two artifacts also have different homes (CCG vs an ODRL profile) and different
reference implementations.

## D3. `credentialSubject.id` = the delegating principal (issuer = subject), not the agent

**Chosen:** the credential is the principal's self-signed assertion: subject `id` = issuer = the
delegator's WebID; the agent appears as the object of `svc:authorizes`.
**Alternatives:** subject `id` = the authorized agent (the "credential about the agent" reading,
closer to e.g. driving-licence-style VCs).
**Why:** (1) it is what `@jeswr/solid-vc`'s shipped `buildAgentAuthorizationCredential` produces
(`main@3c1219b`) — specifying the other shape would orphan the only implementation on day one;
(2) semantically the claim *is* about the principal ("I authorize…"): the delegator is the party
whose state of affairs the credential attests, and issuer-as-subject makes the self-assertion
explicit; (3) it sidesteps VC-2.0 holder-binding questions ("is the subject presenting?") that
don't fit here — the presenter is the *leaf delegate*, authenticated by transport (Solid-OIDC /
DPoP), and Phase D checks that identity against the leaf assignee, which is stronger than any
subject-is-holder heuristic.

## D4. Policy bound by CONTENT (embed, or `relatedResource` digest); bare IRI references rejected

**Chosen:** a conforming credential either embeds the hop Agreement in the claim graph
(RECOMMENDED — the Data Integrity proof then covers every policy triple) or references it by IRI
plus a VCDM 2.0 §5.3 `relatedResource` digest (`digestSRI`/`digestMultibase`); a chain verifier
MUST reject a digest-less reference (`POLICY_INTEGRITY`).
**Alternatives:** (a) allow the bare `svc:policy <iri>` reference solid-vc emits today; (b) mint
a bespoke hash property; (c) embedding only.
**Why:** (a) is an integrity hole — the signer would be committed to whatever the IRI serves
*later*; a swapped policy document re-scopes the "signed" delegation without touching the
signature. (b) reinvents `relatedResource`, which is the standard mechanism for exactly this.
(c) would forbid a legitimate pattern (large shared policies, content-addressed storage) that the
standard digest covers. The gap between this rule and the current solid-vc builder is recorded
honestly in the implementation-status table rather than papered over.

## D5. No credential→credential chain edge; the policy graph is the chain spine

**Chosen:** mint nothing. Hop credentials are matched to chain positions by the policy they bind;
the order comes solely from `odrld:delegatedUnder` edges *inside the signed policy content*;
the verifier requires exactly one verified credential per policy.
**Alternatives:** a `svc:parentCredential` property linking hop credential i to credential i−1.
**Why:** the edge already exists in the profile's vocabulary, inside signed bytes — a second,
credential-level edge would be redundant state that can disagree with the policy-level edge
(and any disagreement rule adds attack surface). It would also break the "the policy chain is
verifiable by pure-ODRL tooling" property. Zero minted terms keeps the note a pure profile of
VC 2.0 + the delegation profile.

## D6. Revocation disagreement resolves as the UNION of both layers (fail-closed)

**Chosen:** the effective revoked set = Bitstring-revoked credentials (mapped to their bound
policy IRIs) ∪ trusted `odrld:Revocation` statements. Revoked-in-either = revoked; a clear bit
never overrides a statement, a missing statement never overrides a set bit. Status
unavailability = deny.
**Alternatives:** (a) credential layer wins (a VC-native verifier's instinct); (b) policy layer
wins; (c) require both to agree before denying.
**Why:** the two layers have different *authority reach* — a hop's status list is controlled
only by that hop's issuer, while `odrld:Revocation` gives ancestors (the owner) a kill switch
over hops they never issued. Any precedence rule (a)/(b) silences one legitimate revoker; (c) is
fail-open. Union is the only composition where every party who legitimately can revoke,
effectively can. The deny-on-unavailability cost (a status outage DoSes delegates) is accepted
and documented, because the inverse — skip the check — makes revocation unenforceable, which is
strictly worse for an *authorization* credential.

## D7. Revocation-purpose monotonicity; suspension mapped but never bridged to `odrld:Revocation`

**Chosen:** purpose `"revocation"` is one-way (issuers MUST NOT clear a set bit; verifiers
SHOULD NOT un-revoke on a later clear read); `"suspension"` maps to deny-while-set and MUST NOT
be expressed as `odrld:Revocation`.
**Why:** `odrld:Revocation` is a monotonic published statement — there is no un-publish with
teeth — so only the irreversible status purpose may bridge to it; bridging suspension would turn
every temporary hold into a permanent policy death. Verifier-side monotonicity closes the
"attacker briefly flips the bit back during a cache window" replay.

## D8. Summary claims (`svc:action`/`svc:target`) kept, but demoted to informative

**Chosen:** keep the existing solid-vc claims as OPTIONAL display/indexing summaries that a
chain verifier MUST ignore for authorization; auditors flag summary-exceeds-policy.
**Alternatives:** (a) drop them (the policy says it all); (b) make them normative narrowing
constraints intersected with the policy.
**Why:** (a) breaks the shipped builder and loses genuinely useful indexable metadata ("show me
credentials touching this dataset" without evaluating chains). (b) creates a second, weaker
authorization language whose interaction with ODRL semantics (constraints, subsumption) would
need its own spec — the exact conflation §Security warns about. Informative-only is the one
position with no security weight.

## D9. Verifier `now` is a single instant across all phases; audit-time replay explicitly allowed

**Chosen:** one evaluation instant for credential windows, status reads, and
`evaluateDelegated`; a separate informative allowance for re-running verification at a
historical instant for dispute audit (access decisions always use the current instant).
**Why:** per-phase clocks re-open the stale-replay gap the phases individually close (credential
checked at t₁, policy at t₂). The audit allowance is what makes expired credentials evidentially
useful — the vision paper's dispute walk needs "authority held *then*", which a now-only
algorithm cannot answer; making it informative keeps the normative surface small.

## D10. Root grant may be trust-anchored without a credential — but only by explicit configuration

**Chosen:** the fully-credentialed chain is the normative baseline every verifier MUST support;
an uncredentialed root is permitted only via explicit verifier configuration (owner-controlled,
integrity-protected retrieval), never by default.
**Alternatives:** (a) require a root credential always; (b) leave root anchoring wholly to the
caller (as the ODRL profile does).
**Why:** (a) is redundant where the verifier IS the owner's own resource server (it already
knows its root policies — self-issuing a credential adds bytes, not trust); (b) is the profile's
correct posture for a pure evaluator but too loose for this note, whose whole job is
authenticating hops. Explicit-config default-off keeps the fail-closed posture.

## D11. Issuer–key binding: document-resolved control REQUIRED; the prefix heuristic named as unsafe

**Chosen:** normative MUST to resolve the verification method within a controller document
(WebID profile / DID document `assertionMethod`), with a Security Consideration explicitly
calling the string-prefix heuristic unsafe — and the implementation-status table marking
solid-vc's *default* `isControlledBy` (that very heuristic) as the gap, with its override seam
as the compliance path.
**Why:** same-host multi-tenant WebIDs make prefix matching a real vulnerability, not a
theoretical one; and the honest thing to do with a shipped-but-insufficient default is to name
it, not to silently spec around it.
