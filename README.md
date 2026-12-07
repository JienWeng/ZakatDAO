<p align="center"><img src="docs/banner.svg" alt="ZakatDAO: zakat collection and distribution prototype with a hash-linked ledger, DAO voting and a governance token" width="100%"></p>

<p align="center">
  <img alt="Solidity 0.8.17" src="https://img.shields.io/badge/Solidity-0.8.17-363636?style=flat-square&logo=solidity&logoColor=white">
  <img alt="Flask 2.3.3" src="https://img.shields.io/badge/Flask-2.3.3-000000?style=flat-square&logo=flask&logoColor=white">
  <img alt="Hardhat 2.23" src="https://img.shields.io/badge/Hardhat-2.23-FFF100?style=flat-square">
  <img alt="Polygon testnet" src="https://img.shields.io/badge/Polygon-testnet-7B3FE4?style=flat-square&logo=polygon&logoColor=white">
  <img alt="Status: hackathon prototype" src="https://img.shields.io/badge/status-hackathon%20prototype-64748b?style=flat-square">
  <img alt="Award: Universiti Malaya Hackathon 2025" src="https://img.shields.io/badge/award-UM%20Hackathon%202025-10b981?style=flat-square">
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/JienWeng/ZakatDAO?style=flat-square">
</p>

<p align="center">
  <a href="https://zakatdao.onrender.com">Live demo</a> ·
  <a href="Documentations/ZakatDao-pitch.pdf">Pitch deck</a> ·
  <a href="https://jienweng.netlify.app/assets/misc/report-ZakatDAO.pdf">Solution overview</a> ·
  <a href="Documentations">Documentations folder</a>
</p>

## Overview

ZakatDAO is a prototype platform for collecting and distributing zakat in a way that is transparent, Shariah-compliant and governed by the community. Jien Weng built it on his own, and it was **the only solo award-winning project at the Universiti Malaya Hackathon 2025**.

Zakat, one of the five pillars of Islam, requires Muslims to give a portion of their wealth to those in need, across eight asnaf (recipient groups) defined by Islamic law. Traditional distribution can suffer from limited transparency, costly intermediaries and poor reach into rural or underbanked communities. ZakatDAO explores how a public ledger, DAO voting, priority scoring and e-wallet vouchers could address those problems while state Islamic councils keep oversight.

The repository contains a working Flask web app (donations, a hash-linked public ledger, DAO proposals and voting, scored disbursements, vouchers) and a Solidity governance token with a Hardhat deployment script for the Polygon testnet.

## Highlights

- **Hash-linked public ledger.** Every donation (`IN`) and disbursement (`OUT`) is appended to `data/ledger.csv` with a block height, a SHA-256 block hash, the previous block's hash and two validator signatures. `/api/verify-chain` checks the chain.
- **DAO proposals and weighted voting.** Manual disbursements become proposals. Authority and donor votes are weighted, with a 24-hour window, at least 3 votes and a 60% weighted approval threshold.
- **Governance token (ZGT).** A non-transferable ERC-20 with 0 decimals and owner-only minting and burning. In the web app, donors earn ZGT for donating and voting.
- **Priority-scored disbursement.** Recipients are scored out of 10 from asnaf category, family size, monthly income and eligibility, then funded in score order, with a simulation mode before anything is written.
- **Vouchers with QR codes.** Each donation gets a voucher code and a downloadable voucher with a QR code. Usage at partner merchants is tracked per voucher.
- **Touch 'n Go integration (simulated).** Disbursements can be sent to a mock TNG eWallet, with merchants and transactions logged locally.

## Screenshots

