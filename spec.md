# Ed25519 Seed Knowledge Proof Spec

## Overview

This document specifies a proof system for demonstrating knowledge of the Ed25519 seed used to derive a signing key. The prover wants to convince a verifier that:

1. it knows a seed `s`,
2. `s` is committed to by a public commitment `Com(s)`, and
3. `s` is related to an Ed25519 key derivation flow.

There are two target constructions:

- an **end-to-end sound construction**, which binds the seed commitment all the way to the Ed25519 public key;
- a **lighter construction**, which is cheaper to prove but only binds the seed commitment to a hash of the derived secret material, while relying on a separate signature to connect the proof to an Ed25519 public key.

The lighter construction is not fully end-to-end sound, but may be a practical tradeoff when proof cost matters more than full binding.

## Terminology

- `s`: Ed25519 seed. Typically 32 bytes.
- `H_seed`: the hash function used in Ed25519 secret expansion from the seed.
- `sk_expanded`: the expanded secret material derived from `s`.
- `a`: the secret scalar used for Ed25519 public-key derivation after clamping.
- `pk`: the Ed25519 public key.
- `Com(s)`: a binding commitment to `s`.
- `t`: a digest derived from the secret material in the lighter construction.
- `pi`: the STARK proof.

This spec intentionally separates the abstract statement from the concrete hash and commitment choices. The implementation should instantiate those choices explicitly.

## Goals

- Prove knowledge of an Ed25519 seed inside a STARK.
- Bind that proof to a public commitment to the seed.
- Support a strong mode that binds directly to the Ed25519 public key.
- Support a cheaper mode that is close to the desired statement and may be operationally sufficient.

## Non-Goals

- Hiding the public key.
- Proving possession of an arbitrary Ed25519 private key format outside the seed-based derivation path.
- Standardizing one specific commitment scheme or one specific STARK-friendly hash in this document.
- Replacing normal Ed25519 signatures for authentication outside the proof system.

## Background

For Ed25519, the usual derivation flow is:

1. start with a seed `s`;
2. compute `H_seed(s)`;
3. split the output into secret material;
4. clamp the scalar portion to obtain `a`;
5. compute `pk = a * B`, where `B` is the Ed25519 basepoint.

The strongest statement is therefore a proof that the committed seed is exactly the seed from which the public key was derived.

The main cost driver is the amount of non-native or elliptic-curve work that must be represented in the STARK. In particular, deriving and constraining the Ed25519 public key in-circuit is materially more expensive than constraining only hash-based relations.

## Construction A: End-to-End Sound

### Statement

The prover proves knowledge of a seed `s` such that:

1. `Com(s)` is the published commitment to `s`;
2. `sk_expanded = H_seed(s)`;
3. `a = Clamp(sk_expanded[0..31])`;
4. `pk = a * B`.

### Public Inputs

- `Com(s)`
- `pk`

### Private Witness

- `s`
- intermediate values needed to prove the Ed25519 derivation, including `sk_expanded`, `a`, and any curve arithmetic witness data required by the STARK representation

### Soundness Target

This construction proves the exact intended statement:

> The prover knows a seed committed by `Com(s)`, and the Ed25519 public key `pk` was derived from that same seed.

If the commitment scheme is binding and the STARK is sound, the verifier obtains end-to-end binding from commitment to public key.

### Advantages

- Strongest security statement.
- No external authentication step is needed to connect the proof to the Ed25519 key.
- Clean semantics for downstream consumers.

### Costs

- Highest proving cost.
- Requires constraining Ed25519 scalar derivation and public-key derivation inside the STARK.
- May require nontrivial engineering for curve arithmetic, byte encoding, and hash compatibility.

## Construction B: Lightweight Binding

### Statement

The prover proves knowledge of a seed `s` such that:

1. `Com(s)` is the published commitment to `s`;
2. `sk_expanded = H_seed(s)`;
3. `t = H_bind(sk_expanded)` or `t = H_bind(a)`, depending on the final instantiation;
4. `t` matches the published public input.

Separately, outside the STARK, the prover uses the Ed25519 key corresponding to the same derived secret material to sign or authenticate the proof.

### Public Inputs

- `Com(s)`
- `t`

### Private Witness

- `s`
- intermediate values needed to derive `sk_expanded`
- if `t` is defined over a reduced form such as `a`, then that derived value as well

### External Authentication

After generating `pi`, the prover authenticates the proof transcript using the Ed25519 key derived from the same seed lineage. At minimum, the signed message should domain-separate the protocol and bind to:

- the proof `pi` or a hash of `pi`,
- the statement identifier,
- the verifier challenge context if applicable.

This step demonstrates operational control over an Ed25519 signing key, but the STARK itself does not prove that the authenticated public key is the one uniquely implied by `Com(s)`.

### Security Characterization

