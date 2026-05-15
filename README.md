[README (3).md](https://github.com/user-attachments/files/27796250/README.3.md)
# 🔐 Web3 Security Research

> A collection of blockchain security projects covering smart contract vulnerability analysis, real-world Web3 incident writeups, and CTF challenge solutions — mapped to MITRE ATT&CK where applicable.

---

## Overview

This repository documents my self-directed research into Web3 and blockchain security — combining hands-on smart contract analysis, forensic investigation of real-world exploits, and practical CTF challenge writeups. Built alongside 1–2 years of active cryptocurrency trading on Binance, which provided practical exposure to blockchain transaction models, wallet mechanics, and on-chain activity.

---

## 🛠️ Projects

### 1. 📄 Smart Contract Vulnerability Analysis
**Tools:** Remix IDE · Slither · Mythril · Solidity  
**Standard:** SWC Registry (Smart Contract Weakness Classification)

Manual and automated static analysis of a sample ERC-20 token contract. Identified and documented 4 vulnerabilities including critical reentrancy (SWC-107), integer overflow (SWC-101), unchecked return values (SWC-104), and tx.origin authentication bypass (SWC-115) — with full remediation steps for each.

👉 [View Repository](https://github.com/mohmadhisham68-hub/smart-contract-analysis)

---

### 2. 🌉 Web3 Incident Analysis — Ronin Bridge Hack (2022)
**Type:** Real-world incident writeup  
**Loss:** ~$625 million  
**Attacker:** Lazarus Group (North Korea)

Full forensic breakdown of the Ronin Network bridge exploit — covering initial access via spearphishing, lateral movement, private key compromise, and fraudulent withdrawals. Mapped to MITRE ATT&CK techniques. Includes root cause analysis, detection failures, and recommended defensive controls.

👉 [View Repository](https://github.com/mohmadhisham68-hub/ronin-bridge-writeup/blob/main/README.md)

---

### 3. 🚩 CTF Write-ups — Blockchain & Cryptography
**Platforms:** PicoCTF · HackTheBox  
**Languages:** Python · Solidity · Web3.py

Three CTF challenge writeups covering weak RSA key exploitation, blockchain forensics via on-chain transaction analysis, and smart contract storage slot exploitation — each with full methodology, code, and key learnings.

👉 [View Repository](https://github.com/mohmadhisham68-hub/ctf-writeups-blockchain)

---

## 🗂️ Vulnerability Coverage

| Vulnerability | Standard | Severity | Project |
|---|---|---|---|
| Reentrancy | SWC-107 | Critical | Smart Contract Analysis |
| Integer Overflow | SWC-101 | High | Smart Contract Analysis |
| Unchecked Return Value | SWC-104 | Medium | Smart Contract Analysis |
| tx.origin Authentication | SWC-115 | Medium | Smart Contract Analysis |
| Weak RSA Key | CVE class | High | CTF — Weak Keys |
| Private Variable Exposure | SWC-136 | High | CTF — Vault Breaker |
| Sensitive On-chain Data | SWC-031 | Medium | CTF — Blockchain Explorer |
| Compromised Validator Keys | — | Critical | Ronin Bridge Writeup |

---

## 🔧 Tools & Technologies

| Category | Tools |
|---|---|
| Smart Contract Analysis | Remix IDE, Slither, Mythril |
| Blockchain Interaction | Web3.py, Etherscan |
| Cryptography | Python pycryptodome, FactorDB |
| Languages | Solidity, Python |
| References | SWC Registry, MITRE ATT&CK, Chainalysis |

---

## 📬 Contact

**Mohamed Hishamudeen**
[LinkedIn](https://linkedin.com/in/mohamed-hishamudeen) · [mohmadhisham68@gmail.com](mailto:mohmadhisham68@gmail.com) · [GitHub](https://github.com/mohmadhisham68-hub)
