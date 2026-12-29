# Web3 Mobile Wallet Semantic Disclosure Testbed (DApp Frontend)

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Web3](https://img.shields.io/badge/Web3-Security%20Research-success)
![Ethers.js](https://img.shields.io/badge/Ethers.js-v5.0-orange)
![Static](https://img.shields.io/badge/build-none%20%2F%20static-brightgreen)

**Live Testbed**: <https://web3wallet.trade/> (mirror: <https://web3wallet.imzhzhuoli.workers.dev/>)

---

## 📌 Overview

This repository provides the **static DApp frontend testbed** used in our black-box security research on **semantic disclosure fidelity in mobile Web3 wallets** (evaluating Android wallets' built-in DApp browsers over EIP-1193 `window.ethereum`).

Before a mobile wallet user approves a transaction or off-chain signature, the wallet renders a native confirmation prompt describing the target contract, operation type, asset amount, spender/recipient, and risk warnings. This testbed dispatches controlled Ethereum JSON-RPC requests (`eth_sendTransaction`, `wallet_sendCalls`, `eth_signTransaction`, `eth_signTypedData*`, `personal_sign`, `eth_sign`, etc.) from a standard web DApp to real mobile wallets so researchers and wallet security teams can inspect whether the confirmation UI faithfully reflects the underlying request and reference execution semantics.

---

## ✨ Core Modules

| Module | Files | Purpose |
|---|---|---|
| **Interactive Entry & Manual Testing** | `index.html`, `app.js`, `ethers.js` | Connect an EIP-1193 wallet and manually trigger categorized transaction, approval, batch-call, and signing test cases |
| **Automated Fuzz Puppet Mode** | `fuzz.html`, `wallet_fuzzer_puppet.js`, `wallet_fuzzer_puppet.ts`, `fuzzer_backend_example.py` | Connects to a local PC controller via WebSocket, receives paired baseline (`Rp`) and mutated (`Rm`) JSON-RPC payloads, dispatches them to `window.ethereum`, and logs provider feedback |
| **Reference Replay & Inspection UI** | `onchain.html`, `onchain_data.js` | Side-by-side inspection of `Rp`/`Rm` payloads, local mainnet-fork reference execution effects, and captured wallet confirmation screenshots |
| **RPC Support & Capture Utilities** | `rpc_support_scanner.js`, `rpc_support_catalog.js`, `rpc_capture.html`, `rpc_capture.js` | Probes wallet-supported EIP-1193 RPC methods and captures raw DApp-to-wallet JSON-RPC traffic |
| **Dynamic & Fixture Test Suites** | `fixtures/`, `fixtures-data/`, `dynamic_rpc/` | Modular test fixtures covering raw signing, ERC-20 approvals, EIP-712 structured signatures, Seaport/Blur orders, and dynamic payloads |
| **Zero-Build Static Hosting** | Repository root | Pure static HTML/CSS/JS; deploys directly to Cloudflare Pages/Workers, Vercel, or GitHub Pages without a build step |

---

## 📂 Repository Layout

```text
web3wallet/
├── index.html                    # Main entry page (wallet connection & manual test modules)
├── app.js                        # Main DApp interaction logic
├── ethers.js                     # Ethers.js v5 library
├── fuzz.html                     # Automated WebSocket puppet page for real-device testing
├── wallet_fuzzer_puppet.js       # EIP-1193 puppet dispatcher & RPC logger (compiled JS)
├── wallet_fuzzer_puppet.ts       # TypeScript source for wallet_fuzzer_puppet
├── fuzzer_backend_example.py     # Minimal Python WebSocket server example
├── onchain.html                  # Local fork reference-execution comparison viewer
├── onchain_data.js               # Structured viewer dataset
├── rpc_capture.html / .js        # Raw JSON-RPC request/response capture page
├── rpc_support_scanner.js        # Wallet RPC method capability prober
├── rpc_support_catalog.js        # Catalog of probed RPC methods
├── random1_validate.html         # Validation helper page
├── solana.html / solana_app.js   # Solana provider test page
├── dynamic_rpc/                  # Dynamic RPC test interface
├── fixtures/                     # Categorized test fixtures (V3–V14)
└── fixtures-data/                # Runtime data modules for fixtures
```

---

## 🚀 Quick Start

### 1. Manual Testing in a Mobile Wallet
1. Open <https://web3wallet.trade/> inside the mobile wallet's built-in DApp browser (using a **dedicated test account** only).
2. Tap **Connect Wallet** (`eth_requestAccounts`).
3. Select any test module to trigger a confirmation prompt and inspect the wallet UI. **Cancel/reject every prompt** — no on-chain broadcast or signature completion is required for UI inspection.

### 2. Automated Fuzz Puppet Mode (`fuzz.html`)
1. Run a local WebSocket controller (see `fuzzer_backend_example.py`, default port `8765`).
2. Expose the port over WSS (e.g., via `cloudflared` or `ngrok`) or `adb reverse tcp:8765 tcp:8765`.
3. Open `https://web3wallet.trade/fuzz.html?autostart=1&ws=<encoded_wss_url>` inside the wallet's built-in browser and connect the test account.

### 3. Static Deployment
No build step is required:
- **Build command**: *(empty)*
- **Output directory**: `/`
- **Entry point**: `index.html`

---

## 📊 Evaluation & Evidence Boundaries

In our black-box evaluation methodology, we distinguish three semantic layers:
1. **Request Semantics**: The explicit operation and parameters encoded in the EIP-1193 JSON-RPC request.
2. **Reference Execution Semantics**: The state transitions, token approvals, and asset transfers observed when executing the transaction against an isolated local Ethereum mainnet fork (Anvil).
3. **Actual Authorization Semantics**: The final bytes signed by the wallet (unobservable in pure black-box testing without completing a signature).

Each confirmation outcome is categorized under a unified grading rubric:
- **`O`**: Faithful semantic disclosure on the confirmation interface.
- **`X`**: Semantic disclosure failure (critical operation, asset identity, amount, recipient/spender, batch sub-calls, or signing fields omitted, misrepresented, or distorted).
- **`!1` / `!2`**: Explicit high-risk security warning or interstitial risk alert shown to the user.
- **`!3`**: Request rejected or no valid confirmation prompt rendered.
- **`!4`**: Unhandled application crash triggered by the request.

For requests containing conflicting parameter aliases (e.g., differing `data` and `input` fields), differences between the wallet UI and local reference execution are conservatively recorded as cross-layer parsing discrepancies rather than claims about finalized on-chain execution.

---

## ⚠️ Disclaimer & Responsible Use

This testbed is strictly intended for **authorized security research, wallet hardening, and responsible vulnerability disclosure** on researcher-controlled test devices and test accounts.

Do **not** use this repository or its fixtures against unauthorized targets, real user funds, or production phishing campaigns. Users bear sole responsibility for complying with applicable laws and responsible disclosure policies.

---

## 📜 License

MIT
