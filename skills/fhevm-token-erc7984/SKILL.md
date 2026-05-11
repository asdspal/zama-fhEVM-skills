---
name: fhevm-token-erc7984
description: Build, extend, and integrate with ERC-7984 confidential tokens on Zama fhEVM — the confidential analog to ERC-20 where balances and transfer amounts are encrypted. Use when the user asks to create a confidential token, extend ERC7984 with restrictions or RWA compliance, implement setOperator for delegated transfers, use confidentialTransfer or confidentialTransferFrom in a contract, wrap plain ERC-20 into a confidential ERC-7984 token, disclose encrypted amounts for audit, or integrate ERC7984ERC20Wrapper. Do NOT use for writing non-token contracts, frontend integration, testing setup, security auditing, or x402 agent flows — those are handled by sibling skills (fhevm-contracts, fhevm-frontend, fhevm-testing, fhevm-security, fhevm-agents-x402).
allowed-tools: Bash, Read, Write
---

# fhevm-token-erc7984

The complete guide to ERC-7984 confidential tokens. Sourced directly from OpenZeppelin Confidential Contracts v0.4.0 (`ERC7984.sol`, March 2026) and the Zama Protocol documentation.

## What is ERC-7984

ERC-7984 is the confidential analog to ERC-20. All balances and transfer amounts are encrypted as `euint64`. No observer — including validators and the token contract itself — can see individual balances or transfer amounts without being explicitly authorized via the fhEVM ACL.

**Key differences from ERC-20:**

| ERC-20 | ERC-7984 |
|---|---|
| `balanceOf(addr) → uint256` | `confidentialBalanceOf(addr) → euint64` |
| `transfer(to, amount)` | `confidentialTransfer(to, encAmount, proof)` |
| `approve(spender, amount)` | `setOperator(spender, until)` — TIME-BOUNDED |
| `allowance(owner, spender)` | `isOperator(owner, spender) → bool` |
| Reverts on insufficient balance | Silent `FHE.min` clamp — transfers whatever is available |
| `totalSupply() → uint256` | `confidentialTotalSupply() → euint64` |

## CRITICAL — setOperator, NOT approve

**ERC-7984 does NOT use `approve`. It uses `setOperator(address operator, uint48 until)` — a time-bounded permission that expires automatically.**

```solidity
// ❌ WRONG — there is no approve function in ERC-7984
cUSDT.approve(escrowAddress, amount); // Does not exist

// ✅ CORRECT — time-bounded operator permission
uint48 until = uint48(block.timestamp + 3600); // 1-hour window
cUSDT.setOperator(escrowAddress, until);
// After 1 hour: isOperator returns false, transferFrom reverts
```

**In Solidity (from `ERC7984.sol`):**
```solidity
function setOperator(address operator, uint48 until) public virtual {
    _setOperator(msg.sender, operator, until);
}

function isOperator(address holder, address spender) public view virtual returns (bool) {
    return holder == spender || block.timestamp <= _operators[holder][spender];
}
```

**Frontend pattern:**
```typescript
// Step 1: grant operator (1-hour expiry)
const until = BigInt(Math.floor(Date.now() / 1000) + 3600);
await writeContractAsync({
  address: CUSDT_ADDRESS,
  abi: ERC7984_ABI,
  functionName: "setOperator",
  args: [escrowAddress, until],
  gas: 200_000n,
});

// Step 2: escrow can now pull funds for 1 hour
await writeContractAsync({
  address: escrowAddress,
  abi: ESCROW_ABI,
  functionName: "fundJob",
  args: [jobId],
  gas: 4_500_000n,
});
```

## CRITICAL — confidentialTransferFrom returns actual transferred amount

**`confidentialTransferFrom` uses `FHE.min(balance, requested)` internally. The actual amount transferred may be LESS than requested. Always capture the return value.**

```solidity
// From ERC7984.sol _update():
// If sender has insufficient balance, FHESafeMath.tryDecrease clamps to 0
// and the transfer silently sends whatever is available

// ❌ WRONG — assumes requested == transferred
function fund(uint256 jobId) external {
    paymentToken.confidentialTransferFrom(
        msg.sender, address(this), _jobs[jobId].encBudget
    );
    // Bug: if client had less than encBudget, job is underfunded but marked complete
    _jobs[jobId].funded = true;
}

// ✅ CORRECT — use actual transferred amount
function fund(uint256 jobId) external {
    euint64 actualReceived = paymentToken.confidentialTransferFrom(
        msg.sender, address(this), _jobs[jobId].encBudget
    );
    // Update budget to what was ACTUALLY received
    _jobs[jobId].encBudget = actualReceived;
    FHE.allowThis(_jobs[jobId].encBudget);
    FHE.allow(_jobs[jobId].encBudget, _jobs[jobId].client);
    FHE.allow(_jobs[jobId].encBudget, _jobs[jobId].provider);
    _jobs[jobId].funded = true;
}
```

