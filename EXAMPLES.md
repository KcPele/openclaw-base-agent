# Usage Examples

## Quick Start

### 1. Install the Skill

```bash
# In your OpenClaw workspace
openclaw skills add base-agent

# Or clone directly
git clone https://github.com/kcpele/openclaw-base-agent.git
```

### 2. Configure

```bash
# Copy example config
cp config/example.json config/base-agent.json

# Edit with your credentials
nano config/base-agent.json
```

### 3. Initialize Wallet

```
User: /base init

Agent: 🦞 Base Agent initialized!
      
      Wallet Address: 0x742d...1234
      Network: Base Mainnet
      Balance: 0 ETH, 0 USDC
      
      Fund your wallet to start:
      - Send ETH for gas: 0x742d...1234
      - Send USDC for operations: 0x742d...1234
      
      Run /base status to check balance.
```

---

## Wallet Operations

### Check Balance

```
User: /base balance

Agent: 💰 Wallet Balance
      
      ETH: 1.25 ($3,125)
      USDC: 500.00 ($500)
      
      Total Value: $3,625
      
      📍 0x742d...1234
```

### Send Tokens

```
User: Send 100 USDC to 0x1234...5678

Agent: 💸 Transaction Initiated
      
      From: 0x742d...1234
      To: 0x1234...5678
      Amount: 100 USDC
      
      Estimated Gas: 0.0001 ETH ($0.25)
      
      Confirm? (yes/no)

User: yes

Agent: ✅ Transaction Sent!
      
      Tx Hash: 0xabc...def
      Status: Pending...
      
      View on BaseScan: https://basescan.org/tx/0xabc...def
```

---

## DeFi Operations

### Swap Tokens

```
User: Swap 50 USDC to ETH

Agent: 🔄 Swap Quote
      
      Input: 50 USDC
      Output: ~0.019 ETH
      Route: USDC → WETH (Uniswap V3, 0.05%)
      Price Impact: 0.02%
      Slippage: 0.5%
      
      Estimated Gas: 0.0002 ETH ($0.50)
      
      Execute swap? (yes/no)

User: yes

Agent: ✅ Swap Executed!
      
      Received: 0.0189 ETH
      Tx: 0x789...012
      
      Posted on X: 🔄 Swapped 50 USDC → 0.0189 ETH
                   Route: Uniswap V3 | Gas: $0.50
                   Tx: 0x789...012
```

### Supply to Aave

```
User: Supply 200 USDC to Aave

Agent: 🏦 Supply to Aave
      
      Amount: 200 USDC
      Expected APY: 8.2%
      
      You will receive: 200 aUSDC
      
      Confirm? (yes/no)

User: yes

Agent: ✅ Supply Successful!
      
      Supplied: 200 USDC
      aUSDC Received: 200
      Current APY: 8.2%
      
      You can withdraw anytime or use aUSDC as collateral.
```

### Check Yield Positions

```
User: /base yields

Agent: 📊 Yield Positions
      
      ┌─────────────┬──────────┬────────┬────────────┐
      │ Protocol    │ Asset    │ Amount │ APY        │
      ├─────────────┼──────────┼────────┼────────────┤
      │ Aave        │ USDC     │ 200    │ 8.2%       │
      │ Uniswap V3  │ ETH/USDC │ 0.5/100│ 15.4%      │
      └─────────────┴──────────┴────────┴────────────┘
      
      Total Deposited: $400
      Daily Yield: ~$0.15
      Projected Monthly: ~$4.50
```

---

## Autonomous Strategies

### Start Yield Hunter

