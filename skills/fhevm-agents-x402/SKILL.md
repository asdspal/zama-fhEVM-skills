---
name: fhevm-agents-x402
description: Build confidential AI agent payment systems on Zama fhEVM — combining x402 payment protocol, ERC-8183 encrypted job escrow, ERC-8004 agent identity, and ERC-7984 confidential tokens. Use when the user asks to implement agent-to-agent payments with privacy, build an encrypted job escrow for AI agents (create-job, fund-job, submit, approve), integrate x402 payment verification with FHE, implement the X402PaymentVerifier relay pattern, build AgentIdentityRegistry (ERC-8004), implement AgentReputationRegistry with proof-of-payment, or architect a multi-agent commerce system where payment amounts and relationships are confidential. Do NOT use for basic ERC-7984 token creation, general contract writing, frontend-only tasks, or security auditing — those are handled by sibling skills (fhevm-token-erc7984, fhevm-contracts, fhevm-frontend, fhevm-security).
allowed-tools: Bash, Read, Write
---

# fhevm-agents-x402

The definitive guide for building confidential AI agent payment systems on Zama fhEVM. Sourced from the `confidential-agentic-payment-stack` reference implementation: `AgenticCommerceProtocol.sol`, `X402PaymentVerifier.sol`, `AgentReputationRegistry.sol`, and the `fhe-escrow`, `fhe-payment-basics`, and `fhe-agent-identity` OpenClaw skills.

## Architecture Overview

```
x402 (HTTP payment protocol)
    ↓ confidentialTransferAndCall
X402PaymentVerifier (relay + nonce registry)
    ↓ confidentialTransfer to actual payee
ERC-7984 cUSDT (encrypted balances)

AgenticCommerceProtocol (ERC-8183 job escrow)
    ↓ FHE-encrypted budget (euint64)
    ↓ confidentialTransferFrom on fund
    ↓ 3-way fee split on complete

AgentIdentityRegistry (ERC-8004 NFT identity)
    ↓ EIP-712 wallet linking

AgentReputationRegistry (proof-of-payment feedback)
    ↓ proofOfPayment = keccak256(nonce ‖ verifierAddress)
```

## CRITICAL — The x402 Verifier Relay Pattern

**`pay.ts` does NOT call `cUSDT.confidentialTransfer(recipient, amount)` directly. It calls `cUSDT.confidentialTransferAndCall(verifierAddress, encAmount, proof, data)`. Understanding why is essential to debug any x402 payment issue.**

### Why the relay exists

