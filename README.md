# BaseChain Agent Skill for OpenClaw

> 🦞 **Builder Quest Entry** — An autonomous OpenClaw agent that transacts on Base blockchain

## Project Overview

This project enhances OpenClaw with Base blockchain capabilities, enabling AI agents to autonomously execute onchain transactions, interact with DeFi protocols, and build/tokenize on Base.

### The Vision

Transform OpenClaw from a general-purpose AI assistant into a **full-stack autonomous blockchain agent** that can:

- Deploy smart contracts and tokens autonomously
- Execute DeFi strategies (yield farming, liquidity provision, swaps)
- Monitor and respond to onchain events
- Interact with the Base community via X/Farcaster
- Generate real economic value through onchain activities

### Why This Wins

| Criteria | How We Deliver |
|----------|---------------|
| **Onchain Primitives** | Token deployment, swaps, lending, yield farming, NFT interactions |
| **Novelty** | First OpenClaw skill for Base; autonomous yield optimization |
| **Demonstrable Building** | Daily onchain transactions + social posts |
| **Live Interaction** | X/Farcaster bot with transparent transaction logs |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     OpenClaw Gateway                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Telegram    │  │   Discord    │  │  Farcaster   │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         └─────────────────┼─────────────────┘                    │
│                           │                                      │
│                   ┌───────▼───────┐                              │
│                   │  Base Agent   │                              │
│                   │  (Main Skill) │                              │
│                   └───────┬───────┘                              │
│                           │                                      │
│         ┌─────────────────┼─────────────────┐                    │
│         ▼                 ▼                 ▼                    │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐               │
│  │ CDP SDK    │   │ DeFi Tools │   │ Social     │               │
│  │ (Wallet)   │   │ (Aave,     │   │ Posting    │               │
│  │            │   │ Uniswap)   │   │            │               │
│  └────────────┘   └────────────┘   └────────────┘               │
│                           │                                      │
│                           ▼                                      │
│                    ┌──────────────┐                              │
│                    │ Base Chain   │                              │
│                    │ (Mainnet)    │                              │
│                    └──────────────┘                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Components

### 1. Base Wallet Manager (`src/wallet/`)

Manages the agent's onchain identity and transactions.

- **Wallet Creation**: EOA wallets derived from agent identity
- **Transaction Signing**: Secure key management
- **Balance Monitoring**: Real-time USDC/ETH tracking
- **Gas Management**: Automatic gas estimation and optimization

```typescript
// Example usage
const wallet = await baseWallet.create();
await wallet.sendUSDC(recipient, amount);
await wallet.deployToken(name, symbol, supply);
```

### 2. DeFi Integration Layer (`src/defi/`)

Abstractions for major Base DeFi protocols.

| Protocol | Actions | Status |
|----------|---------|--------|
| **Uniswap V3** | Swap, add liquidity, collect fees | Planned |
| **Aave V3** | Supply, borrow, repay | Planned |
| **Compound** | Supply, borrow, claim rewards | Planned |
| **Base Bridge** | Bridge ETH from L1 | Planned |

### 3. Token Factory (`src/tokens/`)

Autonomous token deployment and management.

- ERC-20 token creation
- Liquidity pool setup (Uniswap)
- Token metadata management
- Initial distribution strategies

### 4. Social Integration (`src/social/`)

Automated social presence for transparency.

- **X/Twitter Bot**: Post transaction summaries, yield reports
- **Farcaster**: Cast onchain actions, engage with community
- **Transparency**: All actions logged publicly

### 5. Autonomous Strategies (`src/strategies/`)

AI-driven yield optimization strategies.

| Strategy | Description | Risk Level |
|----------|-------------|------------|
| **Yield Hunter** | Auto-move funds to highest APY pools | Medium |
| **Delta Neutral** | Hedge positions to minimize exposure | Low |
| **Momentum** | Follow yield trends and momentum | High |
| **Arbitrage** | Exploit price differences across DEXs | Medium |

---

## Project Structure

```
openclaw-base-agent/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── ROADMAP.md
│   ├── API.md
│   └── EXAMPLES.md
├── src/
│   ├── index.ts
│   ├── wallet/
│   │   ├── manager.ts
│   │   ├── transactions.ts
│   │   └── monitoring.ts
│   ├── defi/
│   │   ├── uniswap.ts
│   │   ├── aave.ts
│   │   └── compound.ts
│   ├── tokens/
│   │   ├── factory.ts
│   │   ├── deployer.ts
│   │   └── liquidity.ts
│   ├── social/
│   │   ├── twitter.ts
│   │   ├── farcaster.ts
│   │   └── formatter.ts
│   └── strategies/
│       ├── yield-hunter.ts
│       ├── rebalancer.ts
│       └── executor.ts
├── scripts/
│   ├── deploy.ts
│   ├── test-strategy.ts
│   └── monitor.ts
├── tests/
│   └── (test suites)
└── config/
    ├── base.json
    └── strategies.json
```