## Minimal ERC-7984 Token Implementation

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.27;

// Config FIRST — always
import {ZamaEthereumConfig} from "@fhevm/solidity/config/ZamaConfig.sol";
import {FHE, euint64, externalEuint64} from "@fhevm/solidity/lib/FHE.sol";
import {ERC7984} from "@openzeppelin/confidential-contracts/token/ERC7984/ERC7984.sol";
import {Ownable2Step, Ownable} from "@openzeppelin/contracts/access/Ownable2Step.sol";

contract ConfidentialUSDT is ZamaEthereumConfig, ERC7984, Ownable2Step {
    constructor(address owner)
        ERC7984("Confidential USDT", "cUSDT", "https://example.com/contract")
        Ownable(owner)
    {}
    // NO FHE ops in constructor

    // Mint with plaintext amount (for initial distribution / testing)
    function mint(address to, uint64 amount) external onlyOwner {
        euint64 encAmount = FHE.asEuint64(amount);
        FHE.allowThis(encAmount);
        FHE.allow(encAmount, to);
        _mint(to, encAmount);
    }

    // Mint with encrypted amount (for privacy-preserving distribution)
    function confidentialMint(
        address to,
        externalEuint64 encryptedAmount,
        bytes calldata inputProof
    ) external onlyOwner {
        euint64 amount = FHE.fromExternal(encryptedAmount, inputProof);
        FHE.allowThis(amount);
        FHE.allow(amount, to);
        _mint(to, amount);
    }
}
```

## Wrapping ERC-20 into ERC-7984

**Use `ERC7984ERC20Wrapper` to create a confidential wrapper for any existing ERC-20 (like USDC):**

```solidity
import {ZamaEthereumConfig} from "@fhevm/solidity/config/ZamaConfig.sol";
import {ERC7984ERC20Wrapper} from "@openzeppelin/confidential-contracts/token/ERC7984/extensions/ERC7984ERC20Wrapper.sol";

contract WrappedCUSDC is ZamaEthereumConfig, ERC7984ERC20Wrapper {
    constructor(address underlyingUSDC)
        ERC7984ERC20Wrapper(
            IERC20(underlyingUSDC),
            "Confidential USDC",
            "cUSDC",
            "https://example.com/contract"
        )
    {}
}

// Usage: user wraps 10 USDC → receives 10 cUSDC (encrypted balance)
// 1. usdc.approve(wrappedCUSDC, 10_000_000)
// 2. wrappedCUSDC.wrap(userAddress, 10_000_000)
// To unwrap: wrappedCUSDC.unwrap(encAmount, proof) → burns cUSDC, returns USDC
```

## ERC-7984 Extensions Reference

```
ERC7984                    ← base confidential token
├── ERC7984ERC20Wrapper    ← wrap/unwrap plain ERC-20 ↔ confidential
├── ERC7984Freezable       ← freeze/unfreeze specific addresses
├── ERC7984Restricted      ← allowlist/blocklist transfer restrictions
├── ERC7984Rwa             ← Real World Asset compliance (forced transfers, etc.)
├── ERC7984Hooked          ← before/after transfer hooks
├── ERC7984ObserverAccess  ← grant read access to balance observers
├── ERC7984Votes           ← governance voting with confidential balances
└── ERC7984Omnibus         ← confidential subaccounts within one contract
```

## Encrypted Amount Disclosure (for audit)

**ERC-7984 includes a built-in two-step mechanism for publicly disclosing encrypted amounts — for regulatory compliance or audit:**

```solidity
// Step 1: request public decryption (anyone with ACL access can request)
token.requestDiscloseEncryptedAmount(encryptedHandle);
// → calls FHE.makePubliclyDecryptable(handle)
// → emits AmountDiscloseRequested event
// → Gateway picks up and decrypts (takes a few blocks)

// Step 2: anyone submits the decryption proof (provided by Gateway)
token.discloseEncryptedAmount(
    encryptedHandle,
    cleartextAmount,    // uint64 plaintext
    decryptionProof     // bytes from Gateway
);
// → emits AmountDisclosed(handle, cleartext)
// → amount is now verifiably public
```

## FHESafeMath in Token Contracts

**Always use `FHESafeMath` for balance arithmetic — never bare `FHE.add`/`FHE.sub`:**

```solidity
import {FHESafeMath} from "@openzeppelin/confidential-contracts/utils/FHESafeMath.sol";

