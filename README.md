# 🐛 Cocoon Protocol 🦋

**DAO tooling that turns community engagement into sustainable income.**

> Built at the [Activate x Wormhole Hackathon](https://twitter.com/activate_build) in Miami.

Cocoon Protocol connects DAOs with value-aligned sponsors, enabling active community members to earn rewards through events, bounties, job opportunities, and scholarships — while the DAO treasury grows on autopilot via staking and liquidity pools.

---

## How It Works

1. **DAOs create a Cocoon** — a gated community space whitelisted by NFT or token ownership.
2. **Sponsors create campaigns** — events, bounties, jobs, or scholarships targeting specific communities.
3. **Members participate and earn $COCO tokens** — gamifying engagement and increasing their share of the income pool.
4. **100% of treasury is staked or added to AMMs** — interest is distributed as DAO Basic Income (DBI) to members on a regular basis.
5. **Communities set their own split** — choose how much DBI flows to members vs. back to treasury for compounding growth.

Social-impact DAOs ([@_herdao](https://twitter.com/_herdao), [@wbw3](https://twitter.com/wbw3), [@minorityprogram](https://twitter.com/minorityprogram), [@BlackLeadersDAO](https://twitter.com/BlackLeadersDAO)) use Cocoon Protocol **free, forever**.

---

## $COCO Token

An ERC-20 token deployed on the CELO network with a total supply of **100 trillion**.

- Rewards active contributors in each Cocoon
- Acts as points toward limited-edition NFT badges
- More tokens = larger share of the DBI pool
- Built on CELO for carbon-neutral, 5-second finality transactions

| Resource | Link |
|---|---|
| $COCO Token | [Alfajores Blockscout](https://alfajores-blockscout.celo-testnet.org/token/0xB9D2a1EaD58Ae83A186aDdF61BE96f55F1632c99/token-transfers) |
| Mint Transaction | [View on Blockscout](https://alfajores-blockscout.celo-testnet.org/tx/0xa910c278018757bfe2be05156127c4695b8b2bda13c8f8712538624723cae5e3/token-transfers) |

---

## NFT Membership Badges

Proof-of-membership NFTs are minted on NEAR Protocol and stored on Storj's decentralized IPFS-pinned storage — distributed across thousands of nodes worldwide rather than in centralized cloud providers like AWS or GCP.

| Resource | Link |
|---|---|
| NFT Badge (Paras Testnet) | [View on Paras](https://testnet.paras.id/token/paras-token-v2.testnet::1405/1405:1) |
| NFT Image (Storj IPFS) | [QmbuyCS7...](https://demo.storj-ipfs.com/ipfs/QmbuyCS7AACDKepon9v76xqK48nFfvVLLwU39eM1miMYVg) |
| NFT Metadata (Storj IPFS) | [QmcgjW87...](https://demo.storj-ipfs.com/ipfs/QmcgjW87uThVxnfgBrvHBK5TpPgdYcN9skL1eozXUgAMSy) |

---

## Tech Stack

### Frontend
- [Next.js](https://nextjs.org/) 12 — React 17, TypeScript
- [Material UI](https://mui.com/) v5
- Progressive Web App (PWA) via `next-pwa`
- Apollo Client + GraphQL
- Redux Toolkit for global state

### Smart Contracts
- [Hardhat](https://hardhat.org/) with `hardhat-deploy`
- Solidity ^0.8
- TypeChain for type-safe contract interactions
- Deployed to CELO Mainnet and Alfajores Testnet

### Integrations

| Integration | Purpose |
|---|---|
| **CELO** | ERC-20 $COCO token; carbon-neutral chain with 5s finality |
| **NEAR Protocol** | NFT membership badge minting; governance (coming soon) |
| **Storj + IPFS** | Decentralized NFT image & metadata storage |
| **Transak** | Fiat-to-crypto on-ramp (USD → NEAR/CELO) for non-crypto users |
| **Coinbase Wallet** | Recommended first wallet for new crypto users |
| **WalletConnect** | Mobile wallet support |
| **Skynet** | Decentralized static site hosting |


---

## Partner Communities (MVP Cocoons)

| Community | Active Members | Focus |
|---|---|---|
| [Esquina De La Abuela](https://esquinadeabuela.com/) | 209 | Miami IRL community |
| [BluntDAO](https://www.bluntdao.com/) | 140 | Cannabis culture |
| [ArchiDAO](https://www.archidao.io/) | 322 | Metaverse & infrastructure |
| [Developer DAO](https://www.developerdao.com/) | 9,486 | Web3 developers |

---

## Prerequisites

- Node v12 ([NVM](https://github.com/nvm-sh/nvm) recommended — see `.nvmrc`)
- Yarn
- Git

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/cocoonprotocol/dapp
cd dapp
```

### 2. Install dependencies

```bash
yarn
```

### 3. Configure environment variables

Copy the example env file in the hardhat package and add your private key:

```bash
cp packages/hardhat/.envexample packages/hardhat/.env
```

```
PRIVATE_KEY=your_wallet_private_key
```

### 4. Start the frontend

```bash
yarn react-app:dev
```

The app will be available at `http://localhost:3000`.

---

## Smart Contract Commands

```bash
# Run contract tests
yarn hardhat:test

# Deploy contracts (defaults to Alfajores testnet)
yarn hardhat:deploy

# Watch for changes and redeploy automatically
yarn hardhat:watch

# Start a local devchain
yarn hardhat:devchain

# Generate TypeChain types after modifying contracts
yarn contract-types
```

### Hardhat Tasks

```bash
# List all accounts
yarn hardhat:accounts

# Generate a new wallet
cd packages/hardhat && npx hardhat create-account

# Print address from PRIVATE_KEY in .env
cd packages/hardhat && npx hardhat print-account
```

### Supported Networks

| Network | Chain ID | RPC |
|---|---|---|
| Alfajores (testnet) | 44787 | `https://alfajores-forno.celo-testnet.org` |
| CELO Mainnet | 42220 | `https://forno.celo.org` |
| Localhost | — | `http://127.0.0.1:8545` |

---

## Build for Production

```bash
yarn build-ui
```

Generates TypeChain contract types, then produces a static Next.js build.

---

## Deployment

A `netlify.toml` is included for [Netlify](https://www.netlify.com/) deployments.

The project also explored [Skynet](https://siasky.net/) for fully decentralized hosting:

> **Skynet:** `https://2003n0sf8l9g640iup2abntct6sm9knug0ho3cjla43umia4f0arbl8.siasky.net/`
>
> Note: Due to known Next.js routing incompatibilities with Skynet, only the landing page deployed successfully. Full routing support requires a Skynet-compatible framework.

---

## Awards

| Award | Event |
|---|---|
| 🏆 Infrastructure Prize | [@activate_build](https://twitter.com/activate_build) |
| 🥇 1st Place — [@CoinbaseWallet](https://twitter.com/CoinbaseWallet) Bounty | #ActivatexWormhole Hackathon, Miami |
| 🏆 Universal Basic Income Prize | [@CeloOrg](https://twitter.com/CeloOrg) |

---

## Learn More

| Resource | Link |
|---|---|
| Mission Statement | [Medium](https://medium.com/@cocoonprotocol/hey-there-we-are-cocoon-protocol-d1899902be6c) |
| Problem Statement | [Medium](https://medium.com/@cocoonprotocol/cocoon-what-9c1eddd72444) |
| About Us | [Medium](https://medium.com/@cocoonprotocol/we-are-a-dao-tooling-platform-to-generate-sustainable-income-for-daos-using-their-most-valued-53cc51930f7b) |
| DeFi: Staking & Liquidity Pools | [Medium](https://medium.com/@cocoonprotocol/staking-on-our-platform-6d3841bdaaf7) |
| Twitter | [@CocoonProtocol](https://twitter.com/CocoonProtocol) |
| Telegram | [Join community](https://t.me/+p4j2f6AH9n4zYmEx) |
| Linktree | [linktr.ee/cocoonprotocol](https://linktr.ee/cocoonprotocol) |
| GitHub | [cocoonprotocol/dapp](https://github.com/cocoonprotocol/dapp) |

---

## License

[MIT](LICENSE)

> Built on [celo-progressive-dapp-starter](https://github.com/celo-org/celo-progressive-dapp-starter).
