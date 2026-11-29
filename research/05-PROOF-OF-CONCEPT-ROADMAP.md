# Proof-of-Concept Roadmap: Proof-Carrying Data Streams (PCDS)

**Strongest candidate:** PCDS (H1) — see `01-FULL-RESEARCH-REPORT.md` for full hypothesis and `04-DEEP-ANALYSIS-TOP-3.md` for deep dive.

**Goal:** Build a working prototype demonstrating self-verifying data — every data unit carries a cryptographic proof of its own validity and history, verified by the receiver without trusting the sender.

**Constraint:** Software only. No custom hardware. No AI as the core. This roadmap is for a future build phase — **no code is written in this research phase** (per mission instructions).

---

## What the Prototype Proves

The prototype demonstrates three capabilities that do not exist together in any deployed system:

1. **Self-verification:** Data verifies itself offline. No server, no CA, no network call.
2. **History binding:** Each data unit is cryptographically chained to its predecessors. Tampering with history is detectable.
3. **Property-based trust:** Data carries proofs for specific properties (not just "signed by X"), verifiable by anyone.

If these three work, PCDS is viable. If any fails, the concept needs revision.

---

## Phase 0: Design (Weeks 1–2)

### 0.1 Define the Envelope Format

Specify the PCDS envelope (see `04-DEEP-ANALYSIS-TOP-3.md` §1.1):

```
Envelope = {
  data: bytes,
  property_id: string,
  proof: bytes,
  history_hash: bytes,
  producer_id: bytes,
  timestamp: int,
}
```

**Decisions to make:**
- Serialization format (JSON? CBOR? Protobuf?). Recommendation: CBOR (binary, compact, well-supported).
- Hash function (SHA-256? BLAKE3?). Recommendation: BLAKE3 (fast, modern).
- Signature scheme (Ed25519? ECDSA?). Recommendation: Ed25519 (fast, secure).
- Proof system for Phase 1 (Merkle proofs — no SNARKs needed yet).

### 0.2 Define Phase 1 Properties

Start with two properties only:

1. **`integrity.membership`:** "This data belongs to the declared set S, attested by producer P."
   - Proof: Merkle proof + signature.
   - Use case: Sensor data, file chunks, log entries.

2. **`integrity.chain`:** "This data follows the previous data in a tamper-evident chain."
   - Proof: Hash chain (`history_hash = H(prev_hash || data)`).
   - Use case: Audit logs, financial records, supply-chain events.

**Do not** attempt derivation proofs (SNARKs) in Phase 1. Integrity first.

### 0.3 Define the Threat Model

- **Adversary:** Can intercept, modify, reorder, duplicate, or forge data. Cannot break cryptographic primitives. Cannot steal producer keys (Phase 1 assumption).
- **Guarantees:** Modified data is detected. Forged data (without producer key) is detected. Reordered data is detected (via chain). Duplicated data is detected (via chain + timestamp).
- **Non-goals (Phase 1):** Key compromise, Sybil attacks, privacy (proofs may leak metadata).

**Deliverable:** Design document with envelope spec, property definitions, and threat model.

---

## Phase 1: Integrity-Only Prototype (Weeks 3–6)

### 1.1 Producer Library

Build a library that:
- Takes raw data + property_id.
- Computes Merkle proof (for `integrity.membership`) or hash chain (for `integrity.chain`).
- Signs the envelope with the producer's key.
- Outputs a PCDS envelope.

**Implementation notes:**
- Use existing libraries: BLAKE3 (hashing), Ed25519 (signing), Merkle tree (proofs).
- Key generation: Ed25519 keypair. Store private key securely (Phase 1: file; later: HSM).
- Batching: For streaming data, batch N data units into a Merkle tree; one proof per batch (amortizes cost).

### 1.2 Verifier Library

Build a library that:
- Takes a PCDS envelope + producer's public key.
- Verifies the proof (Merkle proof or hash chain).
- Verifies the signature.
- Returns accept/reject + reason.

**Implementation notes:**
- Verification must be fast (milliseconds). Merkle proof verification is O(log n) hashes.
- Verifier must work offline (no network calls).
- Verifier must be standalone (single binary or library).

### 1.3 Demo Application

Build a demo showing PCDS in action:

