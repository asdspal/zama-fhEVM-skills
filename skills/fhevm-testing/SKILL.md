---
name: fhevm-testing
description: Write and run tests for fhEVM confidential smart contracts using Hardhat mock FHE mode and Sepolia live FHE. Use when the user asks to write tests for contracts using euint/ebool/FHE types, encrypt inputs in test files, decrypt outputs to assert values, configure Hardhat for fhEVM, run tests locally in mock mode, or debug test failures specific to FHE operations. Do NOT use for writing the contracts themselves, frontend integration, deployment, ERC-7984 token standards, security patterns, or x402 agent flows — those are handled by sibling skills (fhevm-contracts, fhevm-frontend, fhevm-token-erc7984, fhevm-security, fhevm-agents-x402).
allowed-tools: Bash, Read, Write
---

# fhevm-testing

The complete guide to testing Zama fhEVM contracts. Sourced from the official Zama fhevm-react-template, hardhat-plugin, and real developer pain points documented in community forums.

## CRITICAL — Three testing modes, three different behaviors

**The mode you test in determines what gets validated. Mock FHE passes tests that WILL fail on Sepolia.**

| Mode | Command | FHE Real? | ACL Checked? | Proof Verified? | Speed |
|---|---|---|---|---|---|
| **Mock (local Hardhat)** | `npx hardhat test` | ❌ No | ❌ No | ❌ No | ⚡ Fast |
| **Localhost node** | `pnpm chain` + `pnpm deploy:localhost` | ⚠️ Partial | ✅ Yes | ⚠️ Partial | 🐢 Medium |
| **Sepolia live** | `npx hardhat test --network sepolia` | ✅ Yes | ✅ Yes | ✅ Yes | 🐌 Slow |

**The #1 mistake**: passing all tests in mock mode and assuming Sepolia will work. It won't if:
- `FHE.allow` / `FHE.allowThis` are missing (mock ignores ACL)
- `FHE.fromExternal` proof is bound to wrong contract address (mock accepts any)
- FHE ops are in the constructor (mock allows it, Sepolia reverts)

**Rule**: always run the full test suite on Sepolia before submission. Mock mode is for fast iteration only.

## CRITICAL — Encrypting inputs in tests: session.encrypt vs fhevm

**The SDK changed between versions. Use the correct API for your installed version.**

### Current API: `@zama-fhe/react-sdk` v3 + Hardhat plugin (2025+)

```typescript
import { ethers, fhevm } from "hardhat"; // fhevm is injected by the plugin

describe("ConfidentialEscrow", function () {
  it("creates a job with encrypted amount", async function () {
    const [client, provider] = await ethers.getSigners();
    const escrow = await ethers.deployContract("ConfidentialEscrow");

    // Encrypt input — MUST pass contract address and caller address
    const enc = await fhevm
      .createEncryptedInput(
        await escrow.getAddress(),  // contractAddress — where FHE.fromExternal runs
        client.address              // userAddress — msg.sender
      )
      .add64(5_000_000n)            // 5 cUSDC with 6 decimals
      .encrypt();

    // enc.handles[0] = the externalEuint64 handle
    // enc.inputProof = the ZKPoK proof bytes
    const tx = await escrow.connect(client).createJob(
      enc.handles[0],
      enc.inputProof,
      provider.address
    );
    await tx.wait();
  });
});
```

### Multiple encrypted values in one proof (compact list)

```typescript
// Pack multiple values into one inputProof — more efficient
const enc = await fhevm
  .createEncryptedInput(await escrow.getAddress(), client.address)
  .add64(5_000_000n)   // first value → handles[0]
  .add32(86400)        // second value (deadline in seconds) → handles[1]
  .add8(3)             // third value (reputation threshold) → handles[2]
  .encrypt();

await escrow.createJob(
  enc.handles[0], // externalEuint64 encAmount
  enc.handles[1], // externalEuint32 encDeadline
  enc.handles[2], // externalEuint8 encThreshold
  enc.inputProof, // ONE proof covers all three
  provider.address
);
```

