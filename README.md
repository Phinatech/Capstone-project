# Sokoto Rainfall Cover

**Reputation-weighted oracle aggregation for blockchain-based weather index insurance: a case study of smallholder farmers in Sokoto State, Nigeria.**

BSc Software Engineering capstone project, African Leadership University, 2026. Author: Chinemerem Judith Ugbo. Supervisor: Dr Aaron A. Izang.

This repository holds the complete system: two Solidity smart contracts, a Node.js backend (REST API, oracle relayer, settlement keeper and notifier) and a React web application with portals for farmers, field agents and administrators, in English, Hausa and French.

| | |
|---|---|
| **Live application** | <https://sokoto-cover.pages.dev> |
| **Live API health check** | <https://sokoto-cover-api.onrender.com/health> (the free server sleeps when idle; the first request can take about a minute) |
| **WeatherIndexInsurance (Sepolia)** | [`0x8520A0697D018a380a91CB65096AB50F5B65D6D5`](https://sepolia.etherscan.io/address/0x8520A0697D018a380a91CB65096AB50F5B65D6D5) |
| **OracleAggregator (Sepolia)** | [`0x1b595A484A0a26eaC8764307c19bbfDaA2E4aDE1`](https://sepolia.etherscan.io/address/0x1b595A484A0a26eaC8764307c19bbfDaA2E4aDE1) |
| **Technical report** | [docs/technical-report.pdf](docs/technical-report.pdf) |

---

## Contents

1. [What this project is, and what it is not](#1-what-this-project-is-and-what-it-is-not)
2. [How it works](#2-how-it-works)
3. [Quick start: run everything on your own computer](#3-quick-start-run-everything-on-your-own-computer)
4. [Running the tests](#4-running-the-tests)
5. [Reproducing the research results](#5-reproducing-the-research-results)
6. [Running the app against the live Sepolia contracts](#6-running-the-app-against-the-live-sepolia-contracts)
7. [Deploying your own copy](#7-deploying-your-own-copy)
8. [Configuration reference](#8-configuration-reference)
9. [Repository structure](#9-repository-structure)
10. [Security and privacy](#10-security-and-privacy)
11. [Troubleshooting](#11-troubleshooting)
12. [Documentation](#12-documentation)
13. [Limitations](#13-limitations)
14. [Licence and data attribution](#14-licence-and-data-attribution)

---

## 1. What this project is, and what it is not

Index (parametric) insurance pays when a measured value, here the rainfall over a coverage window, falls below an agreed level, so no loss adjuster has to visit the farm. A smart contract can make that payment automatically, but it can only act on the rainfall figure an *oracle* gives it. If that one figure is late, wrong or manipulated, the contract pays wrongly or not at all.

This project is **research into making that payout trigger more reliable**. It asks whether combining several independent rainfall sources, weighted by how accurate each has been historically, gives better payout decisions than trusting one source or weighting all sources equally, and what that costs in delay and transaction fees.

- **What blockchain adds:** every rainfall reading, weight and payout decision is public and can be checked by anyone, and settlement needs no claim.
- **What it does not fix:** basis risk. The index is rainfall at one point for Sokoto, so a farm can suffer a dry spell the index does not see. Every combined design tested missed 45% to 50% of the rain gauge's dry dekads.
- **What it is not:** a commercial insurance product. It runs on the Sepolia test network, where ether has no value. A real deployment would need a licensed insurer to carry the risk, payouts in a stable currency or by mobile money, and field testing with farmers.

The research questions, method and results are in the final report submitted with this project.

## 2. How it works

```mermaid
flowchart LR
    subgraph Sources["Rainfall sources (free, public)"]
        C[CHIRPS v3.0<br/>satellite + station]
        N[NASA POWER<br/>reanalysis]
        M[Meteostat<br/>station]
    end
    subgraph Backend["Backend (Node.js on Render)"]
        R[Oracle relayer<br/>one key per source]
        K[Settlement keeper]
        A[REST API + cache]
    end
    subgraph Chain["Ethereum Sepolia"]
        AGG[OracleAggregator<br/>quorum, weights]
        INS[WeatherIndexInsurance<br/>policies, pool, payouts]
    end
    W[Web app<br/>Cloudflare Pages]
    C & N & M -->|daily rainfall| R
    R -->|submitReading| AGG
    K -->|finalizePeriod| AGG
    K -->|checkAndSettle| INS
    INS -->|reads finalised dekads| AGG
    W -->|/api and /auth| A
    W -->|buyPolicy via wallet| INS
    A -->|cached reads| INS & AGG
```

1. The **relayer** fetches each source's daily rainfall for the insured point. Once every day of a **dekad** (a ten-day period) is published, it submits that source's dekad total to `OracleAggregator`, signed with that source's own key. Readings above 500 mm are refused.
2. `OracleAggregator` finalises a dekad only when **at least two sources** have reported and either all have reported or one day has passed. The result is the **reputation-weighted average** of the readings received; each source's weight is frozen when the dekad's first reading arrives.
3. A farmer, or a field agent on the farmer's behalf, buys a policy for a **coverage window** (a run of dekads). The rainfall level is set for each window from 44 years of history, so it pays in about one year in ten. The payout is 0.01 test ETH per hectare (1 to 5 ha), and the premium is 17.5% of the payout. The contract reserves the payout when the policy is sold.
4. When every dekad in the window is final, the **keeper** calls `checkAndSettle`. If the window's rainfall is below the level, the payout is sent to the policy holder's wallet. Nobody files a claim.

All the design diagrams (architecture, the oracle data pipeline from each rainfall source to the contracts, the internal design of `OracleAggregator`, and the entity relationship, class, use case, sequence and flowchart diagrams) are in one editable draw.io file, [docs/figures/sokoto-rainfall-cover.drawio](docs/figures/sokoto-rainfall-cover.drawio). Open it at [app.diagrams.net](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FPhinatech%2FCapstone-project%2Fmain%2Fdocs%2Ffigures%2Fsokoto-rainfall-cover.drawio); each diagram is a tab along the bottom.

## 3. Quick start: run everything on your own computer

This runs the whole system on a private local blockchain. You need **no API keys, no MetaMask and no test ether**: the app signs transactions with Hardhat's built-in test accounts, each holding 10,000 test ETH. It takes about ten minutes.

### 3.1 Prerequisites

| Requirement | Version | Check with |
|---|---|---|
| Node.js | 22.13 or later (the repository's `.nvmrc` says 22) | `node --version` |
| npm | 10 or later (comes with Node.js) | `npm --version` |
| Git | any recent version | `git --version` |
| Browser | Chrome, Edge or Firefox | |

You also need about 1 GB of free disk space for dependencies and three free ports: **8545** (local chain), **3001** (backend) and **5173** (web app). Everything is installed from the repository root with **one** `npm ci`; never install inside a single package folder.

With [nvm](https://github.com/nvm-sh/nvm), `nvm install` in the repository folder installs the right Node.js version.

### 3.2 Install

```bash
git clone https://github.com/Phinatech/Capstone-project.git
cd Capstone-project
npm ci
```

`npm ci` installs the exact versions in `package-lock.json` for all three workspaces (`blockchain`, `backend`, `frontend`).

### 3.3 Start a local blockchain (terminal 1)

```bash
npm run chain
```

This starts a Hardhat node at `http://127.0.0.1:8545` with 20 funded test accounts. Leave it running. Stopping it wipes the chain (see [3.9](#39-starting-again)).

### 3.4 Deploy and seed the contracts (terminal 2)

```bash
npm run seed:local
```

This deploys both contracts and prepares them for use:

- registers three oracle sources (CHIRPS, NASA POWER and Meteostat) on test accounts 2, 3 and 4;
- funds the insurance pool with 10 test ETH;
- opens five coverage windows for the next rainy season;
- writes the contract addresses into `frontend/.env` and `backend/.env`, creating them from the `.env.example` files.

It finishes in about ten seconds and prints something like:

```
Deployed by 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
  OracleAggregator       0x5FbDB2315678afecb367f032d93F642f64180aa3
  WeatherIndexInsurance  0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512
Oracles: CHIRPS (account #2, weight 421), NASA_POWER (account #3, weight 268), Meteostat (account #4, weight 311)
Pool funded with 10.0 ETH
Coverage windows, 2027 season:
  #0 June establishment     2027061-2027063  sales close 2027-06-01
  ...
Wrote frontend/.env and backend/.env.
```

Period IDs read as `YYYYMMD`: `2027061` is 1 to 10 June 2027 (June, dekad 1).

### 3.5 Turn on the demonstration accounts

Open `backend/.env` in a text editor and set these four lines (they already exist; change their values):

```ini
AUTH_DEMO_ACCOUNTS=true
AUTH_DEMO_CODES=true
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=ChangeMe2026
```

- `AUTH_DEMO_ACCOUNTS=true` creates a demo field agent and four demo farmers.
- `AUTH_DEMO_CODES=true` shows email verification codes on screen, because no email service is configured locally.
- `ADMIN_EMAIL` and `ADMIN_PASSWORD` create the administrator. Any email and password work; this is your local admin login.

> **Watch out for `#`.** In a `.env` file an unquoted `#` starts a comment, so `ADMIN_PASSWORD=Admin#2026` is read as `Admin`. Put such values in single quotes: `ADMIN_PASSWORD='Admin#2026'`.

Both demo settings are for local use only. Never turn them on where real people sign in.

### 3.6 Start the backend (terminal 2)

```bash
npm run dev:backend
```

Within a few seconds you should see:

```
[api] listening on http://localhost:3001
[relayer] off; set RELAYER_ENABLED=true to submit readings and settle policies on-chain
[auth] operator account ready
[auth] 5 demo accounts available
```

### 3.7 Start the web app (terminal 3)

```bash
npm run dev:frontend
```

Open <http://localhost:5173>. The sidebar should say **Local chain**. The app forwards `/api` and `/auth` to the backend on port 3001, so the browser sees a single site and the session cookie works.

### 3.8 Sign in and try it

| Role | Email | Password | Signs with test account |
|---|---|---|---|
| Administrator | the `ADMIN_EMAIL` you set | the `ADMIN_PASSWORD` you set | #0 (the contract owner) |
| Farmer: Amina Bello (Wamakko) | `amina.bello@mail.ng` | `Farmer#2023` | #1 |
| Farmer: Musa Abubakar (Kware) | `musa.abubakar@mail.ng` | `Farmer#2023` | #5 |
| Farmer: Hauwa Garba (Bodinga) | `hauwa.garba@mail.ng` | `Farmer#2023` | #6 |
| Farmer: Sani Umar (Tambuwal) | `sani.umar@mail.ng` | `Farmer#2023` | #7 |
| Field agent: Fatima Abdullahi | `fatima.abdullahi@mail.ng` | `Agent#2023` | one of #8 to #19 |

Accounts you register yourself also sign with one of accounts #8 to #19; the verification code appears on screen.

Things to try:

1. **Buy cover as a farmer.** Sign in as Amina and open **Buy cover**. Choose a window and read its rainfall level, the years it would have paid, and the box "When does this cover pay?". Confirm the farm size and press **Pay premium & buy policy**. Locally there is no wallet prompt: the policy is created on-chain straight away and you land on its page.
2. **Sell cover as a field agent.** Sign in as Fatima and open **Buy cover**. Choose a farmer, check the farm size with them and record how they paid in naira. The backend checks the receipt against the policy on-chain before storing it, and refuses a second policy for the same farmer and window.
3. **Administer.** Sign in as the administrator to see the pool and reserved payouts, every policy, the oracle sources and their weights, the consensus simulator (corrupt one source and compare the aggregation designs) and the backtest against the rain gauge.
4. **Switch language.** Use the language button in the top bar to switch between English, Hausa and French.

The local windows belong to the next rainy season, so none of them settles yet. The full purchase-to-payout cycle is covered by the contract integration tests ([section 4](#4-running-the-tests)). On the live Sepolia deployment, five policies were paid out automatically between 29 October and 1 November 2026, with no claim filed; the payout transactions are visible on [Etherscan](https://sepolia.etherscan.io/address/0x8520A0697D018a380a91CB65096AB50F5B65D6D5).

#### Optional: watch the relayer and keeper work locally

In `backend/.env`, set:

```ini
RELAYER_ENABLED=true
RELAYER_START_DELAY_SECONDS=0
KEEPER_PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

The keeper key is Hardhat's public test account #0, and must never be used anywhere else. Restart the backend (Ctrl+C, then `npm run dev:backend`).

The relayer then fetches real rainfall for the last three finished dekads and submits each source's readings to your local chain, signed with that source's key. The keeper finalises a dekad once at least two sources have reported it and either all three have, or one day has passed since its first reading. Locally only two sources report (see below), so finalisation waits for that day, which on a local chain is a real day. The sources behave differently:

- **CHIRPS** publishes one file of about 13 MB per day, so the first run downloads roughly 400 MB. Depending on your connection this can take from several minutes to over half an hour, and nothing is submitted until it finishes, because CHIRPS is the first source in `ORACLE_SOURCES`. Values are remembered afterwards (in `backend/data/chirps-daily-cache.json`, or in Firestore when `FIREBASE_SERVICE_ACCOUNT` is set), so later runs, and restarts, are quick.
- **NASA POWER** answers in seconds.
- **Meteostat** without `METEOSTAT_API_KEY` replays a historical series that ends in 2024, so locally it reports nothing for current dekads. NASA POWER and CHIRPS supply the two readings the quorum needs.

Each submission is logged as `[relayer] submitted: source=… period=… rainfallMm=…`.

### 3.9 Starting again

- **The local chain was stopped or restarted.** Run `npm run seed:local` again, then restart the backend; its cache still holds the old chain's data. The contracts get the same addresses, because the deployer starts from a fresh chain each time.
- **Fresh accounts.** Stop the backend and delete `backend/data/users.json` and `backend/data/sessions.json`. These local files are recreated at the next start. Changing `ADMIN_PASSWORD` does **not** change an administrator account that already exists, so delete them after changing it too.

## 4. Running the tests

From the repository root:

```bash
npm test                    # every suite in every workspace
npm run test:blockchain     # contracts only
npm run test:backend        # backend only
npm run test:frontend       # frontend only
```

| Suite | Tests | Runner | Covers |
|---|---|---|---|
| Contracts: Solidity unit and fuzz tests | 56 | Hardhat 3 with forge-std | premium maths, reserve invariant (fuzzed), quorum, reporting window, frozen weights, reading bounds, settlement, audit regressions |
| Contracts: TypeScript integration tests | 13 | Hardhat 3 with Mocha and ethers | the full flow from readings to finalisation, purchase and automatic payout; the frontend's ABI matches the compiled contracts |
| Backend | 272 | Node test runner via `tsx` | sign-up, sign-in, sessions, roles, password reset, Google tokens, rate limits, stores, rainfall feeds, the CHIRPS reader and its cache, the backtest, receipt verification, who may see whose policy data, the RPC failover |
| Frontend | 46 | Vitest | policy evaluation, aggregation, rainfall levels, farm-size limits, network fees, wallet connection, refresh behaviour |
| **Total** | **387** | | |

None of these needs the local chain or the internet: the contract tests run on Hardhat's in-process network, and the backend tests start their own servers and fake RPC nodes.

Other checks:

```bash
cd blockchain && npx hardhat test --coverage   # contract tests with line coverage
npm run typecheck                              # TypeScript in every workspace
npm run build                                  # production builds
```

## 5. Reproducing the research results

The data the study used is committed in `backend/data/`, so the accuracy backtest reruns offline in a few seconds:

```bash
cd backend
npx tsx src/utils/backtest.ts
```

This regenerates [docs/backtest-results.md](docs/backtest-results.md) and `frontend/src/data/backtestResults.json`: each source's error against the Birni N'Konni rain gauge, the combined designs, bootstrap intervals and payout decisions. Rerunning it changes only the "Generated on" date.

To rebuild the 1981 to 2024 rainfall record behind each window's rainfall level from CHIRPS and NASA POWER (needs internet):

```bash
cd backend
HISTORY_POINT=sokoto npx tsx src/utils/fetch-backtest-data.ts
npx tsx src/utils/build-cover-history.ts     # writes frontend/src/data/rainfallHistory.json
```

The live latency, gas and settlement figures come from events on the deployed contracts, which anyone can inspect on [Sepolia Etherscan](https://sepolia.etherscan.io/address/0x1b595A484A0a26eaC8764307c19bbfDaA2E4aDE1) at the addresses above.

## 6. Running the app against the live Sepolia contracts

To run the code locally but read the real deployment instead of a local chain, put these in the two `.env` files (copy each `.env.example` to `.env` first if you skipped `seed:local`).

`frontend/.env`:

```ini
VITE_RPC_URL=https://ethereum-sepolia-rpc.publicnode.com
VITE_ORACLE_AGGREGATOR_ADDRESS=0x1b595A484A0a26eaC8764307c19bbfDaA2E4aDE1
VITE_WEATHER_INDEX_INSURANCE_ADDRESS=0x8520A0697D018a380a91CB65096AB50F5B65D6D5
```

`backend/.env`:

```ini
RPC_URL=https://ethereum-sepolia-rpc.publicnode.com
LOGS_RPC_URL=https://sepolia.gateway.tenderly.co
LOGS_BLOCK_RANGE=50000
DEPLOY_BLOCK=11828462
ORACLE_AGGREGATOR_ADDRESS=0x1b595A484A0a26eaC8764307c19bbfDaA2E4aDE1
WEATHER_INDEX_INSURANCE_ADDRESS=0x8520A0697D018a380a91CB65096AB50F5B65D6D5
RELAYER_ENABLED=false
```

Then start the backend and frontend as in [3.6](#36-start-the-backend-terminal-2) and [3.7](#37-start-the-web-app-terminal-3). The sidebar says **Sepolia testnet**.

- **Reading** needs nothing more.
- **Buying cover** needs the [MetaMask](https://metamask.io) browser extension on the Sepolia network, with a little test ETH from a public Sepolia faucet. The app opens MetaMask when you press Pay.
- **Keep `RELAYER_ENABLED=false`.** Only the registered oracle accounts can submit readings, and the live relayer already runs on Render.

The first page load reads the contracts' whole event history, so it can take a minute; later loads come from the backend's cache.

## 7. Deploying your own copy

The live system runs on free tiers: contracts on Sepolia, the backend on Render (defined in [render.yaml](render.yaml)) and the web app on Cloudflare Pages, which forwards `/api` and `/auth` to Render through [functions/_middleware.js](functions/_middleware.js) so the session cookie stays on one site. The full step-by-step guide, with every setting, is [docs/deployment.md](docs/deployment.md). In outline:

1. **Contracts.** Keep keys out of files by storing them in Hardhat's encrypted keystore:

   ```bash
   cd blockchain
   npx hardhat keystore set SEPOLIA_RPC_URL
   npx hardhat keystore set SEPOLIA_PRIVATE_KEY
   npx hardhat ignition deploy ignition/modules/DeployOracleInsurance.ts --network sepolia
   ```

   Put the two addresses and the deployment block in `backend/.env`. Then seed the deployment and switch it to the relayer's own oracle keys:

   ```bash
   npx hardhat run scripts/seed-sepolia.ts --network sepolia
   npm run go-live                # prints the plan
   GO_LIVE=yes npm run go-live    # applies it
   ```

2. **Backend.** On Render, create a Blueprint from the repository and fill in the secret values it asks for. The important ones:
   - the RPC URL, the oracle keys (`ORACLE_SOURCES`) and the keeper key;
   - the administrator login;
   - `FIREBASE_SERVICE_ACCOUNT`, so accounts survive redeploys;
   - `BREVO_API_KEY`, for email.
3. **Frontend.** On Cloudflare Pages:
   - build command: `npm run build --workspace frontend`;
   - output directory: `frontend/dist`;
   - set `API_URL` to the Render URL and the three `VITE_*` chain variables;
   - leave `VITE_API_URL` empty.
4. **Keep it awake.** Render's free plan sleeps after 15 idle minutes, and the relayer sleeps with it. An uptime monitor that requests `/health` every few minutes keeps it awake.

Run only **one** relayer per deployment. Two relayers using the same keeper key cause nonce conflicts.

## 8. Configuration reference

Every variable is documented in [backend/.env.example](backend/.env.example) and [frontend/.env.example](frontend/.env.example). `.env` files are ignored by Git; never commit one.

### Backend (`backend/.env`)

| Variable | Needed for | Meaning |
|---|---|---|
| `PORT` | always | API port (default 3001) |
| `RPC_URL` | always | Ethereum JSON-RPC endpoint (`http://localhost:8545` locally) |
| `ORACLE_AGGREGATOR_ADDRESS`, `WEATHER_INDEX_INSURANCE_ADDRESS` | always | contract addresses |
| `DEPLOY_BLOCK` | always | block the contracts were deployed in; event history is read from here (0 locally) |
| `LOGS_RPC_URL`, `LOGS_BLOCK_RANGE` | Sepolia | a node that keeps full event history, and how many blocks it serves per request |
| `RPC_FALLBACK_URLS`, `LOGS_RPC_FALLBACK_URLS` | optional | backup nodes tried when the main one fails (public Sepolia nodes by default; none locally) |
| `ADMIN_EMAIL`, `ADMIN_NAME`, `ADMIN_PASSWORD` | admin login | the administrator account, created at every start |
| `SEED_USERS` | optional | JSON array of farmer and agent accounts created at every start (wrap it in single quotes) |
| `AUTH_DEMO_ACCOUNTS`, `AUTH_DEMO_CODES` | local demos only | demo roster; verification codes shown on screen |
| `FIREBASE_SERVICE_ACCOUNT` | production | Firestore service-account JSON; empty stores data in local JSON files under `backend/data/` |
| `SESSION_COOKIE_NAME`, `SECURE_COOKIES` | always / HTTPS | session cookie name; `true` on any HTTPS deployment |
| `GOOGLE_CLIENT_ID` | Google sign-in | must match the frontend's client id |
| `TURNSTILE_SECRET_KEY` | optional | Cloudflare Turnstile bot check at sign-up |
| `MAIL_USER`, `MAIL_PASSWORD`, `BREVO_API_KEY` | email | Gmail SMTP locally, or Brevo's HTTPS API (needed on Render) |
| `RELAYER_ENABLED` | relayer | `true` to submit readings and settle policies |
| `ORACLE_SOURCES` | relayer | `CHIRPS:0xkey,NASA_POWER:0xkey,Meteostat:0xkey`, one signing key per source |
| `KEEPER_PRIVATE_KEY` | settlement | account that pays gas to finalise dekads and settle policies |
| `RELAYER_INTERVAL_MINUTES`, `RELAYER_LOOKBACK_DEKADS`, `RELAYER_START_DELAY_SECONDS` | relayer | schedule (60 min), how many past dekads to check (3), delay before the first run (180 s) |
| `RAINFALL_LATITUDE`, `RAINFALL_LONGITUDE` | relayer | index point (Sokoto, 13.05°N 5.23°E) |
| `METEOSTAT_API_KEY` | optional | live Meteostat data through RapidAPI; empty replays historical data |
| `SMS_PROVIDER`, `AFRICASTALKING_*`, `TERMINII_*`, `NOTIFY_SMS_TO`, `NOTIFY_API_KEY` | optional | SMS notifications |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `EXPLORER_URL` | optional | Telegram notifications and the block explorer they link to |

### Frontend (`frontend/.env`)

| Variable | Meaning |
|---|---|
| `VITE_RPC_URL` | JSON-RPC endpoint the app reads the chain from |
| `VITE_ORACLE_AGGREGATOR_ADDRESS`, `VITE_WEATHER_INDEX_INSURANCE_ADDRESS` | contract addresses; without them the app shows simulated data |
| `VITE_API_URL` | **leave empty**: the app calls `/api` and `/auth` on its own origin, which the dev server or the Pages Function forwards |
| `VITE_GOOGLE_CLIENT_ID` | optional; empty uses the pilot's client id |
| `VITE_TURNSTILE_SITE_KEY` | optional; empty uses Cloudflare's always-pass test key |

On Cloudflare Pages, also set `API_URL` (the Render URL, no trailing slash) for the proxy function.

## 9. Repository structure

```
blockchain/                 Hardhat 3 project
  contracts/                  OracleAggregator.sol, WeatherIndexInsurance.sol and their Solidity tests (*.t.sol)
  test/                       TypeScript integration tests
  ignition/modules/           deployment module
  scripts/                    seed-local, seed-sepolia, go-live, set-premium-rate, rotate-oracles
backend/                    Express + TypeScript service
  src/index.ts                starts the API, relayer, keeper, notifier and cache warmer
  src/routes/                 auth.ts (accounts and sessions), api.ts (chain data, agent receipts, SMS)
  src/middleware/             session and role checks
  src/relayer.ts              oracle relayer
  src/settlement.ts           settlement keeper
  src/notifier.ts             SMS and Telegram notifications
  src/utils/                  rainfall feeds (CHIRPS, NASA POWER, Meteostat), chain reads and RPC failover,
                              stores (users, sessions, codes, receipts), Firestore, backtest, mail, SMS
  src/*.test.ts               backend tests
  data/                       rainfall data used by the study and the backtest
frontend/                   React + Vite web app
  src/pages/                  farmer, agent and admin portals; sign-in and account pages
  src/components/             forms, policy views, oracle research tools
  src/contexts/               auth, chain and wallet, agent sales, language, exchange rate
  src/data/i18n/              English, Hausa and French text
functions/_middleware.js    Cloudflare Pages proxy for /api and /auth
docs/                       technical report, deployment guide, audits, backtest, diagrams, screenshots
render.yaml                 Render service definition
```

## 10. Security and privacy

- **Secrets.** Private keys, API keys and passwords live only in `.env` files (ignored by Git) or the hosting service's settings; the Sepolia deployer key is kept in Hardhat's encrypted keystore. The keys printed in this README and in `seed-local.ts` are Hardhat's public test keys, for a local chain only.
- **Accounts.** Passwords are hashed with scrypt. Sessions are random 256-bit ids in an `HttpOnly`, `SameSite=Lax` cookie, checked on the server, and revoked on sign-out and password change. Roles come from the server, never from the browser. Sign-in, sign-up and password reset are rate-limited.
- **Farmers' data and field agents.** When an agent sells cover, the receipt naming the farmer, their LGA and crop is stored only on the server, never on-chain. The policy list returns those details only to:
  - the administrator;
  - the agent who made the sale;
  - the farmer covered.

  Other agents learn only that the farmer already holds cover for that window. Contact details in the directory are visible to the administrator alone. Each receipt is checked against the on-chain policy, its commission is calculated on the server, and an agent cannot overwrite another agent's receipt.
- **Audits.** [docs/security-audit.md](docs/security-audit.md) (contracts and dependencies) and [docs/frontend-audit.md](docs/frontend-audit.md) list the findings and their status. The open items include the contract owner's control over windows, oracles and weights (H-1), which a multisignature wallet would reduce.

## 11. Troubleshooting

| Symptom | Fix |
|---|---|
| `npm ci` fails with `Cannot read properties of null (reading 'edgesOut')` | A bug in some npm 10 versions. Run `npx npm@11 ci` instead. |
| `npm run seed:local` fails with `ECONNREFUSED 127.0.0.1:8545` | The local chain isn't running. Start `npm run chain` in another terminal first. |
| `EADDRINUSE` when starting a server | Something else uses port 8545, 3001 or 5173. Stop it, or change `PORT` in `backend/.env`. |
| The administrator cannot sign in | Check `ADMIN_PASSWORD` for an unquoted `#` (see [3.5](#35-turn-on-the-demonstration-accounts)). If you changed the password after the first start, delete `backend/data/users.json` and restart. |
| The sidebar says **Simulated data** | `frontend/.env` lacks the `VITE_*` chain values. Rerun `npm run seed:local`, then restart `npm run dev:frontend` (Vite reads `.env` only at start). |
| The app keeps "Connecting to the chain", or shows old data | The local chain stopped or was restarted. See [3.9](#39-starting-again). |
| No verification email arrives locally | No mail service is configured. With `AUTH_DEMO_CODES=true` the code is shown on screen; otherwise the backend terminal prints it. |
| Google sign-in fails locally | Google accepts sign-ins only from origins registered for the client. Use email sign-in locally. |
| MetaMask reports `nonce too high` after a local chain restart | Only if you connected MetaMask to the local chain. In MetaMask, Settings, Advanced, clear the account's activity. |
| The live site is slow on the first request | The free Render server was asleep and is starting; wait about a minute. |
| Backend logs `429 Too Many Requests` from a Sepolia node | Free public nodes rate-limit. The backend waits and retries, and moves to backup nodes; the warning clears on the next round. |

## 12. Documentation

| Document | Contents |
|---|---|
| [docs/technical-report.pdf](docs/technical-report.pdf) | Five-page technical report: scope, functionality, testing, code quality |
| [docs/deployment.md](docs/deployment.md) | Full production deployment guide (Render, Cloudflare Pages, Sepolia) |
| [docs/security-audit.md](docs/security-audit.md) | Contract and dependency audit, findings and fixes |
| [docs/frontend-audit.md](docs/frontend-audit.md) | Frontend and authentication audit |
| [docs/backtest-results.md](docs/backtest-results.md) | Accuracy of each source and design against the rain gauge |
| [docs/debugging-journal.md](docs/debugging-journal.md) | Production bugs, how they were found and fixed |
| [docs/figures/](docs/figures/) | All design diagrams (draw.io), plus Mermaid sources |
| [docs/licenses.md](docs/licenses.md) | Licences of the third-party npm packages |
| [blockchain/README.md](blockchain/README.md) | Contract design and the policy lifecycle in detail |

## 13. Limitations

- **Rainfall only, at one point.** Pests, disease, seed quality, fertiliser use, flooding and heat are not covered, and rainfall is measured at a single coordinate for Sokoto, not on each farm.
- **Basis risk is substantial.** Against the rain gauge, every combined design missed 45% to 50% of the dry dekads.
- **Testnet economics.** Sepolia shows neither real fees, congestion nor the incentive to attack a contract that holds real value. Payouts are fixed in ETH, whose price moves; a real product should pay in a stable currency or by mobile money, on a low-fee network.
- **Rules outside the contract.** The window's rainfall level, the payout per hectare and one policy per farmer per window are enforced by the app and the server, not yet by the contract. In an agent sale the payout reaches the agent's wallet, and the agent owes the farmer.
- **Small user test.** The usability test had six participants, mostly students, with one farmer. It cannot speak for farmers in Sokoto; that needs testing with farmers and agents there, in Hausa.

## 14. Licence and data attribution

The project's code and the two deployable contracts are MIT licensed; see [LICENSE](LICENSE). The licences of every third-party npm package are listed in [docs/licenses.md](docs/licenses.md).

The rainfall data comes from:

- CHIRPS (Climate Hazards Center, UC Santa Barbara);
- NASA POWER (NASA Langley Research Center);
- Meteostat;
- NOAA's Global Historical Climatology Network (GHCN-Daily, CC0).

Credit these providers when you reuse their data, under each provider's own terms.
