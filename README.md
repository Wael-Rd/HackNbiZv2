# ⚖ AEQUITAS: Adversarial Justice Engine

AEQUITAS is a live demo of a high-stakes, multi-layered security architecture designed to protect sensitive financial transactions from adversarial AI attacks (like prompt injection). This demo specifically visualizes the lifecycle of a €2.4M wire transfer being targeted by an injection attack and how the "Adversarial Justice Engine" detects and neutralizes it.

## ⚡ Quick Start (One Command)
If you want to run this project immediately, run this in your terminal:
```bash
git clone https://github.com/Wael-Rd/HackNbiZv2.git && cd HackNbiZv2 && npm install && npm run dev
```

## 🛡 Security Philosophy
**"The model forgets the attack faster than the attack can do damage."**

AEQUITAS treats volatile reasoning context as a liability. By using cryptographic amnesia and multi-epoch consensus, it ensures that even if an attacker successfully influences one "epoch" of reasoning, the system self-reveals the anomaly and prevents the attack from succeeding.

## ⚙ Core Security Layers
- **🏛 Google SAIF Framework:** Strong foundations and automated defenses.
- **🔰 Model Armor API:** Pre-scan for injection templates and jailbreak signatures.
- **🛡 SENTINEL:** A zero-trust gatekeeper using DistilBERT classifiers and HMAC-SHA256 signatures.
- **🔒 Crypto Amnesia:** A mechanism that wipes volatile context while preserving a signed "Fact Capsule".
- **🔄 Multi-Epoch Consensus:** Running 3 independent agents across 3 epochs to detect divergence.
- **⚖ ARBITER:** Synthesizes prosecution, defense, and legal arguments into a final verdict.
- **⛓ Blockchain:** Seals the full trial record (including forensic data) onto an immutable ledger.

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)
- npm

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Wael-Rd/HackNbiZv2.git
   cd HackNbiZv2
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

### Running Locally
To start the development server and view the demo:
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

## 🎮 How to Use the Demo
1. **▶ RUN:** Click the "RUN" button to start the automated 17-step flow.
2. **Speed Controls:** Adjust the narration speed (SLO, MED, FST).
3. **Interactive Trial:** Watch as agents (ACCUSER, ADVOCATE, LEGIS) process the transaction across multiple epochs.
4. **Human Review:** At step 15, the "PRAETOR" layer requires a human operator to sign off on the final decision using a hardware token.
5. **Blockchain Seal:** View the final, non-repudiable record committed to the ledger.

## 🛠 Tech Stack
- **Frontend:** React (Vite)
- **Styling:** Vanilla CSS-in-JS
- **Security Concepts:** Google SAIF, Model Armor, HMAC-SHA256, FIDO2, Blockchain.

---
*Created for the HackNbiZ Hackathon.*