## CRITICAL — Decrypting outputs in tests

**Reading encrypted state in tests requires re-encryption with the correct wallet signature. The pattern changed in react-sdk v3.**

```typescript
import { fhevm } from "hardhat";

it("reveals encrypted balance to owner", async function () {
  const [owner] = await ethers.getSigners();
  const token = await ethers.deployContract("MyToken");

  // Read the encrypted handle from contract
  const encBalanceHandle = await token.confidentialBalanceOf(owner.address);

  // In mock mode: use fhevm.userDecrypt to get plaintext
  const clearBalance = await fhevm.userDecrypt(
    encBalanceHandle,
    owner,                          // signer with access
    await token.getAddress()        // contract that granted FHE.allow
  );

  expect(clearBalance).to.equal(1_000_000n); // 1 cUSDC
});
```

### Mock-only shortcut: debug decrypt (DO NOT use in production)
```typescript
// Only works in mock mode — bypasses ACL entirely
const plaintext = await fhevm.decrypt64(encHandle);
// Use ONLY for debugging — will fail on Sepolia
```

## CRITICAL — contractAddress in session.encrypt must match FHE.fromExternal target

**This is the most common test bug that only surfaces on Sepolia (mock accepts any address).**

```typescript
// If your contract calls:
//   escrow.setBudget(jobId, encHandle, inputProof)
// And setBudget does:
//   euint64 amount = FHE.fromExternal(encHandle, inputProof);
// Then you MUST encrypt targeting escrow, NOT the token:

// ❌ WRONG — encrypting for token when escrow consumes the proof
const enc = await fhevm
  .createEncryptedInput(await cUSDC.getAddress(), client.address) // WRONG TARGET
  .add64(amount).encrypt();
await escrow.setBudget(jobId, enc.handles[0], enc.inputProof); // REVERTS on Sepolia

// ✅ CORRECT — encrypt for the contract that runs FHE.fromExternal
const enc = await fhevm
  .createEncryptedInput(await escrow.getAddress(), client.address) // CORRECT
  .add64(amount).encrypt();
await escrow.setBudget(jobId, enc.handles[0], enc.inputProof); // Works on Sepolia
```

**Rule of thumb**: `contractAddress` in `createEncryptedInput` must equal the address of the contract whose Solidity function contains `FHE.fromExternal(handle, proof)`.

## Hardhat Configuration

```typescript
// hardhat.config.ts
import { HardhatUserConfig } from "hardhat/config";
import "@zama-fhe/hardhat-plugin";            // REQUIRED — injects fhevm object
import "@nomicfoundation/hardhat-ethers";

const config: HardhatUserConfig = {
  solidity: {
    version: "0.8.27",
    settings: {
      optimizer: { enabled: true, runs: 200 },
    },
  },
  networks: {
    hardhat: {
      // Mock FHE — fast local testing, no real cryptography
    },
    sepolia: {
      url: `https://sepolia.infura.io/v3/${process.env.INFURA_API_KEY}`,
      accounts: process.env.MNEMONIC
        ? { mnemonic: process.env.MNEMONIC }
        : [],
      chainId: 11155111,
    },
  },
  // Set deployer key via: npx hardhat vars set MNEMONIC
};

