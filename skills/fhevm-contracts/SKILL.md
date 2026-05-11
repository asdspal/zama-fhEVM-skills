---
name: fhevm-contracts
description: Write, structure, and deploy confidential Solidity smart contracts on Zama fhEVM. Use when the user asks to write a contract using encrypted types (euint8, euint32, euint64, euint256, ebool, eaddress), use FHE operations (FHE.add, FHE.sub, FHE.select, FHE.gt, FHE.fromExternal), set up access control (FHE.allow, FHE.allowThis, FHE.allowTransient), receive encrypted inputs (externalEuint64, inputProof), implement confidential token logic, or build any smart contract that processes encrypted data on the Zama Protocol. Do NOT use for frontend integration, testing setup, ERC-7984 token standards, security auditing, or x402 agent payment orchestration — those are handled by sibling skills (fhevm-frontend, fhevm-testing, fhevm-token-erc7984, fhevm-security, fhevm-agents-x402).
allowed-tools: Bash, Read, Write
---

# fhevm-contracts

The definitive guide for writing production-grade confidential smart contracts on Zama fhEVM. Every rule here is grounded in the official fhEVM source, OpenZeppelin Confidential Contracts v0.4.0, and real audit findings.

## CRITICAL — Import order is mandatory

**`ZamaEthereumConfig` (or `SepoliaZamaFHEVMConfig`) MUST be the first inherited contract and the config import MUST appear before any TFHE/FHE imports. Violating this causes silent failures on Sepolia.**

✅ CORRECT:
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.27;

import {ZamaEthereumConfig} from "@fhevm/solidity/config/ZamaConfig.sol";
import {FHE, euint64, ebool, externalEuint64} from "@fhevm/solidity/lib/FHE.sol";
import {ERC7984} from "@openzeppelin/confidential-contracts/token/ERC7984/ERC7984.sol";

