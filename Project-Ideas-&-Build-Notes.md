# 💡 Project Ideas & Build Notes

Ideas I'm tracking. Some I'll build, some I'll drop. Notes on what's interesting and why.

[[Home]] | [[Sui Dev Docs & Resources]] | [[Community & Growth Notes]] | [[Grants & Funding]]

---

## 🔎 Option 1: Move Smart Contract Auditor (SuiQA)

> A tool that scans Move contracts and returns: vulnerabilities, gas issues, code quality score, fix suggestions. Static analysis for Move.

**Why this makes sense:**
- Code quality and breaking things to understand them is something I genuinely enjoy
- Sui Foundation has this on their wanted projects page: https://sui.io/project-ideas
- Every dev deploying on Sui would have a reason to use it
- Grant eligible: https://sui.io/programs-funding

**MVP scope:**
1. Paste Move code → run analysis → show results
2. Known vulnerability patterns database
3. GitHub PR bot (auto-comment on new Move code)
4. Shareable report link

**Stack:**
```
Frontend: React + Vite + Tailwind
Backend: Node.js or FastAPI
SDK: @mysten/sui
Analysis: custom rules engine + LLM layer
```

**Monetization options:**
| Tier | Price |
|------|-------|
| Free | 5 audits/month |
| Pro | ~$25–30/mo, unlimited |
| Pay-per-audit | ~$9 one-time |

---

## 🎮 Option 2: On-Chain Mini Games

> Provably fair mini-games on Sui — dice, coin flip, leaderboard challenges. Uses `sui::random` for on-chain randomness.

**Why interesting:**
- On-chain randomness is a unique Sui feature worth exploring
- High shareability / fun factor
- Natural earn mechanic (small house edge on volume)

**Risks:**
- Needs solid randomness implementation to be trustworthy
- Regulatory consideration depending on how it's structured

---

## 📊 Option 3: SUI Wallet & DeFi Dashboard

> Connect wallet, see all positions across Cetus, Bluefin, Suilend, Navi. P&L tracking, history, alerts.

**Why interesting:**
- A unified dashboard across protocols doesn't really exist yet
- Pure frontend + SDK work — no smart contracts needed for MVP
- Clear target audience: active DeFi users on Sui

**Stack:** React + Sui SDK + DeepBook APIs + Recharts

---

## 🤖 Option 4: Sui Telegram Alert Bot

> Bot that monitors a wallet and sends alerts: transactions, position changes, liquidation warnings.

**Why interesting:**
- Quickest to build of all options
- Good for understanding Sui RPC and event subscriptions
- Clear value for traders

**Stack:** Python + python-telegram-bot + pysui

---

## 🎁 Option 5: Batch Token Distributor

> Tool to send tokens or NFTs to many wallets in a single Programmable Transaction Block.

**Why interesting:**
- PTBs are a unique Sui feature — good showcase
- Every project doing a token launch or NFT drop needs this
- Straightforward to build

---

## 📅 90-Day Build Plan (Option 1)

| Week | Goal |
|------|------|
| 1–2 | Learn Move, deploy Hello World on testnet |
| 3–4 | Study existing audit tools for patterns |
| 5–6 | MVP: paste code → basic analysis → results UI |
| 7–8 | Vulnerability DB, improve accuracy |
| 9–10 | GitHub Actions integration |
| 11 | Docs, demo video, polish |
| 12 | Launch + apply for grant |

---

*← [[Sui Dev Docs & Resources]] | [[Community & Growth Notes]] →*