export default config;
```

## CRITICAL — MetaMask nonce caching issue on Hardhat restarts

**When you restart `npx hardhat node`, MetaMask caches the old nonce and your transactions will fail with "nonce too low".**

Fix:
1. In MetaMask: Settings → Advanced → Clear activity tab data → Reset Account
2. Or add this to your frontend for local dev:
```typescript
// Reset nonce in wagmi provider for localhost
if (chainId === 31337) {
  await window.ethereum.request({
    method: 'wallet_requestPermissions',
    params: [{ eth_accounts: {} }]
  });
}
```

## Common Test Patterns

### Full job lifecycle test
```typescript
it("completes full job lifecycle", async function () {
  const [client, provider, evaluator] = await ethers.getSigners();
  const escrow = await ethers.deployContract("ConfidentialEscrow");
  const escrowAddr = await escrow.getAddress();

  // 1. Create job with encrypted amount
  const enc = await fhevm
    .createEncryptedInput(escrowAddr, client.address)
    .add64(5_000_000n)
    .encrypt();

  await (await escrow.connect(client).createJob(
    enc.handles[0], enc.inputProof, provider.address
  )).wait();

  // 2. Fund job (in real impl: approve + transferFrom via ERC-7984)
  await (await escrow.connect(client).fundJob(1n)).wait();

  // 3. Provider submits delivery
  const deliveryHash = ethers.keccak256(ethers.toUtf8Bytes("result-v1"));
  await (await escrow.connect(provider).submitDelivery(1n, deliveryHash)).wait();

  // 4. Evaluator approves
  await (await escrow.connect(evaluator).approveJob(1n)).wait();

  // 5. Verify state
  const job = await escrow.getJob(1n);
  expect(job.state).to.equal(4); // Completed

  // 6. Verify provider can decrypt their payout
  const payoutHandle = await escrow.getEncryptedPayout(1n);
  const payout = await fhevm.userDecrypt(payoutHandle, provider, escrowAddr);
  expect(payout).to.equal(5_000_000n);
});
```

### Testing FHE gate (reputation threshold)
```typescript
it("rejects provider with insufficient reputation", async function () {
  const [, lowRepProvider] = await ethers.getSigners();
  // lowRepProvider has no reputation — score defaults to 0

  // Encrypt a threshold of 3 (reputation gate)
  const enc = await fhevm
    .createEncryptedInput(escrowAddr, client.address)
    .add8(3) // threshold tier
    .encrypt();

  await escrow.createGatedJob(enc.handles[0], enc.inputProof, ...);

  // claimJob should revert when reputation check fails
  // Note: in mock mode this may not revert — test on Sepolia to confirm gate works
  await expect(
    escrow.connect(lowRepProvider).claimJob(jobId)
  ).to.be.revertedWith("InsufficientReputation");
});
```

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `fhevm is not defined` | Hardhat plugin not installed or not imported | `npm install @zama-fhe/hardhat-plugin` and add `import "@zama-fhe/hardhat-plugin"` to config |
| `createEncryptedInput is not a function` | Wrong SDK version or stub mode | Verify `@zama-fhe/hardhat-plugin` is in `devDependencies` and plugin is imported |
| Test passes locally, reverts on Sepolia with `InvalidCiphertext` | Wrong `contractAddress` in `createEncryptedInput` | Match `contractAddress` to the contract that calls `FHE.fromExternal` |
| `nonce too high` / `nonce too low` on Hardhat restart | MetaMask nonce cache | Reset account in MetaMask (Settings → Advanced → Clear activity) |
| `TypeError: Cannot read properties of undefined (reading 'encrypt')` | `fhevm` object not injected | Confirm `import "@zama-fhe/hardhat-plugin"` is first import in hardhat.config.ts |
| FHE gate doesn't reject in tests | Mock mode skips ACL | Test on Sepolia for real gate validation |
| `execution reverted` with no reason on Sepolia | Missing `FHE.allowThis` before storing handle | Add `FHE.allowThis(handle)` immediately after every FHE operation that produces a stored handle |
| `Decryption failed: unauthorized` in userDecrypt | `FHE.allow(handle, addr)` not called for that address | Add `FHE.allow(handle, signer.address)` in the contract before storing |

## Running Tests

```bash
# Fast local mock tests (no real FHE, no ACL)
npx hardhat test

# With gas reporting
REPORT_GAS=true npx hardhat test

# Specific file
npx hardhat test test/ConfidentialEscrow.test.ts

# Real FHE on Sepolia (slow — ~30s per tx, use sparingly)
npx hardhat test --network sepolia

# Set secrets
npx hardhat vars set MNEMONIC
npx hardhat vars set INFURA_API_KEY
```
