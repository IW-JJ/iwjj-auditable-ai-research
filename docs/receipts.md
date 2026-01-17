# Receipts: Cryptographic Proof of AI Behavior

> A receipt is not a log. A receipt is a **proof**—a tamper-evident, independently verifiable artifact that binds what you asked, what happened, and what you got.

---

## The Problem with Logs

Every AI system produces logs. Logs are useful for debugging. But logs are not useful for trust because:

- Logs can be edited after the fact
- Logs require trusting whoever controls them
- Logs cannot be verified by users
- Logs prove nothing to third parties

When you ask an AI a question and it answers, you have no proof of:
- What data it actually accessed
- What model actually processed your query
- Whether your query was sent externally
- Whether your data was retained or deleted

You have only **claims**. Claims are not proof.

---

## What Is a Receipt?

A receipt is a cryptographically signed artifact that captures:

1. **Input binding** — A commitment to what was asked
2. **Routing decision** — Which processing path was taken and why
3. **Data accessed** — Which sources contributed to the response
4. **Output binding** — A commitment to what was returned
5. **Temporal proof** — When this happened
6. **Integrity seal** — Cryptographic guarantee that nothing was altered

Receipts are generated at query time and cannot be retroactively modified without detection.

---

## Properties of Valid Receipts

For a receipt to be meaningful, it must satisfy:

### 1. Integrity
The receipt cannot be modified after creation without invalidating its cryptographic seal.

### 2. Provenance
The receipt identifies who (or what system) generated it, with cryptographic attribution.

### 3. Completeness
The receipt captures the full decision chain, not just the final output.

### 4. Verifiability
Any party can verify the receipt's validity without trusting the issuer.

### 5. Non-repudiation
The issuer cannot later deny having generated the receipt.

---

## What Receipts Enable

With valid receipts, users can:

- **Prove** their data stayed local
- **Verify** which model processed their query
- **Audit** whether external systems were involved
- **Demonstrate** compliance to third parties
- **Detect** if a system's claims don't match its behavior

Receipts turn trust from a **social contract** into a **technical property**.

---

## What Receipts Do Not Reveal

Receipts are designed to prove behavior without leaking sensitive information:

- Receipts do not contain raw query text (only commitments)
- Receipts do not expose internal system architecture
- Receipts do not reveal proprietary algorithms
- Receipts can be verified without accessing the underlying data

This is the key insight: **you can prove what happened without revealing everything**.

---

## The Bigger Picture

Receipts are not a feature. They are infrastructure.

In a world where AI systems make consequential decisions, receipts provide the audit trail that makes accountability possible. Without them, AI is a black box. With them, AI becomes inspectable.

We believe receipts—or something like them—will eventually be required for any AI system handling sensitive data. We are building that infrastructure now.

---

## Open Questions

Receipt design involves unresolved challenges:

- How do you prove model behavior without revealing model weights?
- How do you make receipts useful to non-technical users?
- How do you handle receipts across distributed systems?
- How do you balance receipt detail with privacy?

We are researching these questions. We do not have all the answers yet.

---

*IWJJ Technologies LLC — Proof over promises.*