// From the real ERC7984._update() implementation:
function _update(address from, address to, euint64 amount) internal returns (euint64 transferred) {
    ebool success;
    euint64 ptr;

    if (from != address(0)) {
        euint64 fromBalance = _balances[from];
        (success, ptr) = FHESafeMath.tryDecrease(fromBalance, amount);
        FHE.allowThis(ptr);
        FHE.allow(ptr, from);
        _balances[from] = ptr;
    }

    transferred = FHE.select(success, amount, FHE.asEuint64(0));

    if (to != address(0)) {
        ptr = FHE.add(_balances[to], transferred);
        FHE.allowThis(ptr);
        FHE.allow(ptr, to);
        _balances[to] = ptr;
    }

    // Grant access to both parties for the transferred amount
    if (from != address(0)) FHE.allow(transferred, from);
    if (to != address(0)) FHE.allow(transferred, to);
    FHE.allowThis(transferred);

    emit ConfidentialTransfer(from, to, transferred);
}
```

## Complete Transfer Function Reference

```solidity
// 1. Transfer with encrypted input (standard path — user provides fresh ciphertext)
token.confidentialTransfer(to, externalEuint64 encAmount, bytes inputProof);

// 2. Transfer with existing handle (when caller already has ACL access)
token.confidentialTransfer(to, euint64 amount);
// Requires: FHE.isAllowed(amount, msg.sender) == true

// 3. TransferFrom with encrypted input (operator pattern)
token.confidentialTransferFrom(from, to, externalEuint64 encAmount, bytes inputProof);
// Requires: isOperator(from, msg.sender) == true

// 4. TransferFrom with existing handle
token.confidentialTransferFrom(from, to, euint64 amount);
// Requires: FHE.isAllowed(amount, msg.sender) && isOperator(from, msg.sender)

// 5. Transfer and call (transfer + callback in one tx)
token.confidentialTransferAndCall(to, encAmount, inputProof, data);
// Calls IERC7984Receiver.onConfidentialTransferReceived on recipient
// Used by x402 verifier relay pattern

// 6. TransferFromAndCall
token.confidentialTransferFromAndCall(from, to, encAmount, inputProof, data);
```

## ERC-7984 Interface Checklist

```solidity
interface IERC7984 {
    // View
    function name() external view returns (string memory);
    function symbol() external view returns (string memory);
    function decimals() external view returns (uint8);          // default: 6
    function contractURI() external view returns (string memory);
    function confidentialTotalSupply() external view returns (euint64);
    function confidentialBalanceOf(address) external view returns (euint64);
    function isOperator(address holder, address spender) external view returns (bool);

    // Write
    function setOperator(address operator, uint48 until) external;
    function confidentialTransfer(address to, externalEuint64, bytes calldata) external returns (euint64);
    function confidentialTransfer(address to, euint64) external returns (euint64);
    function confidentialTransferFrom(address from, address to, externalEuint64, bytes calldata) external returns (euint64);
    function confidentialTransferFrom(address from, address to, euint64) external returns (euint64);
    function confidentialTransferAndCall(address to, externalEuint64, bytes calldata, bytes calldata data) external returns (euint64);
    function confidentialTransferFromAndCall(address from, address to, externalEuint64, bytes calldata, bytes calldata data) external returns (euint64);
    function requestDiscloseEncryptedAmount(euint64) external;
    function discloseEncryptedAmount(euint64, uint64 cleartext, bytes calldata proof) external;

    // Events
    event ConfidentialTransfer(address indexed from, address indexed to, euint64 amount);
    event OperatorSet(address indexed holder, address indexed operator, uint48 until);
    event AmountDiscloseRequested(euint64 indexed amount, address indexed requester);
    event AmountDisclosed(euint64 indexed amount, uint64 cleartext);
}
```

## Installation

```bash
npm install @openzeppelin/confidential-contracts @fhevm/solidity @openzeppelin/contracts
```

## NEVER DO THIS

```solidity
// ❌ NEVER: use approve instead of setOperator
cUSDT.approve(spender, amount); // function does not exist in ERC-7984

// ❌ NEVER: assume confidentialTransferFrom transferred the full amount
paymentToken.confidentialTransferFrom(from, to, requestedAmount);
// ^ use the return value — actual may be less

// ❌ NEVER: skip FHE.allowThis after balance update
_balances[to] = FHE.add(_balances[to], amount);
// ^ next tx read fails — add FHE.allowThis(_balances[to])

// ❌ NEVER: call setOperator without expiry (until=0 means already expired)
cUSDT.setOperator(escrow, 0); // isOperator returns false immediately

// ❌ NEVER: FHE ops in ERC7984 constructor
constructor() ERC7984("Token", "TKN", "uri") {
    _supply = FHE.asEuint64(1000); // reverts on Sepolia
}
```