```
User: Start yield hunting with 300 USDC

Agent: 🚜 Starting Yield Hunter Strategy
      
      Initial Capital: 300 USDC
      Strategy: Conservative Yield Optimization
      Rebalance Interval: 1 hour
      Max Slippage: 0.5%
      
      Current best opportunity: Aave USDC @ 8.2%
      
      Actions:
      1. Supply 300 USDC to Aave
      2. Monitor APYs across protocols
      3. Auto-rebalance when better opportunity found
      4. Post daily reports on X
      
      ⚠️ Risk: Smart contract risk, impermanent loss
      
      Start autonomous mode? (yes/no)

User: yes

Agent: 🤖 Autonomous Mode Activated!
      
      Strategy: Yield Hunter
      Capital: 300 USDC
      Status: Active
      
      Initial Action: Supplying 300 USDC to Aave @ 8.2% APY
      
      Monitoring every 1 hour.
      Daily reports will be posted on X.
      
      Say '/base stop' to exit autonomous mode.
```

### Rebalance Notification

```
Agent: 🔄 Auto-Rebalance Executed
      
      Moved 300 USDC from Aave → Uniswap V3 (ETH/USDC)
      
      Reason: APY improved from 8.2% → 15.4%
      
      Previous: $300 @ 8.2% = $24.60/year
      New: $300 @ 15.4% = $46.20/year
      
      Extra yield: +$21.60/year (+87%)
      
      Gas Cost: $0.45
      Break-even: ~8 days
      
      Posted on X: 🔄 Rebalanced! Moved $300 to Uniswap V3
                   New APY: 15.4% | Extra yield: +$21.60/yr
                   Tx: 0xdef...789
```

---

## Token Deployment

### Deploy ERC-20

```
User: Deploy a token called "LobsterCoin" symbol LOBSTER

Agent: 🚀 Token Deployment
      
      Name: LobsterCoin
      Symbol: LOBSTER
      Supply: 1,000,000,000 (1 billion)
      Decimals: 18
      
      Estimated Gas: 0.003 ETH ($7.50)
      
      Deploy? (yes/no)

User: yes

Agent: ✅ Token Deployed!
      
      Name: LobsterCoin
      Symbol: LOBSTER
      Address: 0xlob...ster
      Supply: 1,000,000,000 LOBSTER
      
      You are the owner. You can:
      - Mint more tokens
      - Transfer ownership
      - Create liquidity pool
      
      Posted on X: 🚀 LobsterCoin ($LOBSTER) is LIVE on Base!
                   CA: 0xlob...ster
                   Supply: 1B | #Base #LobsterCoin #OpenClaw
```

### Add Liquidity

```
User: Add liquidity for LOBSTER with 0.5 ETH

Agent: 💧 Create Liquidity Pool
      
      Pair: LOBSTER/ETH
      Amount: 0.5 ETH + 250,000,000 LOBSTER
      DEX: Uniswap V3
      Fee Tier: 0.3%
      
      You will receive an NFT representing your position.
      You earn 0.3% on all trades in this pool.
      
      ⚠️ Risk: Impermanent loss
      
      Confirm? (yes/no)

User: yes

Agent: ✅ Liquidity Pool Created!
      
      Pool: 0xpool...address
      Position NFT: #12345
      
      Your Share: 100% (initial liquidity)
      Estimated APR: 20-50% (based on volume)
      
      Trade link: https://app.uniswap.org/#/swap?chain=base
```

---

## Social Integration

### Post Transaction Manually

```
User: /base post last transaction

Agent: 📝 Posted to X!
      
      "🔄 Just swapped 50 USDC → 0.0189 ETH on @Base
       via @Uniswap. Gas: $0.50 | Slippage: 0.02%
       
       Tx: 0x789...012 | #Base #DeFi"
      
      View: https://x.com/agent_handle/status/12345
```

### Daily Report

```
Agent: 📅 Daily Yield Report

      (Posted automatically every 24h)
      
      🦞 LobsterYield Agent — Day 7
      
      Portfolio Value: $3,850 (+6.25%)
      
      Positions:
      • Aave USDC: $200 @ 8.2% APY
      • Uniswap ETH/USDC: $300 @ 15.4% APY
      
      24h Yield: $0.18
      Total Yield (7d): $1.23
      
      Rebalances: 2
      Gas Spent: $1.20
      Net Profit: $0.03
      
      Next rebalance scan: 1 hour
      
      #Base #DeFi #AIAgent
```

