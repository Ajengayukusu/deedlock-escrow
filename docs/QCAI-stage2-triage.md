# QCAI Audit — DeedLockEscrow — Stage 2 Triage

- **Project:** DeedLock (DeedLockEscrow)
- **Audit date:** 29 November 2026 (PDF generated 11/29/2026, 7:22:14 AM)
- **Audit mode:** QoreChain dashboard (dashboard.qorechain.io/audit), Testnet, Blockchain = **qorechain** (not Auto-detect), NAME = DeedLockEscrow
- **Source audited:** `flattened/DeedLockEscrow.flattened.sol` (1,421 lines, 54,693 bytes), fetched fresh from `https://raw.githubusercontent.com/Ajengayukusu/deedlock-escrow/main/flattened/DeedLockEscrow.flattened.sol` on 29 Nov 2026 — byte-identical to the repo copy and to the deployed source.
- **Deployed contract:** `0xb6d7B326F44729772dbAD5B094B61E40C1a71b07`
- **Report file:** `docs/QCAI-audit-stage2.pdf` (this repo)

## Verified scores (from PDF text, not from the browser view)

| Field | Value |
|---|---|
| Overall Security Score | **78/100** |
| Risk Level | **MEDIUM** |
| Quantum Readiness | **QUANTUM-SAFE** |
| Total vulnerabilities | **5** (1 HIGH, 2 MEDIUM, 1 LOW, 1 INFO) |
| Blockchain (PDF) | **qorechain** ✅ |

Executive summary (PDF): the contract demonstrates strong quantum-safe design using ML-DSA-87 signatures and QoreChain's PQC precompiles; medium-severity concerns regarding PQC key verification, potential reentrancy risks, and input validation; architecture sound with proper separation of concerns; overall a robust quantum-safe escrow system with room for minor improvements in code quality and security boundaries.

## Note on PDF line numbers

The line numbers printed in the PDF (`DeedLockEscrow.sol:270`, `:340`, `:200`, `:252`, `:103`) do **not** match the repo file `contracts/DeedLockEscrow.sol` (600 lines) exactly. The triage below identifies every finding by function and code content, and cites the **actual** line numbers in `contracts/DeedLockEscrow.sol` (verified by reading the file). The findings describe real code that exists in the contract; only the PDF's line mapping is shifted.

## Note on the score vs. stage 1 (72/100)

The contract source is **unchanged** since the stage 1 run on 26 Nov 2026 (the flattened source audited today is byte-identical to the deployed source). The score difference (72 → 78) is **not a code improvement or regression**: the analyzer produced a different finding set for the same source — four of the five findings are the same themes as stage 1, and the fifth is a positive confirmation. The two scores are not directly comparable.

## Triage

### 1. Inconsistent PQC Key Verification Logic — HIGH — PDF: `DeedLockEscrow.sol:270`; actual: `contracts/DeedLockEscrow.sol:222`, in `_verifyPqc` (starts line 200)

**Claim:** the PQC verification logic in `_verifyPqc` uses `keccak256(pubkey) != keccak256(onchainPubkey)` for comparison, which is supposedly vulnerable to collision attacks and does not properly validate the public-key bytes.

**Verdict: FALSE POSITIVE.**

**Evidence:**
- `contracts/DeedLockEscrow.sol:222`: `if (keccak256(pubkey) != keccak256(onchainPubkey)) revert PqcPubkeyMismatch();`
- Comparing keccak256 hashes of two byte arrays is a standard, cryptographically sound equality test in Solidity. Producing a different `pubkey` with the same keccak256 hash requires a second-preimage attack on a 256-bit hash — computationally infeasible. Hash equality therefore implies byte equality for all practical purposes; the check achieves exactly what a byte-by-byte comparison would.
- The presented key must hash-match the key actually registered on chain for `msg.sender` (returned by `pqcKeyStatus`, lines 207–215). Any malformed or attacker-chosen key fails unless it is byte-identical to the registered key, so no separate length/structure check can add security here — the registered key is the reference, and only its exact bytes pass.
- The "collision attack" claim misunderstands keccak256 preimage resistance. Same finding as stage 1 finding 1, same verdict. No code change.

### 2. Potential Reentrancy in Non-Reentrant Context — MEDIUM — PDF: `DeedLockEscrow.sol:340`; actual: `_pay` definition line 592; call sites lines 377, 415, 469–470

**Claim:** despite the `nonReentrant` modifier, `_pay` performs external calls to an ERC20 token and native transfers, which could potentially cause reentrancy if those calls are made maliciously.

**Verdict: FALSE POSITIVE (mitigated by design).**

**Evidence:**
- Every caller of `_pay` carries the `nonReentrant` modifier: `approveRelease` (line 334), `claimRefund` (line 387), `arbitrate` (line 437). A re-entering call reverts on the guard (`ReentrancyGuardReentrantCall`).
- Checks-effects-interactions is followed in all three flows — all state is updated **before** `_pay` is called:
  - `approveRelease`: `remainingAmount -= amount; releasedAmount += amount; currentTranche += 1; approvalNonce += 1;` and possibly `status = Status.Released`, all before `_pay(e, e.seller, amount)` (line 377).
  - `claimRefund`: `remainingAmount = 0; approvalNonce += 1; status = Status.Refunded;` before `_pay(e, e.buyer, amount)` (line 415).
  - `arbitrate`: `remainingAmount = 0; releasedAmount += sellerAmount; approvalNonce += 1; status = Status.Resolved;` before the two `_pay` calls (lines 469–470).
