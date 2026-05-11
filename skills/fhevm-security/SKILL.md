---
name: fhevm-security
description: Audit, review, and harden Zama fhEVM confidential smart contracts for production security. Use when the user asks to audit a contract for FHE-specific vulnerabilities, review ACL access control patterns, find silent failure modes, check for re-entrancy in decrypt callbacks, validate that FHE.allow grants are correct, identify side-channel leaks via events or public state, assess economic security of encrypted escrow or token contracts, or prepare a contract for a security audit. Do NOT use for writing contracts from scratch, testing setup, frontend integration, ERC-7984 token standards, or x402 agent flows — those are handled by sibling skills (fhevm-contracts, fhevm-testing, fhevm-token-erc7984, fhevm-security, fhevm-agents-x402).
allowed-tools: Bash, Read
---

# fhevm-security

The authoritative security checklist for Zama fhEVM contracts. Every finding here is sourced from the OpenZeppelin fhEVM security guide (Dec 2025), the OpenZeppelin audit of TokenOps FHE contracts (May 2026), and real vulnerabilities found in deployed contracts.

## CRITICAL — FHE contracts have a fundamentally different failure model

**Traditional Solidity security assumes: if something goes wrong, it reverts. FHE breaks this assumption entirely.**

| Traditional Solidity | fhEVM |
|---|---|
| Insufficient balance → `revert` | Insufficient balance → silent clamp to 0 via `FHE.min` |
| Wrong access → `revert` | Missing `FHE.allow` → `userDecrypt` silently returns nothing |
| Type overflow → `revert` (with checked math) | FHE overflow → wraps silently (use `FHESafeMath`) |
| External call fails → bubbles up | FHE callback fails → may silently no-op |
| Access revoked | ACL is append-only — access granted is permanent |

**Security implication**: you cannot rely on reverts to catch economic bugs. Every amount operation must use `FHE.select` guards or `FHESafeMath`.

## VULNERABILITY 1 — Silent underfunding via FHE.min clamping

**Severity: HIGH**

ERC-7984's `confidentialTransferFrom` internally uses `FHE.min(balance, amount)` — if the sender has insufficient balance, the transfer silently sends whatever is available instead of reverting.

**Vulnerable code:**
```solidity
// Funds the job with whatever cUSDT the client has — not necessarily the requested amount
function fund(uint256 jobId) external {
    Job storage job = _jobs[jobId];
    // If client has 2 cUSDT but job requires 5 cUSDT:
    // confidentialTransferFrom silently transfers 2 cUSDT
    paymentToken.confidentialTransferFrom(msg.sender, address(this), job.encBudget);
    // job.encBudget is now WRONG — it shows 5 but only 2 was transferred
    job.funded = true; // job marked funded with wrong amount
}
```

**Secure pattern — capture actual transferred amount:**
```solidity
function fund(uint256 jobId) external {
    Job storage job = _jobs[jobId];
    // confidentialTransferFrom returns the ACTUAL amount transferred
    euint64 actualTransferred = paymentToken.confidentialTransferFrom(
        msg.sender,
        address(this),
        job.encBudget
    );
    // Update encBudget to reflect what was ACTUALLY received
    job.encBudget = actualTransferred;
    FHE.allowThis(job.encBudget);
    FHE.allow(job.encBudget, job.client);
    FHE.allow(job.encBudget, job.provider);

    job.funded = true;
}
```

**Detection checklist:**
- [ ] Every `confidentialTransferFrom` call's return value is captured and used
- [ ] No code assumes the escrowed amount equals the requested amount
- [ ] Pre-fund balance checks are documented as advisory, not enforcement

## VULNERABILITY 2 — Missing FHE.allowThis before state storage

**Severity: CRITICAL — breaks ALL future reads of stored encrypted state**

```solidity
// ❌ VULNERABLE — allowThis missing, next tx read will fail
function updateScore(address agent, bool success) external {
    if (success) {
        _scores[agent] = FHE.add(_scores[agent], INCREMENT);
        // FHE.allowThis(_scores[agent]); ← MISSING
        FHE.allow(_scores[agent], agent);
    }
}
// Next call to _scores[agent] in a new tx: coprocessor rejects handle
```