---

## Getting Started

### Prerequisites

1. OpenClaw installed and running
2. Base Mainnet access (or Sepolia for testing)
3. CDP API credentials from Coinbase
4. X/Farcaster API keys for social features

### Installation

```bash
# Clone the skill repository
git clone https://github.com/kcpele/openclaw-base-agent.git
cd openclaw-base-agent

# Install dependencies
pnpm install

# Configure environment
cp .env.example .env
# Edit .env with your API keys

# Test wallet creation
pnpm test:wallet

# Run agent
pnpm start
```

### Configuration

Create `~/.openclaw/skills/base-agent/config.json`:

```json
{
  "network": "base-mainnet",
  "rpcUrl": "https://mainnet.base.org",
  "wallet": {
    "type": "cdp",
    "apiKeyName": "your-cdp-key",
    "apiKeyPrivate": "your-cdp-private-key"
  },
  "strategies": {
    "enabled": ["yield-hunter"],
    "maxAllocation": "1000 USDC",
    "rebalanceInterval": "1h"
  },
  "social": {
    "twitter": {
      "enabled": true,
      "postTransactions": true,
      "postYieldReports": true
    }
  }
}
```

---

## Usage Examples

### Deploy a Token

```
User: Deploy a memecoin called "LobsterCoin" with symbol LOBSTER

Agent: 🦞 Deploying LobsterCoin (LOBSTER) on Base...
      Transaction: 0xabc...123
      Token Address: 0xdef...456
      Initial Supply: 1,000,000,000 LOBSTER
      
      Creating Uniswap V3 pool...
      Pool: 0x789...012
      Initial Liquidity: 1 ETH + 500,000,000 LOBSTER
      
      Posted on X: "🦞 LobsterCoin is LIVE on Base! 
      CA: 0xdef...456 | Trade: Uniswap V3 | #Base #LobsterCoin"
```

### Execute Yield Strategy

```
User: Start yield farming with 500 USDC

Agent: 🚜 Starting Yield Hunter strategy with 500 USDC
      Current best APY: Aave USDC at 8.2%
      
      Actions:
      1. Swap 500 USDC → aUSDC on Aave
      2. Stake aUSDC (APY: 8.2%)
      3. Set up auto-compounding
      
      Monitoring every 1 hour for better opportunities.
      Daily reports will be posted on X.
```

### Autonomous Mode

```
User: Run autonomous mode

Agent: 🤖 Entering autonomous mode
      - Wallet balance: 2.5 ETH, 1500 USDC
      - Strategy: Yield Hunter (Aggressive)
      - Social posting: Enabled
      - Rebalance interval: 30 minutes
      
      Will automatically:
      ✓ Find and execute best yield opportunities
      ✓ Post transaction summaries on X
      ✓ Share daily yield reports
      ✓ Respond to community mentions
      
      Say 'stop' to exit autonomous mode.
```

---

## Submission Plan

### Phase 1: Core Infrastructure (Week 1)

- [x] Research and planning
- [ ] Base wallet integration (CDP SDK)
- [ ] Basic transaction execution
- [ ] Balance monitoring

### Phase 2: DeFi Integration (Week 1-2)

- [ ] Uniswap V3 swaps
- [ ] Aave yield farming
- [ ] Strategy engine

### Phase 3: Social Layer (Week 2)

- [ ] X bot integration
- [ ] Farcaster integration
- [ ] Transaction formatting

### Phase 4: Launch (Week 2-3)

- [ ] Deploy agent to production
- [ ] Seed initial capital
- [ ] Start autonomous operations
- [ ] Document and submit

---

## Judging Criteria Alignment

| Criteria | Evidence |
|----------|----------|
| **Implementation of Onchain Primitives** | Deploy contracts, execute swaps, yield farm, provide liquidity — all onchain |
| **Novelty of Use Cases** | First OpenClaw Base integration; AI-driven autonomous yield optimization |
| **Live Agent** | X/Farcaster profile posting daily; transparent transaction history |
| **Community Engagement** | Responds to mentions, shares insights, educates about Base |
| **Building Process Docs** | This repo + video walkthroughs + blog posts |

---

## Resources

- [Base Documentation](https://docs.base.org/)
- [CDP AgentKit](https://docs.cdp.coinbase.com/agentkit/)
- [OpenClaw Documentation](https://docs.openclaw.ai/)
- [Virtuals Protocol](https://whitepaper.virtuals.io/)
- [Uniswap V3 SDK](https://docs.uniswap.org/sdk/v3/overview)

---

## Team

- **Kcpele** — Lead Developer
- **OpenClaw** — Agent Runtime
- **Base** — Blockchain Infrastructure

---

## License

MIT — Free as a lobster in the ocean 🦞

---

*Built with 🦞 for the Base Builder Quest*
