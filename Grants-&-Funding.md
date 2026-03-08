# 💰 Grants & Funding

Notes on available funding for Sui builders. Worth applying once there's a working prototype.

[[Home]] | [[Sui Dev Docs & Resources]] | [[Project Ideas & Build Notes]] | [[Community & Growth Notes]]

---

## 🌟 What's available

| Program | Amount | Notes |
|---------|--------|-------|
| **Developer Grants** | $10k – $100k | Non-dilutive cash + optional SUI tokens |
| **DeFi Moonshots** | Up to $500k liquidity | For serious DeFi protocols |
| **Academic Research** | $25k | Security/blockchain research |
| **RFPs** | Varies | Sui posts specific bounties, first-come-first-served |
| **Direct Investment** | Not fixed | For core ecosystem projects |

---

## 📝 Grant Programs

### Developer Grants (most relevant)
- URL: https://sui.io/programs-funding
- Non-dilutive — keep full ownership
- Open-source projects preferred
- Process: apply → KYC → technical review → agreement

**What gets funded:** tooling, DeFi, gaming, consumer apps, dev infrastructure
**What doesn't:** closed-source, vague specs, no community benefit

### RFPs (Request for Proposals)
- URL: https://sui.io/request-for-proposals
- Foundation publishes specific problems with budget attached
- If my project matches an active RFP, apply there first

### DeFi Moonshots
- URL: https://sui.io/programs-funding
- For teams building next-gen DeFi on Sui
- Includes liquidity incentives + direct engineering support
- More suited once a product is live and gaining traction

### LAUNCH Career / Internship
- 3-month compensated program
- Direct pathway into the Sui ecosystem
- Apply at: https://sui.io/programs-funding

---

## ✅ Before applying checklist

- [ ] Working prototype or testnet deployment
- [ ] GitHub repo with readable code and docs
- [ ] Clear 3-month milestone plan
- [ ] Know exactly how much is needed and why
- [ ] Can explain ecosystem impact in concrete terms

## 📝 Application should include

- Project overview — what it does, the problem it solves
- Technical specs — architecture, stack, Move modules involved
- Timeline with milestones (monthly)
- Budget breakdown (be specific)
- Sustainability plan after grant ends
- How many devs or users would realistically benefit

---

## 📊 Budget template (Developer Grant ~$30k)

```
Development (3 months): $20,000
  - Contracts: $5,000
  - Frontend + backend: $8,000
  - Testing: $4,000
  - Docs: $3,000

Infrastructure (6 months): $4,200
  - Hosting: $500/mo x 6
  - API costs: $200/mo x 6

Marketing / community: $4,000
  - Content, bounties, community management
  - Misc: $1,800

Total: $30,000
```

---

## 🗓️ Milestone template (3 months)

```
Month 1:
- Core contracts deployed to testnet
- MVP web app functional
- First beta users (20+)
- Deliverable: working demo + feedback doc

Month 2:
- GitHub integration live
- Vulnerability/pattern database (50+ entries)
- Public beta open
- Deliverable: 100+ uses, bot live

Month 3:
- Mainnet deployment
- Full docs
- Community launch (500+ users)
- Deliverable: mainnet app + grant report
```

---

## 🔗 Where to apply

| Resource | Link |
|----------|------|
| Sui Grants Hub | https://sui.io/programs-funding |
| RFPs | https://sui.io/request-for-proposals |
| Project ideas reference | https://sui.io/project-ideas |
| Sui grants overview | https://merge.club/program/sui-grants |

---

## 💡 Notes to self

- Apply as soon as there's a demo — don't wait for it to be perfect
- Even a small number of beta users helps the application
- Vague applications don't get through — be specific about what will be built and when
- If an RFP matches what I'm building, reference it directly
- Keep building while the application is being reviewed

---

*← [[Community & Growth Notes]] | Back to [[Home]]*

---

## 📝 Grant Application Draft — Developer Grant (~$30k)

*Draft text ready to paste into the Sui Foundation application form. Review and personalise before submitting.*