```solidity
// ✅ SECURE
function updateScore(address agent, bool success) external {
    if (success) {
        _scores[agent] = FHE.add(_scores[agent], INCREMENT);
        FHE.allowThis(_scores[agent]);     // ← REQUIRED before storing
        FHE.allow(_scores[agent], agent);
    }
}
```

**Audit rule**: every FHE operation that produces a handle that is stored in contract state MUST be followed by `FHE.allowThis(handle)`. No exceptions.

## VULNERABILITY 3 — Cross-contract handle passing without allowTransient

**Severity: HIGH — causes transaction reverts in production**

```solidity
// ❌ VULNERABLE — passing euint64 to another contract without authorization
function releasePayment(uint256 jobId) external {
    Job storage job = _jobs[jobId];
    // paymentToken.confidentialTransfer is in a DIFFERENT contract
    // It cannot access job.encBudget — ACL not set for paymentToken
    paymentToken.confidentialTransfer(job.provider, job.encBudget); // REVERTS
}
```

```solidity
// ✅ SECURE
function releasePayment(uint256 jobId) external {
    Job storage job = _jobs[jobId];
    // Authorize payment token to use the handle IN THIS TRANSACTION
    FHE.allowTransient(job.encBudget, address(paymentToken));
    paymentToken.confidentialTransfer(job.provider, job.encBudget); // Works
}
```

## VULNERABILITY 4 — ACL immutability: permanent access grants

**Severity: MEDIUM — architectural risk**

The fhEVM ACL is append-only. `FHE.allow(handle, addr)` grants are permanent and irrevocable. This has architectural implications:

**Scenarios to audit:**
```solidity
// Scenario 1: Job reassignment — old provider retains access
function reassignProvider(uint256 jobId, address newProvider) external {
    Job storage job = _jobs[jobId];
    // OLD provider can still decrypt job.encBudget — ACL cannot be revoked
    FHE.allow(job.encBudget, newProvider); // new access granted
    job.provider = newProvider;
    // OLD provider's access: permanent
}

// Scenario 2: Vesting transfer — previous recipient retains access
// (documented in TokenOps audit, May 2026)
// A transferred vesting position: old recipient can still decrypt old handles

// Scenario 3: Multi-round dispute — arbiter retains access after resolution
// One-time access window must be enforced at APPLICATION layer:
modifier arbiterAccessWindow(uint256 jobId) {
    require(block.timestamp < _disputes[jobId].expiresAt, "AccessExpired");
    require(!_disputes[jobId].used, "AlreadyResolved");
    _;
}
```

**Mitigation pattern**: scope sensitive access by time at the application layer, not at the ACL layer.

## VULNERABILITY 5 — Re-entrancy in async decryption callbacks

**Severity: HIGH**

When using Gateway async decryption (`FHE.makePubliclyDecryptable` + callback), the callback can be called multiple times or in unexpected order. The classic re-entrancy guard is insufficient without consuming the request first.

```solidity
// ❌ VULNERABLE — callback can be replayed before state is updated
function callbackDecrypt(uint256 requestId, uint64 plaintextAmount) external onlyGateway {
    DisputeRequest storage req = _disputes[requestId];
    // STATE NOT CONSUMED YET — replay possible
    emit DisputeOpened(requestId, req.arbiter, plaintextAmount);
    payoutArena(requestId, plaintextAmount); // re-entrant callback could replay
    req.used = true; // TOO LATE
}
```

```solidity
// ✅ SECURE — consume state BEFORE any external interaction (CEI pattern)
function callbackDecrypt(uint256 requestId, uint64 plaintextAmount) external onlyGateway {
    DisputeRequest storage req = _disputes[requestId];
    require(!req.used, "AlreadyResolved");        // check
    req.used = true;                               // effect — consume FIRST
    emit DisputeOpened(requestId, req.arbiter, plaintextAmount); // interact
}
```

