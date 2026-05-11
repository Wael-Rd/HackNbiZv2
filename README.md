<div align="center">

# ⚖️ AEQUITAS
### Adversarial Justice Engine

**A multi-layered AI security architecture that detects and neutralizes prompt injection attacks on high-value financial transactions — in real time.**

[![Node.js](https://img.shields.io/badge/Node.js-v18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](https://vitejs.dev/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Hackathon](https://img.shields.io/badge/Built%20at-HackNbiZ-FF6B35)](https://github.com/Wael-Rd/HackNbiZv2)

[Live Demo](#-getting-started) · [How It Works](#%EF%B8%8F-core-security-layers) · [Quick Start](#-quick-start)

</div>

---

## 📖 Overview

AEQUITAS is a live demo visualizing a **17-step security lifecycle** for a €2.4M wire transfer under active prompt injection attack. It showcases how a multi-epoch, cryptographically-grounded AI defense system detects, isolates, and adjudicates adversarial interference — before any damage is done.

> **Core philosophy:** *"The model forgets the attack faster than the attack can do damage."*

AEQUITAS treats volatile reasoning context as a liability. Through **cryptographic amnesia** and **multi-epoch consensus**, even a successfully compromised reasoning epoch self-reveals the anomaly — preventing the attack from propagating to the final verdict.

---

## ⚡ Quick Start

```bash
git clone https://github.com/Wael-Rd/HackNbiZv2.git
cd HackNbiZv2
npm install
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🛡️ Core Security Layers

| Layer | Role |
|---|---|
| 🏛️ **Google SAIF Framework** | Strong foundations and automated defenses across the AI supply chain |
| 🔰 **Model Armor API** | Pre-scans inputs for known injection templates and jailbreak signatures |
| 🛡️ **SENTINEL** | Zero-trust gatekeeper using DistilBERT classifiers and HMAC-SHA256 signatures |
| 🔒 **Crypto Amnesia** | Wipes volatile reasoning context while preserving a signed, tamper-evident *Fact Capsule* |
| 🔄 **Multi-Epoch Consensus** | Runs 3 independent agents across 3 epochs; flags divergence as an attack signal |
| ⚖️ **ARBITER** | Synthesizes prosecution, defense, and legal arguments into a final verdict |
| ⛓️ **Blockchain Seal** | Commits the full trial record (including forensic data) to an immutable ledger |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/Wael-Rd/HackNbiZv2.git
cd HackNbiZv2

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

---

## 🎮 Using the Demo

Once the server is running, you'll land on the AEQUITAS interface. Here's how to walk through the full adversarial trial:

1. **▶ RUN** — Click the `RUN` button to kick off the automated 17-step flow.
2. **Speed Controls** — Adjust narration speed with `SLO` / `MED` / `FST` buttons.
3. **Watch the Trial** — Observe agents `ACCUSER`, `ADVOCATE`, and `LEGIS` process the transaction across three independent epochs.
4. **Human-in-the-Loop** — At step 15, the `PRAETOR` layer halts execution and requires a human operator to sign off using a hardware token (FIDO2).
5. **Blockchain Seal** — The final non-repudiable verdict is committed to the ledger, viewable in the demo UI.

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Frontend | React + Vite |
| Styling | Vanilla CSS-in-JS |
| Security Concepts | Google SAIF, Model Armor, HMAC-SHA256, FIDO2, Blockchain |

---

## 📁 Project Structure

```
HackNbiZv2/
├── src/
│   ├── components/       # UI components for each security layer
│   ├── engine/           # Core AEQUITAS logic and epoch simulation
│   └── main.jsx          # App entry point
├── public/
└── package.json
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](https://github.com/Wael-Rd/HackNbiZv2/issues).

---

<div align="center">

*Built for the **HackNbiZ Hackathon** · Made with ❤️ and a healthy distrust of adversarial inputs*

</div>
