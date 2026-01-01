# Strata

> A deterministic data language for canonical encoding and stable hashing.

**Same data → same bytes → same hash. Always.**

---

## 🧱 What Strata Is

- A **spec-first** data language
- Canonical by construction
- Deterministic across languages
- Designed for integrity, transport, and hashing
- Backed by golden test vectors

No ambiguity. No surprises.

---

## 🚫 What Strata Is Not

- Not a general-purpose programming language
- Not schema-first
- Not JSON/YAML with opinions
- Not forgiving or implicit

If something is unclear, it is a bug.

---

## 🧭 Northstar Governance

Strata is governed by frozen specifications called **Northstars**.

- **Northstar v1** — frozen, implemented
- **Northstar v2** — active development

Breaking changes only occur between Northstar versions.  
Within a Northstar, behavior is immutable.

---

## 🧪 Source of Truth

- 📜 Specification: `strata-spec/`
- ⚖️ Tests: golden vectors (tests are law)
- 🦀 Reference implementation: `strata-rs`

If code and spec disagree, the code is wrong.

---

## 🛠️ Current Capabilities

- `.st` text parsing
- Canonical `.scb` binary encoding
- Stable BLAKE3 hashing
- CLI (`compile`, `hash`, `fmt`)
- Full test coverage of Northstar v1

---

## 🧠 Philosophy

Strata optimizes for:

- Determinism over convenience
- Explicitness over magic
- Correctness over familiarity

Small by design. Sharp by intent.