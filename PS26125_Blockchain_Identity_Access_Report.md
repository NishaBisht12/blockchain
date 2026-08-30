# PS 26125 — Blockchain-Based Secure Platform for Identity, Access Control & Digital Asset Management

**Smart India Hackathon 2026 | Theme: Blockchain & Cybersecurity | Sponsor: Bharat Electronics Limited (BEL)**

---

## 📌 Problem Overview

Organizations today depend heavily on **centralized identity and access management (IAM) systems** — a single company's server holds everyone's identity, passwords, and access rules. This creates major risks:

- **Single point of failure** — if that one server is hacked, everyone's identity is compromised
- **Identity theft & unauthorized access** — centralized credential stores are the #1 target for attackers
- **No reliable ownership verification** — digital/physical assets (certificates, licenses, tickets) are tracked in disconnected databases, making authenticity and ownership history hard to verify or trust

**The ask:** Build a **decentralized, tamper-proof system** that manages identity, controls access, and proves digital asset ownership — without relying on any single central authority.

---

## 🧩 Core Concepts I Learned

### 1. Decentralized Identifiers (DID)
A DID is a **self-owned digital identity**, secured using a cryptographic key pair instead of a company-issued password.

- **Private key** — stays only on the user's device; never shared. Used to *sign* actions.
- **Public key** — openly shared, linked to the DID. Used by others to *verify* those signatures.
- **Login flow:** system sends a random "challenge" → user signs it with their private key → system verifies using the public key. No password is ever transmitted or stored centrally, so there's nothing for a hacker to steal from a server.

> **Analogy:** Signing a cheque with a signature nobody can forge — the bank verifies it's genuinely yours without needing to store your signature as a secret.

### 2. NFTs as Proof of Ownership
Digital assets (certificates, event passes, licenses, documents) are minted as **NFTs (Non-Fungible Tokens)** and linked directly to a user's DID.

- Each NFT is unique, traceable, and recorded permanently on the blockchain.
- Because thousands of nodes hold identical copies of the blockchain, no single party can secretly duplicate or alter a record — any tampering attempt won't match the rest of the network and gets rejected.

> **Analogy:** A tamper-proof, permanent receipt with the owner's name engraved on it — unlike a PDF certificate, which can be copied or forged easily.

### 3. Smart Contracts — Self-Enforcing Rules
Instead of relying on employees to "follow policy" (e.g., "only admins should mint NFTs"), the rule is written directly into code deployed on the blockchain.

- The contract **physically rejects** unauthorized actions — it's not a guideline, it's enforced automatically, every time.

> **Analogy:** A vending machine instead of a shopkeeper — no bribe, mistake, or exception can override it.

### 4. Role-Based Access Control (RBAC)
Roles — **Admin, Manager, Auditor, User** — are defined with specific permissions (mint, assign, view, transfer, approve), and these permissions are enforced by the smart contract itself, not by a database setting an insider could quietly edit.

### 5. Immutable Audit Trail
Every action — identity creation, NFT minting, ownership transfer, permission change — is permanently logged on the blockchain, publicly visible and impossible to delete or edit after the fact.

> **Analogy:** Unforgeable CCTV footage — if there's ever a dispute over ownership or access, you just "replay the tape."

---

## 🏗️ System Components (from the SIH problem statement)

| Component | Purpose |
|---|---|
| **DID Module** | Issues and verifies decentralized identities using cryptographic proofs |
| **NFT Minting & Allocation Engine** | Only authorized admins can mint NFTs and assign them to identities |
| **RBAC Smart Contract** | Defines and enforces roles + permissions for every operation |
| **Ownership Transfer Module** | Handles secure, verifiable transfer of NFT-based assets between identities |
| **Audit Trail / Ledger** | Immutable, transparent log of every identity, NFT, and access event |

---

## 🎯 Why This Problem Statement Is a Strong Choice

- **Sponsored by BEL (a PSU)** — evaluators tend to be engineers who value a genuinely working prototype over slides
- **High feasibility** — buildable with well-documented, free tools (testnets, open-source frameworks) without needing scarce government datasets
- **Clear, narrow scope** — a "systems" build rather than open-ended research, rewarding solid execution in a hackathon's tight timeframe

---

## 🛠️ Proposed Tech Stack

**Blockchain Layer**
- Solidity — smart contract language
- Hardhat / Truffle — development, testing, deployment framework
- Polygon (Mumbai/Amoy testnet) or Ethereum Sepolia testnet — low-cost, fast test deployment
- OpenZeppelin contracts — audited, standard implementations for NFTs (ERC-721) and access control (`AccessControl.sol` for RBAC)

**Decentralized Identity**
- DID standard — W3C DID spec
- ethr-did / did-jwt libraries — for creating and verifying DIDs on Ethereum-compatible chains

**Storage**
- IPFS (via Pinata or Web3.Storage) — for storing certificate/document metadata off-chain, with only the hash stored on-chain

**Backend**
- Node.js + Express — API layer connecting frontend to smart contracts
- Ethers.js / Web3.js — blockchain interaction library

**Frontend**
- React.js — dashboard UI
- MetaMask integration — wallet-based login (this *is* the DID login in practice)
- Tailwind CSS — styling

**Database (off-chain, for UI convenience only)**
- MongoDB / PostgreSQL — caching readable data (not source of truth — blockchain remains the source of truth)

---

## 📊 Suggested Demo Flow

1. User connects wallet → DID is created/verified via signature (no password)
2. Admin logs in → mints a new NFT (e.g., a "certificate") → assigns it to a user's DID
3. Dashboard shows the user's NFT-based assets with full ownership history
4. Attempt an unauthorized action (e.g., a "User" role trying to mint) → smart contract rejects it live, demonstrating RBAC enforcement
5. Show the immutable audit log — every action timestamped and traceable

---

## 📚 Key Takeaway

This problem statement replaces **"trust the company's database"** with **"trust the math and the public, unchangeable record"** — combining decentralized identity, NFT-based ownership, and code-enforced access control into one trustless system for identity, permissions, and asset management.

---

*Prepared for Smart India Hackathon 2026 — PS 26125*