This construction proves:

> The prover knows a seed committed by `Com(s)`, and this seed derives secret material whose digest is `t`.

Combined with an external Ed25519 signature, it also shows:

> The prover controls some Ed25519 key used to authenticate the proof.

What it does **not** prove is:

> The authenticated Ed25519 public key is exactly the one derived from the committed seed.

That missing link is why this construction is not end-to-end sound.

### Advantages

- Much cheaper than deriving and constraining the full Ed25519 public key in-circuit.
- Keeps most of the proof workload in hash and commitment constraints.
- Likely sufficient when the application only needs a strong heuristic link rather than a strict cryptographic one.

### Limitations

- The proof input `t` is not itself a public key.
- A verifier must separately process an Ed25519 signature.
- There is no in-circuit guarantee that the signing public key is bound to `Com(s)`.

## Recommended Definition of `t`

There are two reasonable choices:

1. `t = H_bind(sk_expanded)`
2. `t = H_bind(a)`

Using `a` gives a more canonical value because it is the clamped secret scalar that actually determines the public key. Using `sk_expanded` may be simpler if the implementation already exposes the full hash output and wants to avoid extra normalization logic in the statement definition.

The preferred choice should be:

- `t = H_bind(a)` if the implementation can represent `a` cleanly and canonically;
- otherwise `t = H_bind(sk_expanded)` as an implementation-friendly fallback.

Whichever choice is made must be fixed in the protocol and domain-separated so that `t` cannot be confused with other hashes.

## Commitment Requirements

The commitment scheme used for `Com(s)` should satisfy at least:

- **binding**, so the prover cannot open the same commitment to multiple seeds;
- **efficient in-circuit verification**, or efficient native recomputation if the commitment is simply recomputed inside the STARK;
- **clear encoding rules** for the seed bytes.

If hiding is required by the application, the commitment should also be computationally hiding, but hiding is not strictly necessary for the core knowledge statement.

## Encoding Requirements

The protocol must define:

- seed length and byte order;
- exact Ed25519 derivation path being modeled;
- exact clamping rules;
- exact encoding of `a`;
- exact definition of `pk`;
- exact serialization format for `Com(s)` and `t`;
- domain separators for all hashes used outside standard Ed25519 derivation.

These rules must be frozen before interoperability testing. Most failures in systems like this come from ambiguous byte-level definitions rather than from the high-level cryptography.

## Proof Interface

### Construction A

Prover input:

- private witness: `s`
- public input: `Com(s)`, `pk`

Verifier checks:

- STARK verification passes on public input `(Com(s), pk)`

### Construction B

Prover input:

- private witness: `s`
- public input: `Com(s)`, `t`

Verifier checks:

1. STARK verification passes on public input `(Com(s), t)`.
2. The provided Ed25519 signature verifies under the claimed public key.
3. The signed message binds to the proof and protocol context.

## Threat Model Notes

### Construction A

An adversary should not be able to:

- produce a valid proof for `(Com(s), pk)` without knowing a seed consistent with both values;
- open `Com(s)` to a different seed after the fact;
- exploit ambiguous encodings to satisfy the circuit with a malformed derivation path.

### Construction B

An adversary should not be able to:

- produce a valid proof for `(Com(s), t)` without knowing a seed consistent with both values;
- reuse a valid proof with an unrelated signature if the signed message properly binds to `pi`;
- exploit ambiguity in the definition of `t`.

However, Construction B may still allow a prover to present:

- a valid proof about one seed commitment, and
- a valid signature from a different Ed25519 key,

unless there is an additional mechanism outside the STARK that links the authenticated public key to the derived secret represented by `t`.

## Implementation Guidance

The implementation should be staged in the following order:

1. define exact byte-level semantics for seed expansion;
2. define `Com(s)`;
3. implement and test Construction B first, because it is simpler and cheaper;
4. add transcript signing rules for Construction B;
5. implement Construction A once the full Ed25519 in-circuit cost is acceptable.

This progression gives a usable system early while preserving a path to the stronger statement later.

## Open Design Questions

- Which hash function should be used for `Com(s)`?
- Which hash function should be used for `H_bind`?
- Should `t` bind to `sk_expanded` or only to the clamped scalar `a`?
- Does the application need hiding or only binding for `Com(s)`?
- Is the external Ed25519 signature in Construction B sufficient for the target application, or is full end-to-end soundness required?
- Can the STARK system afford native Ed25519 public-key derivation, or is a separate gadget required?

## Recommended Position

For a production-oriented first version, Construction B is the pragmatic choice if the application can tolerate the weaker binding claim. It proves seed knowledge and commitment consistency, and it can be paired with normal Ed25519 authentication for operational control.

If the application needs the strict statement that a specific public key was derived from the committed seed, Construction A is the correct target and Construction B should be treated only as an approximation.