**Demo scenario: Sensor stream with tamper detection**
1. A simulated sensor produces readings (temperature, humidity) every second.
2. Each reading is sealed into a PCDS envelope (Merkle proof + signature + chain).
3. Envelopes are transmitted over an untrusted channel (simulated: a file, a network socket, or a message queue).
4. A verifier receives envelopes and checks each one.
5. **Attack simulation:** An adversary modifies one reading in transit. The verifier detects the tampering and rejects that envelope (and all subsequent ones in the chain).
6. **Replay simulation:** An adversary replays an old envelope. The verifier detects the replay (chain break + timestamp check).

**Success criteria:**
- Honest data: 100% acceptance.
- Tampered data: 100% rejection.
- Replayed data: 100% rejection.
- Verification time: < 10ms per envelope (including batch amortized).

**Deliverable:** Working producer + verifier + demo. This is the core proof-of-concept.

---

## Phase 2: Derivation Proofs (Weeks 7–10)

### 2.1 Add SNARK-Based Derivation Proofs

Extend PCDS with a third property:

3. **`derivation.correct`:** "This output was correctly computed from inputs I using function F."
   - Proof: SNARK (or STARK) proving `output = F(inputs)`.
   - Use case: Data transformations, aggregations, ML inference results.

**Implementation notes:**
- Choose a SNARK library (e.g., Groth16 for small proofs, or a STARK for transparency).
- Compile function F into a circuit. For Phase 2, use a simple F (e.g., `output = sum(inputs)` or `output = avg(inputs)`).
- Producer generates proof; verifier checks proof in milliseconds.

### 2.2 Demo Extension

Extend the sensor demo:
1. Sensor produces raw readings (sealed with Phase 1 proofs).
2. An aggregator computes hourly averages.
3. The aggregator seals each average with a derivation proof: "this average = F(raw readings)."
4. A verifier checks both the raw readings (Phase 1) and the averages (Phase 2).
5. **Attack simulation:** Aggregator lies about the average. Verifier detects the lie (proof fails).

**Success criteria:**
- Correct averages: accepted.
- Incorrect averages: rejected.
- Proof generation time: acceptable for demo (seconds, not milliseconds — SNARK proving is slow).
- Proof verification time: < 100ms.

**Deliverable:** Derivation proofs working for a simple function. This proves PCDS extends beyond integrity to correctness.

---

## Phase 3: Property Registry and Trust (Weeks 11–14)

### 3.1 Property Registry

Define a registry of properties that producers can claim and verifiers can check:

```
Property = {
  id: string,                    // e.g., "sensor.calibrated.v1"
  description: string,           // human-readable
  proof_type: enum,              // membership | chain | derivation
  verifier: code,                // how to verify (reference implementation)
  trust_root: bytes,             // who authorizes producers for this property
}
```

**Phase 3 properties:**
- `sensor.calibrated.v1`: Sensor was calibrated within the last 90 days.
- `finance.audited.v1`: Financial record was audited by an authorized auditor.
- `data.fresh.v1`: Data is less than 24 hours old.

### 3.2 Trust Model

Producers must be authorized for properties. Phase 3 uses a simple model:
- A trust root (public key) authorizes producers.
- Producers sign envelopes with their keys.
- Verifiers check: (1) proof is valid, (2) producer is authorized by trust root.

**Future work (not Phase 3):** Decentralized trust (web of trust, threshold signatures, transparency logs).

### 3.3 Demo Extension

Extend the demo with property-based trust:
1. Only calibrated sensors can produce `sensor.calibrated.v1` envelopes.
2. Verifier checks calibration property before accepting data.
3. **Attack simulation:** An uncalibrated sensor produces data. Verifier rejects it (unauthorized producer).

**Success criteria:**
- Authorized producers: accepted.
- Unauthorized producers: rejected.
- Property registry is extensible (new properties can be added without changing the envelope format).

**Deliverable:** Property-based trust working. This proves PCDS supports meaningful properties beyond integrity.

---

## Phase 4: Performance and Scale (Weeks 15–18)

### 4.1 Benchmarking

Measure:
- Proof generation time (per envelope, per batch).
- Proof verification time.
- Envelope size overhead (proof + metadata vs. raw data).
- Throughput (envelopes per second).

