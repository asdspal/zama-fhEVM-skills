---
name: fhevm-frontend
description: Build React/Next.js frontends that interact with Zama fhEVM confidential smart contracts using @zama-fhe/react-sdk v3. Use when the user asks to encrypt inputs before sending transactions, decrypt encrypted contract state for display, integrate the Zama relayer SDK into a frontend, build re-encryption flows, show encrypted values with reveal buttons, or wire wagmi/RainbowKit to fhEVM contracts. Do NOT use for writing contracts, testing, ERC-7984 token standards, security auditing, or x402 agent orchestration — those are handled by sibling skills (fhevm-contracts, fhevm-testing, fhevm-token-erc7984, fhevm-security, fhevm-agents-x402).
allowed-tools: Bash, Read, Write
---

# fhevm-frontend

The definitive guide for building fhEVM frontends. Sourced directly from the official `zama-ai/fhevm-react-template` and the `useFHECounterWagmi.tsx` production hook.

## CRITICAL — WASM must initialize before any FHE operation

**`@zama-fhe/sdk` loads a WebAssembly binary. If WASM isn't loaded, the SDK silently enters "demo mode" — it appears to work but produces fake handles. This is the #1 silent killer of fhEVM frontends.**

Signs of demo mode:
- Wallet shows "connected" but `encrypt()` returns placeholder handles
- No real encrypted transactions appear on Sepolia
- `enc.handles[0]` has all zeros or a fixed dummy value

**Prevention — always check initialization before rendering FHE UI:**

```typescript
// hooks/useFHEInit.ts
"use client";
import { useEffect, useState } from "react";
import { useEncrypt } from "@zama-fhe/react-sdk";

export function useFHEInit() {
  const [isReady, setIsReady] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const encrypt = useEncrypt();

  useEffect(() => {
    // Probe the SDK with a dummy encrypt to confirm WASM is loaded
    const check = async () => {
      try {
        // If this resolves without throwing, WASM is loaded
        await encrypt.mutateAsync({
          values: [{ value: 0n, type: "euint8" }],
          contractAddress: "0x0000000000000000000000000000000000000001",
          userAddress: "0x0000000000000000000000000000000000000001",
        });
        setIsReady(true);
      } catch (e) {
        // Expected to fail (wrong address) but WASM being loaded is confirmed
        // if error is NOT "SDK not initialized"
        const msg = e instanceof Error ? e.message : String(e);
        if (msg.includes("not initialized") || msg.includes("demo mode")) {
          setError("FHE SDK not initialized — check WASM bundle config");
        } else {
          setIsReady(true); // Real error but SDK is loaded
        }
      }
    };
    check();
  }, []);

  return { isReady, error };
}
```

**Block UI until ready:**
```tsx
const { isReady, error } = useFHEInit();
if (!isReady) return <div>Initializing FHE SDK...</div>;
if (error) return <div className="error">FHE Error: {error}</div>;
```

## CRITICAL — WASM webpack configuration for Next.js

**Next.js 14 App Router does NOT load WASM by default. Without this config, the SDK silently enters demo mode.**

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  webpack: (config) => {
    // Enable WASM support
    config.experiments = {
      ...config.experiments,
      asyncWebAssembly: true,
      layers: true,
    };
    return config;
  },
};

module.exports = nextConfig;
```

## CRITICAL — Gas limit must be hardcoded for FHE transactions

**`eth_estimateGas` CANNOT estimate gas for FHE transactions — encrypted operations defeat the estimator. Always hardcode gas limits. Using auto-estimate will cause intermittent "out of gas" errors on Sepolia.**

```typescript
// ✅ CORRECT — hardcoded gas for FHE writes
await writeContractAsync({
  address: contractAddress,
  abi: contractAbi,
  functionName: "createJob",
  args: [enc.handles[0], enc.inputProof, providerAddress],
  gas: 15_000_000n,  // MANDATORY for FHE transactions on Sepolia
});

// ❌ WRONG — omitting gas → estimateGas is called → fails for FHE
await writeContractAsync({
  address: contractAddress,
  abi: contractAbi,
  functionName: "createJob",
  args: [enc.handles[0], enc.inputProof, providerAddress],
  // gas: missing → broken
});
```

**Gas reference for Sepolia FHE transactions:**
- Simple encrypted storage: ~2,000,000 gas
- Job create with 3 encrypted params: ~5,000,000 gas
- Fund + transfer: ~4,500,000 gas
- Approve + release with fee split: ~6,000,000 gas
- Safe default for unknown ops: `15_000_000n` (well below Sepolia block limit of 16,777,216)

## Core SDK Hooks (react-sdk v3)

All hooks from the official `useFHECounterWagmi.tsx` template:

```typescript
import {
  useEncrypt,        // encrypt plaintext → (handle, inputProof)
  useUserDecrypt,    // decrypt encrypted handle → plaintext (wallet-signed)
  useAllow,          // acquire FHE keypair + EIP-712 signature for decryption
  useIsAllowed,      // check if current wallet has ACL access to decrypt
} from "@zama-fhe/react-sdk";
import { ZERO_HANDLE, ZamaSDKEvents } from "@zama-fhe/sdk";
```

## Complete Encryption Flow

```typescript
// hooks/useEncryptedWrite.ts
"use client";
import { useCallback } from "react";
import { useEncrypt } from "@zama-fhe/react-sdk";
import { useWriteContract, useWaitForTransactionReceipt } from "wagmi";
import { useAccount } from "wagmi";
import { bytesToHex } from "viem";