contract MyContract is ZamaEthereumConfig, ERC7984 {
```

❌ WRONG — config not first, will silently misconfigure coprocessor addresses:
```solidity
import {FHE, euint64} from "@fhevm/solidity/lib/FHE.sol";
import {ZamaEthereumConfig} from "@fhevm/solidity/config/ZamaConfig.sol"; // TOO LATE
```

**Config variants by network:**
- Sepolia testnet: `ZamaEthereumConfig` from `@fhevm/solidity/config/ZamaConfig.sol`
- Local Hardhat mock: no config needed — mock mode intercepts calls
- Ethereum mainnet: `ZamaEthereumConfig` (same contract, same import)

## CRITICAL — Never put FHE operations in constructors

**FHE operations (`FHE.asEuint64`, `FHE.add`, `FHE.fromExternal`, etc.) inside a constructor will revert on Sepolia. The coprocessor is not initialized at construction time.**

❌ WRONG:
```solidity
constructor(uint64 initialAmount) {
    _balance = FHE.asEuint64(initialAmount); // REVERTS on Sepolia
}
```

✅ CORRECT — use an `initialize()` function called after deploy:
```solidity
constructor() {}

function initialize(uint64 initialAmount) external onlyOwner {
    _balance = FHE.asEuint64(initialAmount);
    FHE.allowThis(_balance);
}
```

## CRITICAL — ACL rules: FHE.allow, FHE.allowThis, FHE.allowTransient

**Access Control is the single most common source of bugs in fhEVM contracts. The ACL is append-only — once granted, access cannot be revoked.**

### The three allow functions and when to use each

| Function | When to use | Persists? |
|---|---|---|
| `FHE.allowThis(handle)` | Contract needs to read/write this handle in future txs | ✅ Permanent |
| `FHE.allow(handle, addr)` | External address (user, another contract) needs permanent access | ✅ Permanent |
| `FHE.allowTransient(handle, addr)` | Passing handle to another contract in the SAME transaction | ❌ Current tx only |

### The complete ACL pattern for storing and sharing encrypted values

```solidity
function createEscrow(
    externalEuint64 encAmount,
    bytes calldata inputProof,
    address provider
) external {
    // 1. Verify and convert external input
    euint64 amount = FHE.fromExternal(encAmount, inputProof);

    // 2. Store in contract state — MUST allowThis before storage
    _escrowAmount = amount;
    FHE.allowThis(_escrowAmount);       // contract can access in future txs

    // 3. Grant persistent access to relevant parties
    FHE.allow(_escrowAmount, msg.sender);  // client can re-encrypt to view
    FHE.allow(_escrowAmount, provider);    // provider can re-encrypt to view

    // 4. If passing to another contract in THIS tx, use allowTransient
    // FHE.allowTransient(_escrowAmount, address(otherContract));
}
```

### Cross-contract FHE handle passing — allowTransient is REQUIRED

```solidity
// ❌ WRONG — nested contract call will revert: handle not authorized for recipient
function badCrossContract(euint64 amount) internal {
    otherContract.processAmount(amount); // REVERTS
}

// ✅ CORRECT
function goodCrossContract(euint64 amount) internal {
    FHE.allowTransient(amount, address(otherContract)); // authorize for this tx
    otherContract.processAmount(amount);                 // succeeds
}
```

### ACL is append-only — design around it

Once `FHE.allow(handle, addr)` is called, that address has permanent decryption access. Design implications:
- Don't grant access to temporary roles (e.g., a one-time arbiter)
- Use time-bounded logic at the application layer (check `block.timestamp`) not at the ACL layer
- If a user's address changes (key rotation), the old address retains access forever

## CRITICAL — FHE.fromExternal: proof is bound to (contractAddress, callerAddress)

**The ZK proof inside `inputProof` is cryptographically bound to a specific `(contractAddress, callerAddress)` pair. If the proof was generated for Contract A, it will REVERT inside Contract B.**

```solidity
// The proof passed here must have been generated with:
// session.encrypt(amount, address(THIS_CONTRACT), msg.sender)
// NOT with any other contract address
function receiveEncryptedAmount(
    externalEuint64 encAmount,
    bytes calldata inputProof
) external {
    euint64 amount = FHE.fromExternal(encAmount, inputProof); // verifies ZKPoK
    // ...
}
```

**Critical for escrow patterns**: when a client encrypts a budget for `setBudget()`, they must encrypt targeting the ESCROW contract address — not the token contract — because `FHE.fromExternal` runs inside the escrow, not inside the token. See `fhevm-agents-x402` for the full x402 flow.

## CRITICAL — FHE operations never revert on failure — always use FHE.select

**FHE comparisons and arithmetic do NOT revert. They return encrypted results. An insufficient balance check that fails silently is the #1 economic bug in fhEVM contracts.**

❌ WRONG — this will NEVER revert, even if balance is 0:
```solidity
function withdraw(euint64 amount) external {
    // This does NOT check anything — FHE.sub wraps around silently
    _balances[msg.sender] = FHE.sub(_balances[msg.sender], amount);
}
```

✅ CORRECT — use FHE.select to clamp:
```solidity
function withdraw(euint64 amount) external {
    ebool canWithdraw = FHE.ge(_balances[msg.sender], amount);
    euint64 actualAmount = FHE.select(canWithdraw, amount, FHE.asEuint64(0));
    _balances[msg.sender] = FHE.sub(_balances[msg.sender], actualAmount);
    FHE.allowThis(_balances[msg.sender]);
    FHE.allow(_balances[msg.sender], msg.sender);
}
```

✅ BEST — use OpenZeppelin FHESafeMath for overflow-safe arithmetic:
```solidity
import {FHESafeMath} from "@openzeppelin/confidential-contracts/utils/FHESafeMath.sol";

(ebool success, euint64 newBalance) = FHESafeMath.tryDecrease(_balances[msg.sender], amount);
euint64 actualWithdraw = FHE.select(success, amount, FHE.asEuint64(0));
_balances[msg.sender] = newBalance;
FHE.allowThis(_balances[msg.sender]);
FHE.allow(_balances[msg.sender], msg.sender);
```

## Encrypted Types Reference

```solidity
// Integer types (unsigned)
euint8    // 0–255
euint16   // 0–65,535
euint32   // 0–4,294,967,295
euint64   // 0–18,446,744,073,709,551,615  ← use for token amounts (6 decimals = up to ~18T)
euint128  // large integers
euint256  // max precision

// Boolean
ebool     // encrypted true/false

// Address
eaddress  // encrypted Ethereum address

// External input types (for receiving from users)
externalEuint8 / externalEuint16 / externalEuint32 / externalEuint64
externalEbool / externalEaddress
```

**Type selection rule**: use the smallest type that covers your range. `euint8` for reputation tiers (0-5), `euint64` for token amounts with 6 decimals (USDC-like), `euint256` only when truly needed.

## Complete FHE Operations Reference

```solidity
// Arithmetic (returns euintN)
FHE.add(a, b)        // a + b (wraps on overflow — use FHESafeMath.tryAdd instead)
FHE.sub(a, b)        // a - b (wraps on underflow — use FHESafeMath.trySub instead)
FHE.mul(a, b)        // a * b
FHE.div(a, b)        // a / b
FHE.rem(a, b)        // a % b
FHE.min(a, b)        // minimum of a, b  ← ERC7984 uses this for balance clamping
FHE.max(a, b)        // maximum of a, b
FHE.neg(a)           // -a
FHE.not(a)           // bitwise NOT

// Comparisons (returns ebool)
FHE.eq(a, b)         // a == b
FHE.ne(a, b)         // a != b
FHE.lt(a, b)         // a < b
FHE.le(a, b)         // a <= b
FHE.gt(a, b)         // a > b
FHE.ge(a, b)         // a >= b

// Boolean operations (returns ebool)
FHE.and(a, b)        // a && b
FHE.or(a, b)         // a || b
FHE.xor(a, b)        // a ^ b

// Conditional selection — the fhEVM ternary
FHE.select(cond, ifTrue, ifFalse)  // cond ? ifTrue : ifFalse (all encrypted)

// Type conversion
FHE.asEuint64(plainUint64)           // plaintext → encrypted
FHE.asEbool(plainBool)               // plaintext → encrypted
FHE.fromExternal(extHandle, proof)   // user input → encrypted (verifies ZKPoK)
FHE.isInitialized(handle)            // check if handle is non-zero
FHE.isAllowed(handle, addr)          // check ACL permission

// Public decryption (async, via Gateway callback — use sparingly)
FHE.makePubliclyDecryptable(handle)  // marks handle for public decrypt
FHE.checkSignatures(handles, cleartext, proof) // verify decryption proof
```

## Canonical Contract Template

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.27;

// 1. Config FIRST — always
import {ZamaEthereumConfig} from "@fhevm/solidity/config/ZamaConfig.sol";

// 2. FHE library
import {FHE, euint64, ebool, externalEuint64} from "@fhevm/solidity/lib/FHE.sol";
import {FHESafeMath} from "@openzeppelin/confidential-contracts/utils/FHESafeMath.sol";

// 3. Standard OpenZeppelin
import {Ownable2Step, Ownable} from "@openzeppelin/contracts/access/Ownable2Step.sol";
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

contract ConfidentialEscrow is ZamaEthereumConfig, Ownable2Step, ReentrancyGuard {

    struct Job {
        euint64  encAmount;       // encrypted payment — never plaintext
        address  client;
        address  provider;
        bool     funded;
        bool     completed;
    }

    mapping(uint256 => Job) private _jobs;
    uint256 private _nextJobId = 1;

    event JobCreated(uint256 indexed jobId, address indexed client, address indexed provider);
    event JobFunded(uint256 indexed jobId);
    event JobCompleted(uint256 indexed jobId);

    error Unauthorized();
    error InvalidStatus();

    constructor() Ownable(msg.sender) {}
    // ← NO FHE ops in constructor

    function createJob(
        externalEuint64 encAmount,
        bytes calldata inputProof,
        address provider
    ) external returns (uint256 jobId) {
        jobId = _nextJobId++;

        // Convert external input — proof verified here
        euint64 amount = FHE.fromExternal(encAmount, inputProof);

        _jobs[jobId] = Job({
            encAmount: amount,
            client: msg.sender,
            provider: provider,
            funded: false,
            completed: false
        });

        // Grant ACL access — REQUIRED before storing or sharing
        FHE.allowThis(amount);              // contract can use in future txs
        FHE.allow(amount, msg.sender);      // client can re-encrypt to view
        FHE.allow(amount, provider);        // provider can re-encrypt to view

        emit JobCreated(jobId, msg.sender, provider);
    }

    function releasePayment(uint256 jobId) external nonReentrant {
        Job storage job = _jobs[jobId];
        if (msg.sender != job.client) revert Unauthorized();
        if (!job.funded || job.completed) revert InvalidStatus();

        job.completed = true;

        // FHE.select for safe conditional payout
        ebool isValid = FHE.asEbool(true); // evaluator approval in real impl
        euint64 payout = FHE.select(isValid, job.encAmount, FHE.asEuint64(0));

        // Grant provider access to payout handle before transfer
        FHE.allow(payout, job.provider);
        FHE.allowThis(payout);

        // Transfer encrypted amount to provider
        // paymentToken.confidentialTransfer(job.provider, payout);

        emit JobCompleted(jobId);
    }
}
```

## Safe Patterns Reference

### Pattern 1: Encrypted balance update with overflow protection
```solidity
// Always use FHESafeMath for balance mutations
(ebool success, euint64 newBalance) = FHESafeMath.tryDecrease(_balances[from], amount);
euint64 transferred = FHE.select(success, amount, FHE.asEuint64(0));
_balances[from] = newBalance;
FHE.allowThis(_balances[from]);
FHE.allow(_balances[from], from);
```

### Pattern 2: Encrypted fee split (platform + evaluator + provider)
```solidity
// From AgenticCommerceProtocol — 3-way fee split with waiver guard
euint64 encPlatformFee = FHE.asEuint64(platformFee); // fixed uint64
ebool platformAffordable = FHE.ge(encBudget, encPlatformFee);
euint64 actualPlatformFee = FHE.select(platformAffordable, encPlatformFee, FHE.asEuint64(0));
euint64 afterPlatform = FHE.sub(encBudget, actualPlatformFee);
// repeat for evaluator fee
```

### Pattern 3: Reputation threshold gate (returns ebool for access control)
```solidity
function checkThreshold(address agent, euint64 threshold) external view returns (ebool) {
    return FHE.ge(_reputationScores[agent], threshold);
}
// Caller uses the ebool in FHE.select — never branches on it in cleartext
```

### Pattern 4: Uninitialized handle guard
```solidity
// An uninitialized euint64 (bytes32(0)) evaluates as 0 in FHE ops
// Always check before using in comparisons
if (!FHE.isInitialized(_scores[agent])) {
    _scores[agent] = FHE.asEuint64(0);
    FHE.allowThis(_scores[agent]);
}
```

## NEVER DO THIS — Anti-patterns

```solidity
// ❌ NEVER: FHE ops in constructor
constructor() { _supply = FHE.asEuint64(1000); }

// ❌ NEVER: missing FHE.allowThis before storing
_balances[user] = FHE.add(_balances[user], amount);
// ^ next tx read of _balances[user] will fail — allowThis missing

// ❌ NEVER: branching on encrypted value in cleartext
if (encAmount > 0) { ... }            // won't compile — use FHE.gt
require(encAmount > threshold);       // won't compile — use FHE.select

// ❌ NEVER: passing euint64 to another contract without allowTransient
otherContract.process(_encBalance);   // reverts — ACL not set for recipient

// ❌ NEVER: assuming FHE.sub reverts on underflow
_balance = FHE.sub(_balance, tooMuch); // silently wraps — use FHESafeMath.trySub

// ❌ NEVER: ZamaEthereumConfig not first in inheritance chain
contract Foo is SomeBase, ZamaEthereumConfig { ... } // wrong order
```

## Dependencies

```bash
npm install @fhevm/solidity @openzeppelin/confidential-contracts @openzeppelin/contracts
```

```json
// hardhat.config.ts — required plugin
import "@zama-fhe/hardhat-plugin";
```
