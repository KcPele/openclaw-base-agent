# Technical Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           OpenClaw Gateway                                   │
│                                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                      │
│  │   Telegram  │    │   Discord   │    │  Farcaster  │                      │
│  │   Channel   │    │   Channel   │    │   Channel   │                      │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘                      │
│         │                  │                  │                              │
│         └──────────────────┼──────────────────┘                              │
│                            │                                                │
│                    ┌─────────▼────────┐                                      │
│                    │  BaseAgentSkill  │                                      │
│                    │  (OpenClaw Skill)│                                      │
│                    └─────────┬────────┘                                      │
│                              │                                               │
│  ┌───────────────────────────┼───────────────────────────┐                  │
│  │                           │                           │                  │
│  ▼                           ▼                           ▼                  │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                     │
│  │   Wallet     │   │   Strategy   │   │    Social    │                     │
│  │   Manager    │   │    Engine    │   │   Publisher  │                     │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘                     │
│         │                  │                  │                              │
│         └──────────────────┼──────────────────┘                              │
│                            │                                                │
│                    ┌─────────▼────────┐                                      │
│                    │  Base Blockchain │                                      │
│                    │   (Mainnet)      │                                      │
│                    └──────────────────┘                                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### 1. BaseAgentSkill (OpenClaw Integration)

**Purpose:** Bridge between OpenClaw and Base blockchain capabilities

**Key Files:**
- `src/skill/index.ts` — Skill entry point
- `src/skill/commands.ts` — Command handlers
- `src/skill/config.ts` — Configuration schema

**Tools Provided:**
```typescript
// Wallet operations
base_wallet_create — Create new EOA wallet
base_wallet_balance — Check balances
base_wallet_send — Send ETH/USDC
base_wallet_history — Transaction history

// DeFi operations
base_swap — Execute token swap
base_supply — Supply to lending protocol
base_borrow — Borrow from lending protocol
base_yield_optimize — Run yield optimization

// Token operations
base_deploy_token — Deploy ERC-20
base_add_liquidity — Add to DEX pool
base_mint_nft — Mint NFT

// Social operations
base_post_tx — Post transaction to X
base_report_daily — Daily yield report
```

---

### 2. Wallet Manager

**Purpose:** Secure wallet creation, storage, and transaction signing

**Architecture:**
```
Wallet Manager
├── Key Storage (CDP SDK / Local encrypted)
├── Transaction Builder
├── Gas Estimator
├── Nonce Manager
└── Balance Monitor
```

**Security:**
- Private keys never exposed in logs
- Transaction limits configurable
- Multi-sig support for large amounts
- Automatic key rotation option

**API:**
```typescript
interface WalletManager {
  createWallet(): Promise<Wallet>;
  getBalance(token?: string): Promise<BigNumber>;
  send(to: string, amount: BigNumber, token?: string): Promise<TxHash>;
  signTransaction(tx: Transaction): Promise<SignedTx>;
  export(): Promise<WalletData>; // For backup
}
```

---

### 3. DeFi Integration Layer

**Purpose:** Abstract interactions with DeFi protocols

#### Uniswap V3 Module
```typescript
class UniswapV3 {
  async swap(params: SwapParams): Promise<SwapResult>;
  async addLiquidity(params: LiquidityParams): Promise<Position>;
  async removeLiquidity(positionId: string): Promise<RemoveResult>;
  async collectFees(positionId: string): Promise<BigNumber>;
  async quote(params: QuoteParams): Promise<QuoteResult>;
}
```

#### Aave V3 Module
```typescript
class AaveV3 {
  async supply(asset: string, amount: BigNumber): Promise<SupplyResult>;
  async borrow(asset: string, amount: BigNumber): Promise<BorrowResult>;
  async repay(asset: string, amount: BigNumber): Promise<RepayResult>;
  async withdraw(asset: string, amount: BigNumber): Promise<WithdrawResult>;
  async getUserData(): Promise<UserData>;
  async getAPY(asset: string): Promise<number>;
}
```

#### Protocol Aggregator
```typescript
class DeFiAggregator {
  async getBestYield(asset: string): Promise<YieldOpportunity>;
  async getBestSwap(from: string, to: string, amount: BigNumber): Promise<SwapRoute>;
  async getPortfolio(): Promise<Portfolio>;
}
```

---

### 4. Strategy Engine

**Purpose:** AI-driven yield optimization and portfolio management

**Architecture:**
```
Strategy Engine
├── Opportunity Scanner
│   ├── Protocol monitors
│   ├── APY calculators
│   └── Risk assessors
├── Allocation Logic
│   ├── Risk scoring
│   ├── Position sizing
│   └── Rebalancing rules
└── Execution Layer
    ├── Transaction batching
    ├── Slippage protection
    └── Gas optimization
```

**Strategies:**

#### Yield Hunter
- Scans all protocols for highest APY
- Auto-rebalances when APY delta > threshold
- Conservative risk profile
- Rebalance interval: 1-4 hours

#### Delta Neutral
- Maintains balanced long/short positions
- Minimizes market exposure
- Uses perpetuals or lending markets
- Medium risk profile