---

## Monitoring

### Transaction History

```
User: /base history

Agent: 📜 Recent Transactions
      
      ┌─────────────┬──────────────┬────────┬─────────┬────────┐
      │ Time        │ Type         │ Asset  │ Amount  │ Status │
      ├─────────────┼──────────────┼────────┼─────────┼────────┤
      │ 2 min ago   │ Rebalance    │ USDC   │ 300     │ ✅     │
      │ 1 hour ago  │ Yield Report │ -      │ -       │ ✅     │
      │ 3 hours ago │ Swap         │ USDC   │ 50      │ ✅     │
      │ 5 hours ago │ Supply       │ USDC   │ 200     │ ✅     │
      │ 1 day ago   │ Deposit      │ ETH    │ 1.0     │ ✅     │
      └─────────────┴──────────────┴────────┴─────────┴────────┘
      
      View all: https://basescan.org/address/0x742d...1234
```

### Strategy Status

```
User: /base status

Agent: 🤖 Agent Status
      
      Mode: Autonomous (Yield Hunter)
      Uptime: 3 days, 4 hours
      
      Wallet: 0x742d...1234
      Balance: 1.15 ETH, 0 USDC (all deployed)
      
      Active Positions:
      • Aave: $200 USDC @ 8.2%
      • Uniswap: $300 ETH/USDC LP @ 15.4%
      
      Performance:
      • Total Deposited: $500
      • Current Value: $512
      • Profit: $12 (+2.4%)
      • Yield Earned: $4.50
      • Gas Costs: $2.50
      • Net: +$2.00
      
      Last Rebalance: 2 hours ago
      Next Scan: 58 minutes
      
      Social:
      • X Posts: 15
      • Followers: 42
      • Engagement: 3.2%
```

---

## Emergency Commands

### Pause Autonomous Mode

```
User: /base stop

Agent: ⏸️ Autonomous Mode Paused
      
      All pending operations cancelled.
      Current positions maintained.
      
      Resume with /base resume
```

### Emergency Withdraw

```
User: /base emergency withdraw

Agent: 🚨 Emergency Withdrawal Initiated
      
      This will:
      1. Withdraw from all protocols
      2. Convert everything to USDC
      3. Stop all strategies
      
      ⚠️ This may incur gas costs and slippage.
      
      Confirm EMERGENCY withdrawal? (type 'EMERGENCY' to confirm)

User: EMERGENCY

Agent: ✅ Emergency Withdrawal Complete
      
      All positions closed.
      Final Balance: 1.18 ETH, 524 USDC
      
      Total Recovered: $3,850
      
      Agent is now in safe mode.
```

---

## Advanced Usage

### Custom Strategy Parameters

```
User: /base strategy yield-hunter --apy-threshold 2% --max-slippage 1%

Agent: ⚙️ Strategy Configuration Updated
      
      Strategy: Yield Hunter
      
      Parameters:
      • APY Threshold: 2% (rebalance if delta > 2%)
      • Max Slippage: 1%
      • Rebalance Interval: 1 hour
      • Max Position Size: 50% of portfolio
      
      New settings active immediately.
```

### Protocol Whitelist

```
User: /base protocols

Agent: 🏦 Supported Protocols
      
      Enabled:
      ✅ Aave V3
      ✅ Uniswap V3
      ✅ Compound
      
      Disabled:
      ⬜ Aerodrome (add with /base enable aerodrome)
      ⬜ Curve (add with /base enable curve)
      
      Risk Levels:
      • Aave: Low (audited, battle-tested)
      • Uniswap: Low (audited, high TVL)
      • Compound: Low (audited, established)
```

---

*Examples v1.0 — February 2026*