### Project name
suiHub Move Auditor

### Project overview
A static analysis tool for Move smart contracts on Sui. It scans `.move` files and flags common vulnerabilities, gas inefficiencies, and code quality issues before deployment. Available as a CLI tool and a web-based interface where developers can paste code and get instant analysis.

### Problem statement
Move developers on Sui currently have limited options for pre-deployment security checks:
- The Move Prover requires formal specifications and significant expertise — inaccessible to most developers
- No simple CLI or web tool exists for catching common issues before deploying to testnet or mainnet
- Most developers either skip security review or pay for expensive manual audits

The result: avoidable bugs reach mainnet. A lightweight, accessible analysis tool fills this gap.

### Proposed solution
A two-layer tool:

**Layer 1 — CLI:** Developers run `move-audit ./contracts/` and receive a structured report listing issues by severity (error / warning / info), with line numbers and suggested fixes. No sign-in required, no code sent to a server.

**Layer 2 — Web UI:** A browser-based interface where developers paste Move code and receive instant analysis. Free for core checks; extended ruleset available on a pro tier.

**Technical approach:** TypeScript-based analysis engine using Move source code parsing (initially heuristic/regex, moving to full AST in Phase 2). Node.js CLI wrapper for cross-platform distribution via npm. React + Vite frontend. `@mysten/sui` SDK for any on-chain components.

### Why Sui benefits
- Security tooling is a clear gap in the Sui developer ecosystem
- Reduces the risk of vulnerable contracts reaching mainnet — improves the ecosystem's security reputation
- Lowers the barrier for new Move developers to write safer code
- Open-source core increases developer confidence in the tool itself
- Potential to become standard pre-deployment tooling for all Sui projects

### Milestones (3 months)

**Month 1:** Core analysis engine + CLI
- Complete Move file parser with heuristic analysis
- Implement top 10 detection rules (security-critical)
- CLI: `move-audit [file|dir]` with structured output
- Test against 20+ real Move contracts from Sui examples repo
- Deliverable: working CLI, published to npm, GitHub repo public

**Month 2:** Web UI + expanded ruleset
- React + Vite web interface: paste code → get analysis
- Expand to 20+ detection rules
- Hosted at a public URL
- Beta user feedback from Sui Discord community (target: 20+ developers)
- Deliverable: live web app, 20+ beta users, documented ruleset

**Month 3:** Hardening + community launch
- Full documentation (rules reference, integration guide)
- GitHub Action for CI/CD integration
- Mainnet / production-ready deployment
- Community launch in Sui Discord #showcase and Sui forums
- Deliverable: production app, 100+ uses, grant report + public writeup

### Budget breakdown (~$30,000)

| Item | Amount |
|------|--------|
| Development — analysis engine + CLI (Month 1) | $9,000 |
| Development — web UI + API (Month 2) | $8,000 |
| Development — hardening, docs, CI/CD (Month 3) | $6,000 |
| Infrastructure (hosting, API costs — 6 months) | $3,600 |
| Security review of the tool itself | $2,000 |
| Community / outreach (not paid promotion) | $1,400 |
| **Total** | **$30,000** |

### Team
Solo developer. Strong background in TypeScript, Node.js, and software testing/quality assurance. Active Sui user with practical understanding of the ecosystem. Learning Move by building on this fork of MystenLabs/sui.

### Sustainability after the grant
- Core CLI remains open-source and free
- Pro tier subscription ($15–29/month) for extended rules, CI/CD integration, PDF reports
- Potential audit marketplace integration (connect developers with auditors; tool provides the pre-audit report)
- If the tool gains adoption, community contributions reduce ongoing maintenance cost

### Relevant links
- GitHub fork: https://github.com/lekataLeshitta/suiHub/tree/dev
- Project plan: https://github.com/lekataLeshitta/suiHub/blob/dev/_project/PLAN.md
- Wiki: https://github.com/lekataLeshitta/suiHub/wiki

---