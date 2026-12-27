# 🔐 DeFiBreacher — Security Audit Portfolio

> Independent Security Researcher specializing in **Solidity** & **Rust** smart contract audits.
> Hunting critical vulnerabilities across DeFi protocols — one finding at a time.

🌐 **[defibreacher.github.io](https://defibreacher.github.io/)** · 📧 [defibreacher@gmail.com](mailto:defibreacher@gmail.com)

---

## ⚡ Findings at a Glance

| Total | 🔴 Critical | 🟠 High | 🟡 Medium | 🟢 Low | ℹ️ Info |
|:-----:|:-----------:|:-------:|:---------:|:------:|:-------:|
| **0** | 0 | 0 | 0 | 0 | 0 |

---

## 🧪 Tooling & Methodology

| Phase | Tools / Approach |
|-------|------------------|
| Static Analysis | Slither, Aderyn, Mythril (Solidity) |
| Fuzzing | Echidna, Foundry invariant tests |
| Formal / Symbolic Verification | Halmos, Certora Prover (selective) |
| Manual Review | Line-by-line Solidity and Rust review |
| PoC | Foundry fork tests against mainnet state |
| Build | Foundry, Hardhat, Remix, VS Code |

---

## 📬 Contact

| Platform | Handle |
|----------|--------|
| 📧 Email | [defibreacher@gmail.com](mailto:defibreacher@gmail.com) |
| 🐦 X / Twitter | [@DeFiBreacher](https://x.com/DeFiBreacher) |
| 💬 Telegram | [@DeFiBreacher](https://t.me/DeFiBreacher) |
| ✍️ Medium | [@DeFiBreacher](https://medium.com/@DeFiBreacher) |

> For private disclosure requests or audit engagements, reach out via email, Telegram or X DM.

---

## 📋 Findings

*No public findings yet.* Each published finding will link to a full report: description, root cause, proof of concept and remediation.

---

## 🚦 Severity Definitions

| Level | Criteria |
|-------|----------|
| 🔴 **Critical** | Direct loss of funds or full protocol compromise, no preconditions needed |
| 🟠 **High** | Significant user impact; may require specific conditions to trigger |
| 🟡 **Medium** | Limited blast radius, or requires chaining with other issues |
| 🟢 **Low** | Minor risk; best-practice fix recommended |
| ℹ️ **Informational** | No immediate risk; code quality or design suggestion |

## 📌 Status Definitions

| Status | Meaning |
|--------|---------|
| 🔴 **Open** | Reported, awaiting acknowledgement from the team |
| 🟡 **In Review** | Team is investigating or developing a fix |
| ✅ **Fixed** | Patch deployed and verified by researcher |
| ❌ **Won't Fix** | Acknowledged but accepted risk or out of scope |

---

## 🛠 Maintaining This Repo

### Repository Structure

```
audits/
├── README.md                    ← Portfolio index (you are here)
├── findings/                    ← One file per finding
│   └── AUDIT-YYYY-###.md        ← Named by year and sequence
└── templates/
    └── finding-template.md      ← Standard finding format (PoC required)
```

### Adding a Finding

```bash
# 1. Copy the template
cp templates/finding-template.md findings/AUDIT-YYYY-###.md

# 2. Fill out all sections (PoC is mandatory)

# 3. Add a row to the Findings table and update the counts at the top

# 4. Commit with a descriptive message
git add .
git commit -m "finding: AUDIT-YYYY-### [Protocol] [Title] [Severity]"
git push origin main
```

### Findings Table

For the first finding, replace the "No public findings yet" sentence with this table:

```markdown
| ID | Title | Protocol | Severity | Date | Status |
|----|-------|----------|----------|------|--------|
| [AUDIT-YYYY-001](./findings/AUDIT-YYYY-001.md) | Title | Protocol | 🟠 High | YYYY-MM-DD | 🔴 Open |
```

---

<div align="center">

*Smart contracts don't lie, but they do surprise you.*

</div>