**Targets:**
- Verification: < 1ms per envelope (amortized with batching).
- Overhead: < 10% of data size (for typical sensor readings).
- Throughput: > 10,000 envelopes/second (single-threaded).

### 4.2 Optimization

- **Batching:** Merkle proofs amortize over batches. Larger batches = smaller per-envelope overhead.
- **Incremental verification:** Verify chain incrementally (only check new envelope, not entire history).
- **Parallel verification:** Verify multiple envelopes in parallel (proofs are independent).

### 4.3 Scale Demo

Demonstrate with 1M envelopes:
- Generate 1M sensor readings, seal them, transmit, verify.
- Measure time, memory, and overhead.
- Show that PCDS scales to realistic data volumes.

**Deliverable:** Benchmark report. This proves PCDS is practical, not just theoretical.

---

## Phase 5: Documentation and Open Source (Weeks 19–20)

### 5.1 Documentation

- Envelope format specification.
- Producer and verifier API documentation.
- Demo walkthrough.
- Threat model and limitations (honest: what PCDS does NOT guarantee).

### 5.2 Open Source

- Publish producer and verifier libraries.
- Publish demo application.
- Publish benchmarks.
- Invite community feedback and contributions.

**Deliverable:** Public repository with working code, docs, and demos. This is the proof-of-concept — not a product, but evidence that PCDS works.

---

## Timeline Summary

| Phase | Weeks | Deliverable |
|---|---|---|
| 0. Design | 1–2 | Envelope spec, properties, threat model |
| 1. Integrity | 3–6 | Producer + verifier + sensor demo |
| 2. Derivation | 7–10 | SNARK proofs + aggregation demo |
| 3. Trust | 11–14 | Property registry + authorization demo |
| 4. Performance | 15–18 | Benchmarks + 1M-envelope scale demo |
| 5. Open source | 19–20 | Public repo + documentation |

**Total: 20 weeks** for a complete proof-of-concept. Phase 1 alone (6 weeks) proves the core concept.

---

## Success Criteria (Overall)

The proof-of-concept succeeds if:

1. ✅ Data verifies itself offline (no server, no network).
2. ✅ Tampering is detected (100% rejection of modified data).
3. ✅ History is bound (reordering/replay detected).
4. ✅ Derivation proofs work (incorrect computations rejected).
5. ✅ Property-based trust works (unauthorized producers rejected).
6. ✅ Performance is acceptable (verification < 1ms amortized, overhead < 10%).
7. ✅ Scale is demonstrated (1M envelopes processed).

If all 7 pass, PCDS is validated as a practical technology. If any fail, the failure mode informs whether PCDS needs revision or is impractical.

---

## What This Roadmap Does NOT Do

- **No custom hardware.** Everything runs on standard computers.
- **No AI as the core.** PCDS is cryptography and data formats. AI is not involved.
- **No blockchain required.** PCDS works without a blockchain. (Blockchain can be used for trust roots, but is not required.)
- **No product.** This is a proof-of-concept, not a commercial product. No business model, no marketing, no users.
- **No code in this phase.** This roadmap is a plan. Code comes after research approval.

---

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Proof generation too slow | Medium | High | Batching; start with integrity (fast); SNARKs only for Phase 2 |
| Envelope overhead too large | Medium | Medium | Batching; compact serialization (CBOR); succinct proofs |
| Key management unsolved | High | Medium | Phase 1: simple file-based keys. Phase 3: trust root. Future: decentralized |
| Nobody adopts it | High | Low (for PoC) | PoC proves feasibility; adoption is a separate problem |
| SNARK trusted setup required | Medium | Low | Use STARKs (transparent) or Groth16 with ceremony |

---

## Conclusion

PCDS is the strongest candidate because its proof-of-concept is concrete, its foundations are proven, and its success criteria are clear. The 20-week roadmap above takes PCDS from design to open-source prototype. Phase 1 (6 weeks) alone proves the core concept.

**This roadmap is a plan, not a build.** Per the mission's strict instructions ("Do not build anything yet. Do not start coding."), no code is written in this research phase. The roadmap exists so that, if the research is approved, the build phase has a clear path.

See `06-SOURCES-REFERENCES.md` for the papers and projects that support this roadmap.