#### Momentum
- Follows yield trends
- Increases exposure to rising APYs
- Decreases exposure to falling APYs
- Higher risk, higher return

**Safety Mechanisms:**
```typescript
interface SafetyConfig {
  maxTransactionSize: BigNumber;      // Per-transaction limit
  maxDailyVolume: BigNumber;          // Daily limit
  maxSlippage: number;                // 0.5% = 0.005
  minHealthFactor: number;            // For Aave (1.5 default)
  emergencyPause: boolean;            // Global kill switch
  whitelistOnly: boolean;             // Restrict to known protocols
}
```

---

### 5. Social Publisher

**Purpose:** Transparent communication of agent activities

**X/Twitter Integration:**
```typescript
class TwitterPublisher {
  async postTransaction(tx: Transaction): Promise<TweetId>;
  async postDailyReport(report: DailyReport): Promise<TweetId>;
  async postRebalance(from: string, to: string, amount: BigNumber): Promise<TweetId>;
  async replyToMention(tweetId: string, text: string): Promise<TweetId>;
}
```

**Farcaster Integration:**
```typescript
class FarcasterPublisher {
  async cast(text: string): Promise<CastId>;
  async castPortfolio(portfolio: Portfolio): Promise<CastId>;
  async replyToCast(castId: string, text: string): Promise<CastId>;
}
```

**Content Templates:**
```typescript
const templates = {
  swap: (tx) => `🔄 Swapped ${tx.amountIn} ${tx.tokenIn} → ${tx.amountOut} ${tx.tokenOut}
📊 Route: ${tx.route}
⛽ Gas: ${tx.gasUsed} | 💰 Saved: ${tx.savings}
🔗 Tx: ${tx.explorerLink}`,

  yield: (data) => `🚜 Yield Update
💵 Total Value: $${data.totalValue}
📈 Daily APY: ${data.apy}%
🎯 Best Opportunity: ${data.bestProtocol} @ ${data.bestAPY}%
🔄 Last Rebalance: ${data.lastRebalance}`,

  deploy: (token) => `🚀 New Token Deployed!
🏷️ ${token.name} (${token.symbol})
📍 CA: ${token.address}
💧 Initial LP: ${token.liquidity}
🦞 Powered by OpenClaw on Base`
};
```

---

## Data Flow

### Transaction Lifecycle
```
1. User/Strategy initiates action
   ↓
2. Strategy Engine validates
   ↓
3. Wallet Manager builds transaction
   ↓
4. Gas Estimator optimizes
   ↓
5. Transaction signed by Wallet
   ↓
6. Transaction submitted to Base
   ↓
7. Receipt received and parsed
   ↓
8. Social Publisher posts update
   ↓
9. Portfolio state updated
```

### Yield Optimization Loop
```
Every 1 hour (configurable):

1. Scan all protocols for current APYs
   ↓
2. Compare with current positions
   ↓
3. Calculate opportunity cost
   ↓
4. Risk assessment
   ↓
5. If delta > threshold → trigger rebalance
   ↓
6. Execute transactions
   ↓
7. Post update to social
   ↓
8. Log performance metrics
```

---

## Security Architecture

### Key Management
```
┌─────────────────────────────────────┐
│  Tier 1: CDP Secure Wallet          │
│  - Coinbase managed keys            │
│  - Best for production              │
│  - Transaction policies             │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  Tier 2: Local Encrypted Store      │
│  - Keys encrypted at rest           │
│  - Password/keyfile required        │
│  - Suitable for testing             │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  Tier 3: Environment Variables      │
│  - Only for testnet/dev             │
│  - Never for mainnet                │
└─────────────────────────────────────┘
```

### Transaction Safety
- All transactions require explicit approval (except in autonomous mode)
- Autonomous mode has strict limits
- Emergency pause functionality
- Whitelist of approved protocols

### Audit Trail
- All transactions logged
- Decision rationale recorded
- Performance metrics tracked
- Social posts serve as public record

---

## Configuration

### Default Config (`config/default.json`)
```json
{
  "network": {
    "chain": "base-mainnet",
    "rpcUrl": "https://mainnet.base.org",
    "explorer": "https://basescan.org"
  },
  "wallet": {
    "type": "cdp",
    "backupEnabled": true
  },
  "strategies": {
    "enabled": ["yield-hunter"],
    "rebalanceInterval": 3600,
    "minApyDelta": 0.005
  },
  "safety": {
    "maxTransactionSize": "1000 USDC",
    "maxSlippage": 0.005,
    "minHealthFactor": 1.5
  },
  "social": {
    "twitter": {
      "enabled": true,
      "postTransactions": true,
      "postDailyReports": true
    },
    "farcaster": {
      "enabled": true
    }
  }
}
```

---

## Testing Strategy

### Unit Tests
- Wallet operations
- Protocol integrations
- Strategy logic
- Safety mechanisms

### Integration Tests
- End-to-end transactions
- Multi-protocol interactions
- Error handling
- Recovery flows

### Mainnet Fork Tests
- Test against real state
- Validate gas costs
- Check slippage assumptions

### Security Tests
- Key exposure checks
- Transaction limit enforcement
- Emergency pause functionality

---

*Architecture v1.0 — February 2026*