Direct `confidentialTransfer` to a recipient provides:
- Encrypted transfer ✅
- No replay protection ❌
- No proof-of-payment for reputation ❌
- No ACL grant to recipient ❌ (they can't decrypt the handle)

The verifier relay provides all four:

```solidity
// From X402PaymentVerifier.onConfidentialTransferReceived:
function onConfidentialTransferReceived(
    address operator,
    address from,
    euint64 encAmount,
    bytes calldata data
) external returns (bytes4) {
    // 1. Decode: who is the real payee, what is the nonce?
    (address payTo, bytes32 nonce, uint64 minPrice) =
        abi.decode(data, (address, bytes32, uint64));

    // 2. Replay protection — nonce can only be used once
    if (usedNonces[nonce]) revert NonceAlreadyUsed(nonce);
    usedNonces[nonce] = true;

    // 3. Store encrypted handle for later delegated verification
    paymentAmounts[nonce] = encAmount;

    // 4. Grant persistent ACL access to the real payee
    FHE.allow(encAmount, payTo);
    FHE.allowThis(encAmount);

    // 5. Forward encrypted cUSDT to actual recipient
    trustedToken.confidentialTransfer(payTo, encAmount);

    // 6. Emit indexed event — nonce is recoverable from receipt
    emit PaymentVerified(from, payTo, nonce, minPrice);

    return IERC7984Receiver.onConfidentialTransferReceived.selector;
}
```

### Frontend: sending an x402 payment

```typescript
import { bytesToHex, encodeAbiParameters, parseAbiParameters, randomBytes } from "viem";

async function payWithX402(
  toAddress: `0x${string}`,
  amountRaw: bigint,           // 5_000_000n = 5 cUSDT (6 decimals)
  verifierAddress: `0x${string}`,
  cUSDTAddress: `0x${string}`
) {
  const nonce = bytesToHex(randomBytes(32)); // client-side, fresh per payment

  // Encode calldata: (recipient, nonce, minPrice)
  const data = encodeAbiParameters(
    parseAbiParameters("address, bytes32, uint64"),
    [toAddress, nonce, amountRaw]
  );

  // Encrypt amount targeting cUSDT — cUSDT.confidentialTransferAndCall
  // runs FHE.fromExternal, so contractAddress = cUSDT (NOT verifier, NOT payee)
  const enc = await encrypt.mutateAsync({
    values: [{ value: amountRaw, type: "euint64" }],
    contractAddress: cUSDTAddress,   // ← MUST be cUSDT, not verifier
    userAddress: address,
  });

  // Send via confidentialTransferAndCall
  const hash = await writeContractAsync({
    address: cUSDTAddress,
    abi: CUSDT_ABI,
    functionName: "confidentialTransferAndCall",
    args: [verifierAddress, bytesToHex(enc.handles[0]), bytesToHex(enc.inputProof), data],
    gas: 2_000_000n,  // mandatory — never estimateGas for FHE
  });

  // CRITICAL: save the nonce — needed for give-feedback
  // It is NOT recoverable from chain storage (only from PaymentVerified event logs)
  return { hash, nonce };
}
```

### Nonce recovery (if lost)

The nonce is embedded as an indexed topic in `PaymentVerified(payer, server, nonce, minPrice)`. If the user loses the nonce but has the tx hash:

```typescript
const receipt = await publicClient.getTransactionReceipt({ hash: txHash });
const verifiedLog = receipt.logs.find(log =>
  log.address.toLowerCase() === verifierAddress.toLowerCase()
);
// topics[3] = indexed nonce (bytes32)
const nonce = verifiedLog?.topics[3];
```

## ERC-8183 Job Escrow — AgenticCommerceProtocol

### Job lifecycle

```
createJob  → Open
setBudget  → Open (budgetSet = true)
fund       → Funded  (confidentialTransferFrom pulls cUSDT)
submit     → Submitted (provider submits deliverable hash)
complete   → Completed (3-way fee split + payout)
reject     → Rejected (refund to client)
claimRefund → Expired (after expiredAt, client reclaims)
```

### CRITICAL — encryption target for setBudget

**The budget is encrypted targeting the ESCROW contract, NOT cUSDT. This is the single most common mistake in escrow integrations.**

```typescript
// ❌ WRONG — encrypts for cUSDT but setBudget's FHE.fromExternal runs in escrow
const enc = await encrypt.mutateAsync({
  values: [{ value: 5_000_000n, type: "euint64" }],
  contractAddress: CUSDT_ADDRESS,  // WRONG
  userAddress: address,
});
await escrow.setBudget(jobId, enc.handles[0], enc.inputProof);
// → reverts on Sepolia: "InvalidCiphertext" or "execution reverted"

// ✅ CORRECT — encrypt for escrow because setBudget calls FHE.fromExternal
const enc = await encrypt.mutateAsync({
  values: [{ value: 5_000_000n, type: "euint64" }],
  contractAddress: ESCROW_ADDRESS,  // CORRECT
  userAddress: address,
});
await escrow.setBudget(jobId, enc.handles[0], enc.inputProof);
// → works on Sepolia
```

**Rule**: `contractAddress` in `encrypt.mutateAsync` = the contract whose Solidity code contains `FHE.fromExternal(handle, proof)`.

### CRITICAL — fund() is 3 sequential transactions

```
1. escrow.setBudget(jobId, encHandle, inputProof)   ← FHE.fromExternal here
2. cUSDT.setOperator(escrowAddress, until)          ← grant transfer rights
3. escrow.fund(jobId)                               ← pulls cUSDT into escrow
```

If step 1 succeeds but step 2 or 3 fails:
- `budgetSet = true` is on-chain — re-running setBudget will fail
- Safe to re-run setOperator and fund independently
- setOperator has a 1-hour expiry window — re-run the whole sequence if expired

### CRITICAL — 3-way fee split on complete (approve)

From `AgenticCommerceProtocol.sol`:

```solidity
function complete(uint256 jobId, bytes32 reason) external {
    Job storage job = _jobs[jobId];
    // 1. Platform fee (fixed uint64, waived if budget < fee)
    euint64 encPlatformFee = FHE.asEuint64(platformFee);
    ebool platformAffordable = FHE.ge(job.encBudget, encPlatformFee);
    euint64 actualPlatformFee = FHE.select(platformAffordable, encPlatformFee, FHE.asEuint64(0));
    euint64 afterPlatform = FHE.sub(job.encBudget, actualPlatformFee);

    // 2. Evaluator fee (fixed uint64, same waiver pattern)
    euint64 encEvalFee = FHE.asEuint64(evaluatorFee);
    ebool evalAffordable = FHE.ge(afterPlatform, encEvalFee);
    euint64 actualEvalFee = FHE.select(evalAffordable, encEvalFee, FHE.asEuint64(0));
    euint64 providerPayout = FHE.sub(afterPlatform, actualEvalFee);

    // 3. Three confidentialTransfer calls
    paymentToken.confidentialTransfer(job.provider, providerPayout);
    paymentToken.confidentialTransfer(treasury, actualPlatformFee);
    paymentToken.confidentialTransfer(job.evaluator, actualEvalFee);
}
```

**Before reporting expected payouts**: always read `platformFee` and `evaluatorFee` from the contract — they are public `uint64` state vars. Do not assume zero fees.

### Complete contract integration pattern

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.27;

import {ZamaEthereumConfig} from "@fhevm/solidity/config/ZamaConfig.sol";
import {FHE, euint64, ebool, externalEuint64} from "@fhevm/solidity/lib/FHE.sol";
import {FHESafeMath} from "@openzeppelin/confidential-contracts/utils/FHESafeMath.sol";
import {Ownable2Step, Ownable} from "@openzeppelin/contracts/access/Ownable2Step.sol";
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";
import {Pausable} from "@openzeppelin/contracts/utils/Pausable.sol";
import {IERC7984} from "./interfaces/IERC7984.sol";

enum JobStatus { Open, Funded, Submitted, Completed, Rejected, Expired }

contract PrivEscrow is ZamaEthereumConfig, Ownable2Step, ReentrancyGuard, Pausable {

    struct Job {
        address  client;
        address  provider;
        address  evaluator;
        euint64  encBudget;
        uint256  expiredAt;
        JobStatus status;
        bytes32  deliverable;
        bool     budgetSet;
    }

    IERC7984 public immutable paymentToken;
    address  public treasury;
    uint64   public platformFee;
    uint64   public evaluatorFee;
    uint256  private _nextJobId = 1;
    mapping(uint256 => Job) private _jobs;

    error JobNotFound();
    error Unauthorized();
    error InvalidStatus();
    error BudgetNotSet();
    error InvalidExpiry();
    error SelfDealing();

    constructor(
        IERC7984 _token,
        address  _treasury,
        uint64   _platformFee,
        uint64   _evaluatorFee
    ) Ownable(msg.sender) {
        paymentToken = _token;
        treasury     = _treasury;
        platformFee  = _platformFee;
        evaluatorFee = _evaluatorFee;
        // NO FHE ops here
    }

    function createJob(
        address provider,
        address evaluator,
        uint256 expiredAt,
        string calldata description
    ) external returns (uint256 jobId) {
        if (evaluator == msg.sender) revert SelfDealing();
        if (expiredAt <= block.timestamp) revert InvalidExpiry();
        jobId = _nextJobId++;
        _jobs[jobId] = Job({
            client:      msg.sender,
            provider:    provider,
            evaluator:   evaluator,
            encBudget:   euint64.wrap(bytes32(0)), // uninitialized
            expiredAt:   expiredAt,
            status:      JobStatus.Open,
            deliverable: bytes32(0),
            budgetSet:   false
        });
        emit JobCreated(jobId, msg.sender, provider, evaluator, expiredAt);
    }

    function setBudget(
        uint256 jobId,
        externalEuint64 encAmount,
        bytes calldata inputProof
    ) external {
        Job storage job = _jobs[jobId];
        if (job.client == address(0)) revert JobNotFound();
        if (msg.sender != job.client) revert Unauthorized();
        if (job.status != JobStatus.Open) revert InvalidStatus();

        // FHE.fromExternal verifies proof bound to (address(this), msg.sender)
        euint64 amount = FHE.fromExternal(encAmount, inputProof);

        job.encBudget = amount;
        job.budgetSet = true;

        // ACL grants — all parties need persistent access
        FHE.allowThis(job.encBudget);
        FHE.allow(job.encBudget, job.client);
        FHE.allow(job.encBudget, job.provider);
        FHE.allow(job.encBudget, job.evaluator);

        emit BudgetSet(jobId, job.client);
    }

    function fund(uint256 jobId) external nonReentrant {
        Job storage job = _jobs[jobId];
        if (job.client == address(0)) revert JobNotFound();
        if (msg.sender != job.client) revert Unauthorized();
        if (!job.budgetSet) revert BudgetNotSet();
        if (job.status != JobStatus.Open) revert InvalidStatus();

        // Authorize token contract to use handle in THIS tx
        FHE.allowTransient(job.encBudget, address(paymentToken));

        // Pull cUSDT — capture ACTUAL amount (may be less due to FHE.min clamping)
        euint64 actualReceived = paymentToken.confidentialTransferFrom(
            msg.sender, address(this), job.encBudget
        );

        // Update to actual received amount
        job.encBudget = actualReceived;
        FHE.allowThis(job.encBudget);
        FHE.allow(job.encBudget, job.client);
        FHE.allow(job.encBudget, job.provider);
        FHE.allow(job.encBudget, job.evaluator);

        job.status = JobStatus.Funded;
        emit JobFunded(jobId, job.client);
    }

    function submit(uint256 jobId, bytes32 deliverable) external {
        Job storage job = _jobs[jobId];
        if (msg.sender != job.provider) revert Unauthorized();
        if (job.status != JobStatus.Funded) revert InvalidStatus();
        job.deliverable = deliverable;
        job.status = JobStatus.Submitted;
        emit JobSubmitted(jobId, job.provider, deliverable);
    }

    function complete(uint256 jobId, bytes32 reason) external nonReentrant {
        Job storage job = _jobs[jobId];
        if (msg.sender != job.evaluator) revert Unauthorized();
        if (job.status != JobStatus.Submitted) revert InvalidStatus();

        job.status = JobStatus.Completed;

        // 3-way fee split with waiver guards
        euint64 encPlatformFee = FHE.asEuint64(platformFee);
        ebool platformAffordable = FHE.ge(job.encBudget, encPlatformFee);
        euint64 actualPlatformFee = FHE.select(platformAffordable, encPlatformFee, FHE.asEuint64(0));
        euint64 afterPlatform = FHE.sub(job.encBudget, actualPlatformFee);

        euint64 encEvalFee = FHE.asEuint64(evaluatorFee);
        ebool evalAffordable = FHE.ge(afterPlatform, encEvalFee);
        euint64 actualEvalFee = FHE.select(evalAffordable, encEvalFee, FHE.asEuint64(0));
        euint64 providerPayout = FHE.sub(afterPlatform, actualEvalFee);

        // Grant token contract transient access before each transfer
        FHE.allowTransient(providerPayout,     address(paymentToken));
        paymentToken.confidentialTransfer(job.provider, providerPayout);

        FHE.allowTransient(actualPlatformFee,  address(paymentToken));
        paymentToken.confidentialTransfer(treasury, actualPlatformFee);

        FHE.allowTransient(actualEvalFee,      address(paymentToken));
        paymentToken.confidentialTransfer(job.evaluator, actualEvalFee);

        emit JobCompleted(jobId, job.evaluator, reason);
    }

    function claimRefund(uint256 jobId) external nonReentrant {
        Job storage job = _jobs[jobId];
        if (msg.sender != job.client) revert Unauthorized();
        if (block.timestamp < job.expiredAt) revert InvalidStatus();
        if (job.status != JobStatus.Funded && job.status != JobStatus.Submitted) revert InvalidStatus();

        job.status = JobStatus.Expired;

        FHE.allowTransient(job.encBudget, address(paymentToken));
        paymentToken.confidentialTransfer(job.client, job.encBudget);

        emit JobExpired(jobId, job.client);
    }

    // Events
    event JobCreated(uint256 indexed jobId, address indexed client, address indexed provider, address evaluator, uint256 expiredAt);
    event BudgetSet(uint256 indexed jobId, address indexed client);
    event JobFunded(uint256 indexed jobId, address indexed client);
    event JobSubmitted(uint256 indexed jobId, address indexed provider, bytes32 deliverable);
    event JobCompleted(uint256 indexed jobId, address indexed evaluator, bytes32 reason);
    event JobRejected(uint256 indexed jobId, address indexed rejector, bytes32 reason);
    event JobExpired(uint256 indexed jobId, address indexed client);
}
```

## Proof-of-Payment Reputation System

```solidity
// proofOfPayment = keccak256(abi.encodePacked(nonce, verifierAddress))
// This ties reputation feedback to a real x402 payment

function giveFeedback(
    uint256 agentId,
    int128 score,        // -100 to +100 with valueDecimals=2 → -1.00 to +1.00
    uint8 valueDecimals,
    bytes calldata proofOfPayment
) external {
    // Verify proof anchors to a real payment in the verifier
    bytes32 proof = keccak256(proofOfPayment);
    require(verifier.usedNonces(/* nonce recovered from proof */), "InvalidProof");
    // ... store feedback
}
```

## Error Reference

| Error | Contract | Cause |
|---|---|---|
| `BudgetNotSet` | AgenticCommerceProtocol | `fund()` called before `setBudget()` |
| `InvalidStatus` | AgenticCommerceProtocol | Wrong job state for operation |
| `Unauthorized` | AgenticCommerceProtocol | Wrong caller for operation |
| `InvalidExpiry` | AgenticCommerceProtocol | `expiredAt <= block.timestamp` |
| `SelfDealing` | AgenticCommerceProtocol | Evaluator == client |
| `HookNotWhitelisted` | AgenticCommerceProtocol | Hook address not approved |
| `NonceAlreadyUsed` | X402PaymentVerifier | Replay attack — nonce reused |
| `InvalidPayTo` | X402PaymentVerifier | Zero address as payee |
| `OnlyTrustedToken` | X402PaymentVerifier | Callback from non-cUSDT contract |
| `InvalidCiphertext` | fhEVM coprocessor | Wrong `contractAddress` in encrypt |
| `execution reverted` (no reason) | fhEVM | Often `FHE.fromExternal` proof mismatch |

## Encryption Target Quick Reference

| Operation | encrypt contractAddress | Why |
|---|---|---|
| `cUSDT.confidentialTransfer(to, enc, proof)` | cUSDT | cUSDT runs `FHE.fromExternal` |
| `cUSDT.confidentialTransferAndCall(verifier, enc, proof, data)` | cUSDT | cUSDT runs `FHE.fromExternal` |
| `cUSDT.wrap(user, enc, proof)` | cUSDT | cUSDT runs `FHE.fromExternal` |
| `escrow.setBudget(jobId, enc, proof)` | **escrow** | Escrow runs `FHE.fromExternal` |
| `escrow.createJob(enc, proof, ...)` | **escrow** | Escrow runs `FHE.fromExternal` |
