# Alain Rahal

**Network, AIOps & Field Engineer (Cisco & Aruba) · Full-Stack & Web Migrations · Open-Source Cryptography & Cybersecurity Research**  
[Website](https://alainrahal.github.io/) · [Open-Source Portfolio](https://alainrahal.github.io/projects/) · [Technical Writing (14 Guides)](https://alainrahal.github.io/articles/) · [ITIL v4 Runbooks (10)](https://alainrahal.github.io/runbooks/) · [Vlogs & Briefings](https://alainrahal.github.io/vlogs/) · [LinkedIn](https://www.linkedin.com/in/alain-rahal-it/)

![Alain Rahal Open-Source Engineering Ecosystem](assets/engineering-map.svg)

---

### How I Build & Why These Repositories Exist

My day-to-day background is hands-on **network and field engineering** (Cisco IOS-XE, ArubaOS-CX, VLANs, L2/L3 cutovers, endpoint recovery, and ITIL v4 incident triage). These open-source starter repositories exist to turn real operational lessons into clean, inspectable code with passing tests and explicit design limitations (`DECISIONS.md`):

- **Zero-Trust Network & Field Automation:** Cisco & Aruba L2/L3 switch configuration builders, hierarchical block config parsers (`parseConfigBlocks` avoiding false positives on comments, shutdown ports, and trunk uplinks), 802.1X / DAI / BPDU Guard hardening, and out-of-band rollback safeguards.
- **Bounded AIOps & Agentic Safety (`SouL` Series):** Local telemetry sanitization (IPv4/MAC/SNMP/PEM redaction before model inference), prompt-injection defense, deterministic ITIL v4 KEDB matching, and fail-closed human-in-the-loop (HITL) approval gates aligned with NIST SP 800-207.
- **Cybersecurity & Cryptographic Web Hardening:** Strict first-party Content-Security-Policy (`script-src 'self'`, `connect-src 'none'`), SHA-256 Subresource Integrity (`SRI`), firewall ACL shadow detection, Shannon-entropy leak scanning, and RFC 9116 `security.txt`.
- **Applied Cryptography & Quantitative Starters:** Zero-dependency `node:crypto` Bitcoin protocol verification (`HASH256`, `HASH160`, constant-time `Base58Check`, `BIP-173`/`BIP-350` Bech32m, SPV Merkle proofs, `secp256k1` ECDSA) alongside modular budgeting and ETF risk engines.

---

### Open-Source Flagship & Sample Starter Repositories

> All starter repositories are MIT-licensed **open-source foundations**—fork, inspect `DECISIONS.md` and the passing `node --test` suites, and build your own applications on top.

| Repository | Stack | Engineering Scope |
|---|---|---|
| [**soul-engineering-skills**](https://github.com/AlainRahal/soul-engineering-skills) | Node.js · ESM · CI | **Agent Skills:** Composable `SKILL.md` playbooks for ITIL v4, Zero-Trust Cisco/Aruba, NIST AI & Bitcoin |
| [**soul-ops-assistant**](https://github.com/AlainRahal/soul-ops-assistant) | Node.js · ESM · CI | **Ongoing Series (Mark II):** Zero-Trust local AI router, ITIL v4 KEDB lookup & HITL approval gates |
| [**soul-cyber-defense-ai**](https://github.com/AlainRahal/soul-cyber-defense-ai) | Node.js · ESM · CI | **SouL Series:** Defensive prompt-injection detector, auth-anomaly triager & Zero-Trust AI auditor |
| [**switch-remote-config-lab**](https://github.com/AlainRahal/switch-remote-config-lab) | Node.js · ESM · CI | Sample starter: Cisco/Aruba remote & LAN switch port builder, SSHv2/OOB guard & rollback |
| [**aiops-network-rca-toolkit**](https://github.com/AlainRahal/aiops-network-rca-toolkit) | Node.js · ESM · CI | Syslog sanitizer, hierarchical Cisco/Aruba config parser, v2.0 RCA synthesizer & 10-point cutover gate |
| [**itil-incident-kedb-engine**](https://github.com/AlainRahal/itil-incident-kedb-engine) | Node.js · ESM · CI | ITIL v4 `P1`–`P4` SLA matrix, KEDB symptom matcher & ISO/IEC 20000 executive incident briefs |
| [**network-security-audit-engine**](https://github.com/AlainRahal/network-security-audit-engine) | Node.js · ESM · CI | CSP/HSTS/SRI posture scorer, firewall ACL shadow/risk analyzer, Shannon-entropy leak scanner, SHA-256 verifier |
| [**bitcoin-cryptography-verifier**](https://github.com/AlainRahal/bitcoin-cryptography-verifier) | Node.js (`node:crypto`) · ESM · CI | `HASH256`, `HASH160`, constant-time `Base58Check`, BIP-173/350 Bech32m, SPV Merkle proofs (`#100,000`), `secp256k1` ECDSA |
| [**budget-cashflow-starter**](https://github.com/AlainRahal/budget-cashflow-starter) | Node.js · ESM · CI | Sample starter: Modular 50/30/20 allocation, emergency runway & category cash-flow engine |
| [**etf-portfolio-risk-engine**](https://github.com/AlainRahal/etf-portfolio-risk-engine) | Node.js · ESM · CI | Compound DCA, TER fee drag, Sortino & Calmar ratios, 95% Historical VaR, max drawdown, threshold rebalancing |
| [**alainrahal.github.io**](https://github.com/AlainRahal/AlainRahal.github.io) | HTML5 · CSS · Strict CSP · SHA-256 SRI | Cryptographically attested Entity Home, 14 technical guides, 10 ITIL v4 runbooks & `llms.txt` |

---

### Independence & Verification
- All public repositories and articles on this profile are **independent, non-commercial research and open-source engineering work** separate from employer engagements.
- Machine-readable AI & search entity index: [`alainrahal.github.io/llms.txt`](https://alainrahal.github.io/llms.txt)