export function useCreateJob(contractAddress: `0x${string}`, abi: any[]) {
  const { address } = useAccount();
  const encrypt = useEncrypt();
  const { writeContractAsync, isPending } = useWriteContract();

  const createJob = useCallback(async (
    amountUsdc: bigint,     // e.g. 5_000_000n for 5 cUSDC
    deadlineDays: number,
    reputationTier: number,
    providerAddress: `0x${string}`
  ) => {
    if (!address) throw new Error("Wallet not connected");

    // Step 1: Encrypt all values in one compact proof
    const enc = await encrypt.mutateAsync({
      values: [
        { value: amountUsdc, type: "euint64" },       // handles[0]
        { value: BigInt(deadlineDays * 86400), type: "euint32" }, // handles[1]
        { value: BigInt(reputationTier), type: "euint8" },        // handles[2]
      ],
      contractAddress,   // MUST match contract that calls FHE.fromExternal
      userAddress: address,
    });

    // Step 2: Send transaction with hardcoded gas
    const hash = await writeContractAsync({
      address: contractAddress,
      abi,
      functionName: "createJob",
      args: [
        bytesToHex(enc.handles[0]),  // externalEuint64
        bytesToHex(enc.handles[1]),  // externalEuint32
        bytesToHex(enc.handles[2]),  // externalEuint8
        bytesToHex(enc.inputProof),  // bytes calldata inputProof
        providerAddress,
      ],
      gas: 15_000_000n,  // mandatory
    });

    return hash;
  }, [address, contractAddress, abi, encrypt, writeContractAsync]);

  return { createJob, isPending };
}
```

## Complete Re-encryption (Reveal) Flow

```typescript
// hooks/useReencrypt.ts — reveal encrypted value to connected wallet
"use client";
import { useMemo, useState, useCallback } from "react";
import { useUserDecrypt, useAllow, useIsAllowed } from "@zama-fhe/react-sdk";
import { ZERO_HANDLE } from "@zama-fhe/sdk";
import { useAccount } from "wagmi";

export function useReencrypt(
  encHandle: string | undefined,  // bytes32 handle from contract
  contractAddress: `0x${string}`
) {
  const { address } = useAccount();
  const [decryptEnabled, setDecryptEnabled] = useState(false);

  // Check if wallet has ACL permission for this handle
  const { data: isAllowed } = useIsAllowed({
    contractAddresses: [contractAddress],
  });

  // Acquire EIP-712 keypair + signature for decryption
  const { mutate: allow, isPending: isAllowing } = useAllow();

  // The actual decryption query
  const handles = useMemo(() => {
    if (!encHandle || encHandle === ZERO_HANDLE || !contractAddress) return [];
    return [{ handle: encHandle as `0x${string}`, contractAddress }];
  }, [encHandle, contractAddress]);

  const decrypt = useUserDecrypt(
    { handles },
    { enabled: decryptEnabled && !!isAllowed }
  );

  const plaintext = useMemo(() => {
    if (!encHandle || !decrypt.data) return undefined;
    return decrypt.data[encHandle as `0x${string}`];
  }, [encHandle, decrypt.data]);

  const reveal = useCallback(async () => {
    if (!isAllowed) {
      // Step 1: get FHE keypair authorized for this contract
      allow([contractAddress]);
      return;
    }
    // Step 2: enable the decrypt query
    setDecryptEnabled(true);
  }, [isAllowed, allow, contractAddress]);

  return {
    plaintext,
    reveal,
    isDecrypted: plaintext !== undefined,
    isDecrypting: decrypt.isFetching || isAllowing,
  };
}
```

## EncryptedValue UI Component

```tsx
// components/EncryptedValue.tsx
"use client";
import { useReencrypt } from "@/hooks/useReencrypt";

interface Props {
  handle: string | undefined;
  contractAddress: `0x${string}`;
  formatter?: (value: bigint) => string;
  label?: string;
}