[![ZakatDAO home page](img/banner.png)](https://zakatdao.onrender.com)

| | |
|---|---|
| <img src="docs/screenshots/ledger.png" alt="Public transaction ledger with 3D block view"><br><sub>Public ledger with a 3D view of linked blocks</sub> | <img src="docs/screenshots/donate.png" alt="Donation form"><br><sub>Donation form</sub> |
| <img src="docs/screenshots/proposals.png" alt="DAO proposals"><br><sub>DAO proposals and voting status</sub> | <img src="docs/screenshots/ai.png" alt="AI-powered disbursement"><br><sub>Scored disbursement (admin)</sub> |
| <img src="docs/screenshots/allocations.png" alt="Zakat allocation policies"><br><sub>Allocation policies across the eight asnaf</sub> | <img src="docs/screenshots/tokens.png" alt="Governance token dashboard"><br><sub>ZGT governance token dashboard</sub> |

<sub>Captured from a local run with the sample data in <code>data/</code>.</sub>

## How it works

```mermaid
flowchart LR
    D([Donor]) -->|"/donate"| DON[Donation and voucher]
    DON -->|"IN entry"| L[("Hash-linked ledger<br/>data/ledger.csv")]
    DON -->|"ZGT reward"| T[("Token balances<br/>data/tokens.json")]
    DON --> Q[QR voucher]

    A([Admin]) -->|"/disburse"| P[DAO proposal]
    D -->|vote| P
    AU([Authority]) -->|vote| P
    P -->|"approved: 60% weighted, 3+ votes"| L

    A -->|"/admin/ai-disbursement"| S["Priority scoring<br/>ai_disbursement.py"]
    S -->|"OUT entries"| L

    L --> TNG[Simulated TNG eWallet]
    TNG --> U[Voucher usage at merchants]
    L --> PUB["Public ledger and /api/ledger.json"]

    subgraph Chain["Polygon testnet (Hardhat)"]
      ZGT[ZakatGovernanceToken.sol]
    end
```

The web app keeps its state in JSON and CSV files under `data/`. The ZGT contract and its deploy script stand alone: the app tracks token balances in `data/tokens.json` rather than calling the contract.

The sample data uses demo accounts only: sign in as `donor1@example.com` with password `demo1234`.

### Governance token (ZGT)

Reward rules from `utils/rewards.py`:

| Action | ZGT |
|---|---|
| Donation | 1 per RM 10 donated, up to 100 per donation |
| First donation | 50 bonus |
| Voting on a proposal | 5 |
| Approved proposal | 20 |

The contract (`contracts/ZakatGovernanceToken.sol`) only lets the owner and approved contracts transfer tokens, so ZGT cannot be traded.

### DAO voting

From `dao_voting.py`:

- **Window:** 24 hours.
- **Quorum:** at least 3 votes. A proposal is rejected only once it has 6 or more votes without reaching approval.
- **Approval:** a weighted approval of 60% or more, combining the authority approval rate and the donor approval rate.
- **Weights:** the prototype weights authorities and donors at 50% each. The governance design gives state Islamic councils 51% and donors 49%.
- **Proposal types:** disbursements (for example, funds for a named recipient) and allocation policy changes (asnaf percentages and usage categories). Approved allocation proposals update `data/allocations.json`.

Default asnaf allocations: fakir 25%, miskin 25%, amil 12.5%, muallaf 12.5%, and riqab, gharimin, fisabilillah and ibnu sabil 6.25% each.

### Priority scoring

`ai_disbursement.py` scores each recipient out of 10:

- a base score multiplied by an asnaf category weight (fakir 1.8, miskin 1.6, riqab 1.4, gharimin and ibnu sabil 1.3, muallaf 1.2, fisabilillah 1.1);
- plus 0.8 per family member, capped at 3;
- multiplied by 1.4, 1.2 or 1.1 for monthly income under RM 2,000, RM 3,000 or RM 4,000;
- multiplied by 0.3 if the recipient is not yet eligible again.

Recipients are funded in score order, up to 90% of available funds by default, at RM 1,500 times the score ratio, with a minimum of RM 30 per payment. In the wider design these scores are recommendations: large or sensitive disbursements still go to a DAO vote.

### Ledger entry

Each row in `data/ledger.csv` has these fields:

```text
transaction_id, block_height, block_hash, prev_block_hash, transaction_type (IN/OUT),
timestamp, amount, user, email, notes, voucher_code, zakat_type_id, zakat_type_name,
recipient_id, disbursement_type, signatures
```

## Concept and roadmap

The aim is a zakat system where every donation, vote and disbursement is publicly visible, funds reach the eight asnaf fairly, and donors share decisions with the authorities.

**Objectives**

1. **Transparency:** a public ledger of all donations, votes and disbursements.
2. **Shariah compliance:** allocation to the eight asnaf, overseen by state Islamic councils.
3. **Shared governance:** donors and state authorities decide together through the DAO.
4. **Inclusion:** e-wallets (TNG, Boost, FPX) and QR vouchers for underbanked and rural recipients.
5. **Efficiency:** priority scoring and smart contracts to remove intermediaries and reduce operating costs.

**State-by-state rollout (planned).** Each state would run its own instance, connected to its Islamic council and local e-wallets, with its own ledger, governance token and contracts. Councils would hold 51% of the voting weight. The plan starts with a pilot in one state (for example, Selangor); the pitch deck proposes a 6-month pilot programme before onboarding the remaining state councils.

**Future improvements**

1. Layer 2 scaling (Optimism or Arbitrum) for lower transaction costs.
2. Real-time data feeds for more accurate prioritisation.
3. iOS and Android apps for donors and recipients.
4. More payment systems, including international ones such as PayPal or Alipay.
5. Impact reports and analytics for donors.
6. Expansion beyond Malaysia.
7. A sadaqah-based DAO for more general giving.

## Tech stack

| Layer | Technology |
|---|---|
| Web app | Python, Flask 2.3.3, Jinja2 templates |
| Front end | Bootstrap 5.3, Bootstrap Icons, Chart.js, three.js (all via CDN) |
| Smart contract | Solidity 0.8.17, OpenZeppelin ERC-20 and Ownable |
| Tooling | Hardhat 2.23, hardhat-waffle, hardhat-etherscan |
| Network | Polygon Mumbai testnet via Alchemy, verification on Polygonscan |
| Data | JSON and CSV files in `data/` |
| Vouchers | qrcode, Pillow |
| Payments | Touch 'n Go eWallet (simulated) |

The original design also proposed React and Tailwind CSS, IPFS for off-chain storage, machine-learning models for prioritisation, and AWS and Docker for deployment. These are not part of this repository.

## Quick start

Requirements: Python 3 and pip. Node.js is only needed for the smart contract.

```bash
git clone https://github.com/JienWeng/ZakatDAO
cd ZakatDAO

python -m venv venv
source venv/bin/activate         # Windows: venv\Scripts\activate

pip install -r requirements.txt  # or: chmod +x install_dependencies.sh && ./install_dependencies.sh
flask run                        # or: python app.py
```

Open <http://127.0.0.1:5000>. For the admin pages, set `ZAKATDAO_ADMIN_PASSWORD` (and optionally `ZAKATDAO_ADMIN_USERNAME`, default `admin`) before starting the app. If installation fails (for example, `distutils` or Pillow errors on Python 3.12), see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

### Deploy the governance token (optional)

Create a `.env` file with `ALCHEMY_API_KEY`, `PRIVATE_KEY` and `POLYGONSCAN_API_KEY`, then run:

```bash
npm install
npx hardhat run scripts/deploy.js --network mumbai
```

`scripts/deploy.js` deploys `ZakatGovernanceToken`, waits for 6 block confirmations and then verifies the contract on Polygonscan.

### Usage

- **Donate:** go to `/donate`, enter an amount and receive a voucher code. Track it on `/ledger` or `/voucher/<code>`.
- **Disburse:** log in at `/admin/login`, review funds on `/admin`, then use `/disburse` (creates a DAO proposal) or `/admin/ai-disbursement` (scored, with a simulation option).
- **Vote:** view proposals on `/dao/proposals` and vote from `/proposal/<id>`.
- **Vouchers:** recipients use a TNG voucher at partner merchants. Usage is logged to `data/usage.csv` and shown on `/voucher/<code>/usage`.

<details>
<summary><strong>Pages and API endpoints</strong></summary>

**Public pages**

| Path | Purpose |
|---|---|
| `/` | Home |
| `/donate` | Donation form |
| `/confirmation` | Donation confirmation |
| `/ledger` | Public transaction ledger |
| `/voucher/<code>` | Voucher details |
| `/voucher/<code>/usage` | Voucher usage history |
| `/download-voucher/<code>` | Download a voucher |
| `/donor/register`, `/donor/login`, `/donor/logout` | Donor accounts |

**Admin**

| Path | Purpose |
|---|---|
| `/admin/login`, `/admin/logout` | Admin session |
| `/admin` | Admin dashboard |
| `/admin/recipients` | Recipient management |
| `/admin/ai-disbursement` | Scored disbursement |
| `/disburse` | Manual disbursement (creates a proposal) |

**DAO**

| Path | Purpose |
|---|---|
| `/dao` | Governance dashboard |
| `/dao/proposals` | All proposals |
| `/proposal/<id>` | Proposal details |
| `/proposal/<id>/vote`, `/dao/vote/<id>` | Cast a vote |
| `/dao/allocations` | Current allocation policies |
| `/dao/allocations/propose` | Propose an allocation change (admin) |
| `/dao/tokens` | ZGT balances |
| `/dao/tokens/mint` | Mint ZGT (admin) |

**JSON API**

| Endpoint | Description |
|---|---|
| `GET /api/ledger.json` | All transactions. Filters: `type` (IN/OUT), `user`, `voucher`, `start_date`, `end_date` (ISO-8601) |
| `GET /api/voucher/<code>.json` | Voucher details |
| `GET /api/qrcode/<code>` | Voucher QR code |
| `GET /api/verify-chain` | Ledger integrity and latest block height |
| `POST /api/disburse` | Disburse to a recipient (admin session). Body: `recipient_id`, `amount`, `zakat_type_id` |

</details>

## Security

- **Access control:** admin sessions for disbursement and minting, donor accounts for voting.
- **Contract:** non-transferable token, owner-only minting and burning, restricted transfers.
- **Data integrity:** each ledger entry is linked to the previous one by hash, and the chain can be verified.
- **Privacy (design):** recipient data anonymised, with sensitive information kept off-chain.

This is a hackathon prototype. Credentials and keys in the code are for demonstration only.

## Project structure

```text
ZakatDAO/
├── app.py                 # Flask app: routes, donations, vouchers, ledger, DAO
├── ai_disbursement.py     # Recipient priority scoring and allocation
├── dao_voting.py          # Proposals, weighted voting, allocation policies
├── ledger_utils.py        # Hash-linked ledger writer
├── tng_integration.py     # Simulated Touch 'n Go wallet and voucher usage
├── config.py              # Zakat types
├── utils/rewards.py       # ZGT reward rules
├── contracts/             # ZakatGovernanceToken.sol
├── scripts/deploy.js      # Hardhat deploy and verify
├── hardhat.config.js
├── data/                  # Sample ledger, recipients, proposals and tokens
├── templates/, static/    # Jinja2 pages, CSS, JS and images
├── Documentations/        # Pitch deck and solution overview
└── TROUBLESHOOTING.md
```

## Credits

Designed and built by **Jien Weng Lai** as a solo project for the Universiti Malaya Hackathon 2025.

Questions or issues: open an issue on this repository or email <laijienweng@gmail.com>.

## Licence

This repository has no licence file yet, so all rights are reserved by default. The Solidity contract carries an `SPDX-License-Identifier: MIT` header.