- There is no state left for a re-entrant call to exploit even if the guard were absent. Same finding as stage 1 finding 2, same verdict. No code change.

### 3. Missing Input Validation for Tranche Amounts — MEDIUM — PDF: `DeedLockEscrow.sol:200`; actual: `contracts/DeedLockEscrow.sol:267–275`, in `createEscrow`

**Claim:** `createEscrow` validates that tranches sum to `totalAmount` but does not validate that individual tranche amounts are within reasonable bounds or cannot cause integer overflow during processing.

**Verdict: FALSE POSITIVE.**

**Evidence:**
- `contracts/DeedLockEscrow.sol:2`: `pragma solidity ^0.8.24;` — Solidity 0.8.x has checked arithmetic by default, so `sum += tranches[i]` (line 273) **reverts on overflow**; a silent overflow is impossible.
- Bounds are already implied: each tranche must be non-zero (`if (tranches[i] == 0) revert InvalidTrancheSchedule();`, line 272), the schedule has at most `MAX_TRANCHES = 5` entries (line 79, enforced line 268), and the sum must equal `totalAmount` exactly (line 275). Every individual tranche is therefore bounded by `1 <= tranche <= totalAmount`. No additional range check can add security. Same finding as stage 1 finding 3, same verdict. No code change.

### 4. Redundant Checks in PQC Verification — LOW — PDF: `DeedLockEscrow.sol:252`; actual: `_verifyPqc`, `contracts/DeedLockEscrow.sol:200–241`

**Claim:** the PQC verification process includes redundant checks for registered keys and proof of possession that could be simplified for readability and performance.

**Verdict: NOT APPLICABLE (accepted by design).**

**Evidence:**
- Each check guards a **distinct** invariant, and removing any one opens a distinct attack:
  - `block.timestamp > deadline` → `SignatureExpired()` (line 206): bounds the signature in time.
  - `!registered` → `PqcKeyNotRegistered()` (line 217): the caller must have an on-chain ML-DSA key.
  - `!possessionProven` → `PqcPossessionNotProven()` (line 218): the key owner proved possession at registration.
  - `algorithmId != MLDSA87_ALGORITHM_ID` → `PqcWrongAlgorithm()` (line 221): the key must be ML-DSA-87, not another algorithm.
  - `keccak256(pubkey) != keccak256(onchainPubkey)` → `PqcPubkeyMismatch()` (line 222): the presented key must be the registered key.
  - `!ok` from `pqcVerify` → `PqcBadSignature()` (line 238): the signature itself must verify.
- These are the security boundary of the contract, not redundancy. Consolidating them would only hide which invariant failed. The readability cost is deliberate. Same finding as stage 1 finding 4, same verdict. No code change.

### 5. ML-DSA-87 Algorithm ID Usage — INFO — PDF: `DeedLockEscrow.sol:103`; actual: `contracts/DeedLockEscrow.sol:80` and `:221`, in `_verifyPqc`

**Claim:** the contract correctly uses algorithm ID ML-DSA-87 (1) for verification, aligned with the FIPS 204 standard. Recommendation: maintain the current approach.

**Verdict: INFORMATIONAL — CONFIRMED CORRECT (accepted by design).**

**Evidence:**
- `contracts/DeedLockEscrow.sol:80`: `uint8 public constant MLDSA87_ALGORITHM_ID = 1;`
- `contracts/DeedLockEscrow.sol:221`: `if (algorithmId != MLDSA87_ALGORITHM_ID) revert PqcWrongAlgorithm();` — the registered key's algorithm ID is enforced on every PQ-authorised call, so a key registered under any other algorithm cannot be used.
- This finding is a positive confirmation, not a defect: the PDF itself recommends keeping the current approach. No code change.

## Triage summary

| # | Finding | Severity | Verdict |
|---|---|---|---|
| 1 | Inconsistent PQC Key Verification Logic | HIGH | False positive |
| 2 | Potential Reentrancy in Non-Reentrant Context | MEDIUM | False positive (mitigated by design) |
| 3 | Missing Input Validation for Tranche Amounts | MEDIUM | False positive |
| 4 | Redundant Checks in PQC Verification | LOW | Not applicable (accepted by design) |
| 5 | ML-DSA-87 Algorithm ID Usage | INFO | Informational — confirmed correct |

**Result: 0 real issues.** 3 false positives, 1 not applicable, 1 informational confirmation. No code changes required. The contract's core invariant holds: `msg.sender` alone never releases money — every fund-moving action requires a valid ML-DSA-87 signature over a domain-bound, nonce-consumed, deadline-bounded message, verified against the caller's registered on-chain key.