export function EncryptedValue({
  handle,
  contractAddress,
  formatter = (v) => v.toString(),
  label,
}: Props) {
  const { plaintext, reveal, isDecrypted, isDecrypting } = useReencrypt(
    handle,
    contractAddress
  );

  return (
    <div className="flex items-center gap-2">
      {label && <span className="text-secondary text-sm">{label}:</span>}
      {isDecrypted && plaintext !== undefined ? (
        <span className="font-mono text-primary">{formatter(plaintext)}</span>
      ) : (
        <span className="font-mono text-secondary opacity-60">████████</span>
      )}
      {!isDecrypted && (
        <button
          onClick={reveal}
          disabled={isDecrypting || !handle}
          className="text-xs text-accent border border-accent px-2 py-0.5 rounded hover:bg-accent/10 disabled:opacity-40"
        >
          {isDecrypting ? "Revealing..." : "🔒 Reveal"}
        </button>
      )}
    </div>
  );
}

// Usage:
// <EncryptedValue
//   handle={job.encAmountHandle}
//   contractAddress={PRIVESCROW_ADDRESS}
//   formatter={(v) => `${(Number(v) / 1_000_000).toFixed(6)} cUSDT`}
//   label="Payment"
// />
```

## Two-Step ERC-7984 Approval + Fund Pattern

**ERC-7984 uses `setOperator` (not `approve`) for delegated transfers. This is NOT the standard ERC-20 approval flow.**

```typescript
// components/ApproveAndFund.tsx
export function useApproveAndFund(escrowAddress: `0x${string}`) {
  const { address } = useAccount();
  const encrypt = useEncrypt();
  const { writeContractAsync } = useWriteContract();
  const [step, setStep] = useState<"idle" | "approving" | "funding" | "done">("idle");

  const approveAndFund = useCallback(async (jobId: bigint, amountRaw: bigint) => {
    if (!address) return;

    // Step 1: setOperator — grant escrow time-bounded transfer rights
    // Expires in 1 hour (3600 seconds from now)
    const until = BigInt(Math.floor(Date.now() / 1000) + 3600);
    setStep("approving");
    await (await writeContractAsync({
      address: CUSDT_ADDRESS,
      abi: ERC7984_ABI,
      functionName: "setOperator",
      args: [escrowAddress, until],
      gas: 200_000n,
    }));

    // Step 2: fundJob — escrow pulls encrypted cUSDT via confidentialTransferFrom
    setStep("funding");
    await (await writeContractAsync({
      address: escrowAddress,
      abi: ESCROW_ABI,
      functionName: "fundJob",
      args: [jobId],
      gas: 4_500_000n,
    }));

    setStep("done");
  }, [address, escrowAddress, writeContractAsync]);

  return { approveAndFund, step };
}
```

## SDK Events for UX Feedback

```typescript
// Listen for SDK lifecycle events to show loading states
import { ZamaSDKEvents } from "@zama-fhe/sdk";

useEffect(() => {
  const ctrl = new AbortController();
  const { CredentialsCached, DecryptEnd } = ZamaSDKEvents;

  window.addEventListener(
    CredentialsCached,
    () => setMessage("Credentials ready, decrypting..."),
    { signal: ctrl.signal }
  );
  window.addEventListener(
    DecryptEnd,
    () => setMessage("Decryption complete!"),
    { signal: ctrl.signal }
  );

  return () => ctrl.abort();
}, []);
```

## Sepolia Gateway Configuration

```typescript
// The correct Sepolia gateway URL — wrong URL causes hanging reencrypt calls
// This is configured automatically when using fhevm-react-template
// If configuring manually:
const SEPOLIA_CONFIG = {
  chainId: 11155111,
  gatewayUrl: "https://gateway.sepolia.zama.ai",
  kmsPublicKeyUrl: "https://gateway.sepolia.zama.ai/pubkey",
};
```

## Dependencies

```bash
npm install @zama-fhe/react-sdk @zama-fhe/sdk wagmi viem @rainbow-me/rainbowkit
```

## NEVER DO THIS — Anti-patterns

```typescript
// ❌ NEVER: omit gas for FHE transactions
await writeContractAsync({ functionName: "createJob", args: [...] });
// ^ eth_estimateGas fails for FHE — always pass gas: 15_000_000n

// ❌ NEVER: use localStorage in fhEVM dApps (not supported in Claude.ai artifacts)
localStorage.setItem("encHandle", handle); // fails in artifact environment

// ❌ NEVER: encrypt for wrong contract address
const enc = await encrypt.mutateAsync({
  values: [...],
  contractAddress: TOKEN_ADDRESS,  // WRONG if escrow calls FHE.fromExternal
  userAddress: address,
});

// ❌ NEVER: render FHE UI before SDK is initialized
return <EncryptValue handle={handle} />;  // may be in demo mode
// Always check useFHEInit().isReady first

// ❌ NEVER: call eth_estimateGas for FHE transactions
const gas = await publicClient.estimateGas({ ... }); // unreliable for FHE
```