**Audit rule**: in every Gateway callback, the first substantive line must be marking the request as consumed. Follow CEI (Check-Effects-Interactions) strictly.

## VULNERABILITY 6 — Side-channel leaks via events and public state

**Severity: MEDIUM — can deanonymize encrypted transactions**

```solidity
// ❌ LEAKS — timing and existence of transactions is observable
event JobFunded(uint256 indexed jobId, address indexed client, uint256 timestamp);
// Observer learns: client address, job ID, funding time
// Combined with on-chain tx graph → can deanonymize

// ❌ LEAKS — plaintext job counter reveals activity rate
uint256 public jobCounter; // increments on each createJob → traffic analysis

// ❌ LEAKS — storing reference to amount indirectly
struct Job { uint256 gasUsed; } // different gas = different amount bucket
```

```solidity
// ✅ MINIMAL event — reveals only existence, not identity or timing
event JobCreated(uint256 indexed jobId);
// No client address, no timestamp, no amount hint

// ✅ PRIVATE counter — hides activity rate
uint256 private _nextJobId;

// ✅ No plaintext metadata that correlates with encrypted values
```

**Audit checklist:**
- [ ] No events emit `msg.sender` when that address is a secret
- [ ] No public state that reveals approximate encrypted amounts (gas, bucket sizes)
- [ ] `block.timestamp` not stored alongside encrypted values in correlation-vulnerable patterns

## VULNERABILITY 7 — Caller-provided subtotals without on-chain verification

**Severity: MEDIUM (documented in TokenOps audit)**

If a contract trusts caller-provided encrypted subtotals (e.g., for batch operations) without on-chain FHE verification, incorrect subtotals produce silent failures.

```solidity
// ❌ VULNERABLE — trusts caller's claimed encrypted total
function disperseBatch(
    euint64 callerProvidedTotal,  // caller claims this is sum of recipients
    address[] calldata recipients
) external {
    // No on-chain FHE verification that callerProvidedTotal == sum(recipients)
    // Incorrect total → some recipients get 0 silently
    paymentToken.confidentialTransferFrom(msg.sender, address(this), callerProvidedTotal);
}
```

**Note**: on-chain FHE verification of large sums may exceed the 5M HCU depth limit. In that case, document the trust assumption explicitly in NatSpec and accept it as an architectural constraint, not a bug.

## Security Audit Checklist

### ACL Completeness
- [ ] Every stored `euint` handle has `FHE.allowThis(handle)` immediately after assignment
- [ ] Every address that needs to view a handle has `FHE.allow(handle, addr)` before storage
- [ ] Every cross-contract `euint` pass has `FHE.allowTransient(handle, addr)` before the call
- [ ] ACL grants to temporary roles are documented as permanent (cannot be revoked)

### Arithmetic Safety
- [ ] No bare `FHE.sub` without checking result via `FHE.ge` or `FHESafeMath.trySub`
- [ ] No bare `FHE.add` for balances without `FHESafeMath.tryIncrease`
- [ ] `confidentialTransferFrom` return value captured and used as new escrow amount

### Constructor Safety
- [ ] Zero FHE operations in any constructor
- [ ] All FHE initialization in `initialize()` or separate setup functions

### Callback Safety
- [ ] Every Gateway callback marks request as consumed BEFORE external interactions
- [ ] No Gateway callback can be replayed (consumed flag checked at start)
- [ ] `onlyGateway` modifier on all callback functions

### Information Leakage
- [ ] Events don't leak `msg.sender` when anonymity is a goal
- [ ] No public state correlates with encrypted values (counters, timestamps, gas patterns)
- [ ] Job/balance counters are private if activity rate is sensitive

### Import Order
- [ ] `ZamaEthereumConfig` is first in inheritance chain
- [ ] Config import appears before FHE library imports

### Testing Coverage
- [ ] All critical paths tested on Sepolia (not just mock mode)
- [ ] Underfunding scenario tested (client balance < job budget)
- [ ] Re-entrancy scenario tested for all callbacks
