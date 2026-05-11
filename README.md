# Zama fhEVM Skills — AI Agent Skill Pack for Zama Protocol

The production-grade, source-verified skill pack for building confidential smart contracts on Zama fhEVM. Every rule is grounded in real source code: OpenZeppelin Confidential Contracts v0.4.0, the official `fhevm-react-template`, `AgenticCommerceProtocol.sol`, and `X402PaymentVerifier.sol`.

**Zero hallucinated opcodes. Zero fabricated APIs. Zero filler content.**

## Skills

| Skill | What it teaches | Lines |
|---|---|---|
| [`fhevm-contracts`](./skills/fhevm-contracts/SKILL.md) | Write confidential Solidity contracts — encrypted types, FHE ops, ACL patterns, safe arithmetic | ~250 |
| [`fhevm-testing`](./skills/fhevm-testing/SKILL.md) | Test with Hardhat mock FHE + Sepolia — encrypt inputs, decrypt outputs, debug failures | ~200 |
| [`fhevm-frontend`](./skills/fhevm-frontend/SKILL.md) | Build React/Next.js frontends — react-sdk v3 hooks, WASM init, gas limits, re-encryption | ~220 |
| [`fhevm-security`](./skills/fhevm-security/SKILL.md) | Audit and harden contracts — 7 documented vulnerability classes, full checklist | ~200 |
| [`fhevm-token-erc7984`](./skills/fhevm-token-erc7984/SKILL.md) | ERC-7984 confidential tokens — setOperator, transferFrom, wrapping, disclosures | ~200 |
| [`fhevm-agents-x402`](./skills/fhevm-agents-x402/SKILL.md) | AI agent commerce — x402 relay pattern, ERC-8183 escrow, reputation, encryption targets | ~280 |

## Install

```bash
npx skills add asdspal/zama-fhevm-skills
```

Or clone and reference directly:

```bash
git clone https://github.com/asdspal/zama-fhevm-skills
```


## Key documented patterns

- **FHE.min silent clamping** — why `confidentialTransferFrom` silently underfunds and how to capture actual transferred amounts
- **encrypt contractAddress mismatch** — the #1 Sepolia-only failure: encrypting for cUSDT when escrow calls `FHE.fromExternal`
- **WASM demo mode** — how Next.js silently loads the SDK in stub mode and produces fake handles
- **ACL append-only** — permanent access grants and how to design application-layer time bounds
- **3-way fee split with FHE.select waivers** — from the real `AgenticCommerceProtocol.complete()` implementation
- **Gas limits for FHE transactions** — `eth_estimateGas` fails for FHE; mandatory hardcoded limits per operation type
- **setOperator vs approve** — ERC-7984 has no `approve()` — time-bounded `setOperator` is the only delegation mechanism
- **Nonce recovery from event logs** — when a user loses the x402 payment nonce, how to recover from `PaymentVerified` indexed topics

## Stack

- `@fhevm/solidity` — FHE Solidity library
- `@openzeppelin/confidential-contracts` v0.4.0 — ERC-7984, FHESafeMath
- `@zama-fhe/react-sdk` v3 — useEncrypt, useUserDecrypt, useAllow, useIsAllowed
- `@zama-fhe/hardhat-plugin` — Hardhat mock FHE + Sepolia testing

## License

MIT
