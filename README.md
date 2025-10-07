# 🛡️ ProofLock

### Immutable Document Verification Protocol on Stacks

ProofLock is a cryptographically secure proof-of-existence system that anchors document hashes to the Bitcoin blockchain via Stacks. It enables decentralized, tamper-proof verification of document authenticity—without ever revealing the underlying content.

---

## 🧭 System Overview

ProofLock allows users to register SHA-256 hashes of documents, effectively timestamping them on-chain. This mechanism is particularly useful for:

* Intellectual property protection
* Legal agreements
* Confidential document existence
* Regulatory compliance

Each attestation creates a permanent, verifiable record, leveraging the **security and finality of Bitcoin** through the **Stacks** layer.

---

## 🔐 Key Features

* **Immutable Attestations**: Anchors SHA-256 hashes to the Stacks blockchain, creating tamper-proof existence proofs.
* **Zero Knowledge**: Underlying content is never revealed—only the hash is stored.
* **Two-Party Registration**: Allows attestation issuer to designate a subject (e.g., document recipient or beneficiary).
* **On-Chain Verification**: Anyone can verify document integrity by submitting a hash for comparison.
* **Hash Indexing**: Enables efficient lookup and deduplication.
* **Protocol Versioning**: Allows for controlled contract upgrades.
* **Built-in Governance**: Only the contract owner can perform administrative actions.

---

## ⚙️ Contract Architecture

### 📄 Modules

#### 1. **Attestation Registry (`attestations`)**

Stores the core metadata for each attestation:

```clarity
{
  attestation-id: uint,
  issuer: principal,
  subject: principal,
  content-hash: (buff 32),
  created-at: uint,
  block-height: uint,
  is-verified: bool
}
```

#### 2. **Hash Index (`hash-index`)**

Efficient reverse-lookup for hash-based searches:

```clarity
{
  content-hash: (buff 32) => {
    attestation-id: uint,
    verification-count: uint
  }
}
```

#### 3. **User Stats (`user-stats`)**

Tracks attestation activity per user:

```clarity
{
  user: principal => {
    total-attestations: uint
  }
}
```

---

### 🔄 Data Flow

#### 1. **Create Attestation**

* Issuer submits a SHA-256 hash + recipient (subject).
* The contract validates inputs, creates a unique `attestation-id`, stores metadata, and updates indices.

#### 2. **Verify Attestation**

* Any user submits an `attestation-id` + `provided-hash`.
* The contract checks if the hashes match.

  * If yes: `is-verified` is set to true and the verification count is incremented.
  * If no: returns false without modifying state.

---

## 🧱 Public Functions

| Function                                   | Description                                     |
| ------------------------------------------ | ----------------------------------------------- |
| `create-attestation(subject, hash)`        | Registers a new attestation                     |
| `verify-attestation(attestation-id, hash)` | Validates a hash against a stored record        |
| `update-protocol-version(new-version)`     | Admin-only version control                      |
| `get-attestation(attestation-id)`          | Fetches an attestation record                   |
| `get-user-stats(user)`                     | Returns total attestations by a user            |
| `get-total-attestations()`                 | Returns global attestation count                |
| `get-protocol-version()`                   | Returns current protocol version                |
| `hash-exists(hash)`                        | Checks if a hash has been registered            |
| `get-verification-count(hash)`             | Returns how many times a hash has been verified |

---

## 🚫 Error Codes

| Code   | Meaning                                |
| ------ | -------------------------------------- |
| `u100` | Unauthorized action                    |
| `u101` | Invalid attestation ID                 |
| `u102` | Attestation not found                  |
| `u103` | Invalid hash (must be 32 bytes)        |
| `u104` | Invalid principal (e.g., burn address) |
| `u105` | Invalid protocol version               |
| `u106` | Self-attestation is not allowed        |

---

## 🔐 Security Considerations

* Attestations are **non-reversible** and **immutable** once created.
* Document contents **must never be stored on-chain**—only their SHA-256 fingerprint.
* Self-attestation is explicitly **prohibited** to avoid spoofing.
* The contract owner can upgrade the protocol version, but **cannot alter attestations**.

---

## 🔗 Tech Stack

* **Language**: [Clarity](https://docs.stacks.co/docs/clarity/overview) (smart contracts for Stacks)
* **Blockchain**: [Stacks](https://stacks.co/) — secured by Bitcoin via Proof-of-Transfer (PoX)
* **Hashing Algorithm**: SHA-256 (32-byte)

---

## 🧪 Example Usage

### Register a document hash

```clarity
(create-attestation 'SP3...XYZ (sha256 "My Confidential Agreement"))
```

### Verify document integrity

```clarity
(verify-attestation u1 (sha256 "My Confidential Agreement"))
```

---

## 🏁 Future Improvements (optional roadmap)

* Support for hash chaining (Merkle Trees for bulk attestation)
* Time-lock attestations (delayed visibility)
* Integration with off-chain oracles for notarization

---

## 📜 License

MIT License. Use responsibly.
