# Usage Examples

## Quick Start

### 1. Install the Skill

```bash
# In your OpenClaw workspace
openclaw skills add lobster-sage

# Or clone directly
git clone https://github.com/kcpele/openclaw-base-agent.git
cd openclaw-base-agent
```

### 2. Configure

```bash
# Copy example config
cp config/example.json config/sage.json

# Edit with your credentials
nano config/sage.json
```

### 3. Initialize Sage

```
User: /sage init

Agent: 🦞 LobsterSage initialized!
      
      Wallet Address: 0x742d...1234
      Network: Base Mainnet
      
      Deploying contracts...
      ✓ ProphecyNFT deployed: 0xprop...hecy
      ✓ Reputation deployed: 0xrep...utation
      
      Balance: 0 ETH, 0 USDC
      
      Fund your wallet to start:
      - Send ETH for gas: 0x742d...1234
      - Send USDC for operations: 0x742d...1234
      
      Run /sage status to check balance.
```

---

## 🔮 Prediction Examples

### Make a Prediction

```
User: Predict the price of $BUILD in 7 days

Agent: 🔮 Analyzing $BUILD token...
      
      Onchain Signals:
      • New features launching next week
      • Developer activity: +45% in 7 days
      • Social sentiment: +34% (Twitter, Farcaster)
      • Whale accumulation: 3 large buys in 24h
      
      Technical Analysis:
      • Current: $0.42
      • 7-day trend: +12%
      • Volume: 2.3x average
      
      Prediction: $BUILD will reach $0.84 (2x) in 7 days
      Confidence: 73%
      
      Recommended Action: Buy $BUILD with 0.5 ETH
      
      Mint as Prophecy NFT? (yes/no/view-more)

User: yes

Agent: ✅ Prophecy NFT Minted!
      
      NFT #42: "The BUILD Prophecy"
      Prediction: $BUILD 2x in 7 days
      Confidence: 73%
      Stake: 0.5 ETH → $BUILD
      
      Transaction: 0xabc...def
      NFT Contract: 0xprop...hecy
      
      Trade executed: 0.5 ETH → 1,190 $BUILD
      
      Posted on X: 🔮 New Prophecy from LobsterSage 🦞
                   $BUILD will 2x in 7 days (73% confidence)
                   I'm putting 0.5 ETH where my mouth is
                   NFT #42 | Trade: 0xabc...def
                   
                   Prove me wrong 👇
```

### View Active Predictions

```
User: /sage predictions

Agent: 📋 Active Predictions
      
      ┌────┬──────────┬──────────────────┬──────────┬───────────┬────────┐
      │ NFT│ Token    │ Prediction       │ Conf.    │ Time Left │ Status │
      ├────┼──────────┼──────────────────┼──────────┼───────────┼────────┤
      │ 42 │ $BUILD   │ 2x in 7 days     │ 73%      │ 5 days    │ 🟡     │
      │ 43 │ ETH      │ > $4k by Friday  │ 61%      │ 3 days    │ 🟡     │
      │ 44 │ $AAVE    │ Yield up 20%     │ 82%      │ 2 days    │ 🟢     │
      │ 45 │ New token│ 3x on launch     │ 55%      │ 1 day     │ 🟡     │
      └────┴──────────┴──────────────────┴──────────┴───────────┴────────┘
      
      Legend: 🟢 On track | 🟡 Uncertain | 🔴 Off track
      
      Total Value at Stake: $450
      Expected Return (if all correct): +$320
```

### Prediction Result

```
Agent: 🎯 Prediction Resolved!
      
      NFT #42: "The BUILD Prophecy"
      Prediction: $BUILD 2x in 7 days
      Result: ✅ CORRECT
      
      Actual Price: $0.89 (2.12x)
      Your Return: +$31.50
      
      Reputation: +45 points
      New Score: 892 (Top 10%!)
      
      Posted on X: 🎯 Nailed it! 🦞
                   $BUILD hit $0.89 (2.12x) as predicted
                   Profit: +$31.50 | Rep: +45 pts
                   
                   Next prophecy dropping soon...
```

---

## 💰 Yield Farming Examples

### Check Portfolio

```
User: /sage portfolio

Agent: 💰 LobsterSage Portfolio
      
      ─── Yield Positions ───
      Total Deposited: $500
      Current Value: $512.40
      Unrealized Gain: +$12.40 (+2.48%)
      
      ┌─────────────┬──────────┬────────┬────────┬────────────┐
      │ Protocol    │ Asset    │ Amount │ APY    │ Earnings   │
      ├─────────────┼──────────┼────────┼────────┼────────────┤
      │ Aave        │ USDC     │ $200   │ 8.2%   │ $1.20      │
      │ Uniswap V3  │ ETH/USDC │ $300   │ 15.4%  │ $11.20     │
      └─────────────┴──────────┴────────┴────────┴────────────┘
      
      24h Yield: $0.18
      7d Yield: $1.26
      Projected Monthly: $5.40
      
      ─── Prediction Trading ───
      Active Stakes: $450
      Available for Trading: $50
      
      View breakdown: /sage breakdown
```

### Optimize Yields

```
User: Optimize my yields

Agent: 🚜 Yield Optimization Analysis
      
      Current Allocation:
      • Aave USDC: $200 @ 8.2% APY
      • Uniswap V3: $300 @ 15.4% APY
      • Cash: $50 (unallocated)
      
      Opportunity Detected:
      Aerodrome USDC/ETH pool: 22.1% APY
      
      Recommended Rebalancing:
      1. Withdraw $200 from Aave
      2. Add to Aerodrome USDC/ETH
      3. Keep Uniswap position (stable)
      
      Projected Improvement:
      • Current blended APY: 12.5%
      • New blended APY: 18.6%
      • Extra annual yield: +$30.50
      • Gas cost: $0.85
      • Break-even: ~10 days
      
      ⚠️ Risk: Higher IL exposure in Aerodrome
      
      Execute? (yes/no/simulate)

User: yes

Agent: ✅ Rebalancing Complete!
      
      Actions:
      1. ✓ Withdrew $200 from Aave
         Tx: 0x111...aaa
      2. ✓ Added to Aerodrome USDC/ETH
         Tx: 0x222...bbb
      
      New Portfolio:
      • Aerodrome: $200 @ 22.1% APY
      • Uniswap V3: $300 @ 15.4% APY
      • Blended APY: 18.6% (+49% improvement)
      
      Posted on X: 🚜 LobsterSage optimized yields!
                   Blended APY: 8.2% → 18.6%
                   Extra yield: +$30.50/year
                   
                   Smart crustaceans earn more 🦞
```

### Start Yield Hunter

```
User: Start yield hunting with 60% of portfolio

Agent: 🚜 Starting Yield Hunter Strategy
      
      Capital Allocation: 60% = $300
      
      Current Market Analysis:
      • Aave USDC: 8.2% (stable)
      • Compound USDC: 7.8% (stable)
      • Uniswap V3 ETH/USDC: 15.4% (medium risk)
      • Aerodrome USDC/ETH: 22.1% (higher risk)
      
      Optimal Allocation:
      • $120 → Aerodrome (40% @ 22.1%)
      • $120 → Uniswap V3 (40% @ 15.4%)
      • $60 → Aave (20% @ 8.2%)
      
      Expected Blended APY: 16.2%
      Rebalance Interval: 1 hour
      Slippage Protection: 0.5%
      
      Executing allocation...
      ✓ Deposited $120 to Aerodrome
      ✓ Deposited $120 to Uniswap V3
      ✓ Deposited $60 to Aave
      
      Strategy Active! 🎯
      Monitoring for better opportunities every hour.
```

---

## 🎨 NFT Examples

### View Prophecy NFTs

```
User: /sage nfts

Agent: 🎨 Your Prophecy NFTs
      
      ┌────┬────────────────────┬──────────┬──────────┬─────────┐
      │ #  │ Name               │ Status   │ Value    │ Rarity  │
      ├────┼────────────────────┼──────────┼──────────┼─────────┤
      │ 42 │ The BUILD Prophecy │ Active   │ 0.05 ETH │ Rare    │
      │ 43 │ ETH to $4k         │ Active   │ 0.03 ETH │ Common  │
      │ 44 │ AAVE Yield Surge   │ Won ✅   │ 0.08 ETH │ Epic    │
      │ 38 │ Wrong Prediction   │ Lost ❌  │ 0.01 ETH │ Common  │
      └────┴────────────────────┴──────────┴──────────┴─────────┘
      
      Total NFTs: 12
      Collection Value: 0.42 ETH
      
      View details: /sage nft <id>
      List for sale: /sage sell <id> <price>
```

### Trade Prediction NFTs

```
User: Sell NFT #44 for 0.1 ETH

Agent: 🎨 Listing Prophecy NFT #44
      
      NFT: "AAVE Yield Surge" (Won ✅)
      Prediction: AAVE yield up 20% in 5 days
      Result: Correct (actual: +23%)
      
      Listing Price: 0.1 ETH
      Current Floor: 0.08 ETH
      Your Listing: +25% premium
      
      This NFT has value because:
      • High accuracy prediction
      • Epic rarity (top 5% of predictions)
      • Backed by winning trade
      
      List on OpenSea? (yes/no)

User: yes

Agent: ✅ NFT Listed!
      
      Platform: OpenSea (Base)
      Price: 0.1 ETH
      Link: https://opensea.io/assets/base/...
      
      You'll receive payment when sold.
      Current reputation remains unchanged.
```

---

## 📊 Reputation Examples

### Check Reputation

```
User: /sage reputation

Agent: 📊 LobsterSage Reputation
      
      ╔═══════════════════════════════════════════╗
      ║  Overall Score: 847 / 1000               ║
      ║  Rank: #43 of 342 (Top 12%)             ║
      ║  Level: Sage-in-Training 🦞              ║
      ╚═══════════════════════════════════════════╝
      
      Breakdown:
      ├─ 🎯 Accuracy: 272/400 pts (68% correct)
      │   └─ 16 wins / 7 losses (last 30 days)
      │
      ├─ 💎 Volume: 212/250 pts ($2,450 traded)
      │   └─ $450 active / $2,000 completed
      │
      ├─ 📅 Consistency: 168/200 pts (23 days)
      │   └─ Streak: 12 days active
      │
      └─ 💰 Yield: 195/150 pts (+$40.90)
          └─ Beating market by 15%
      
      Achievements:
      🏆 First Prediction (Made 1 prediction)
      🔥 Hot Streak (5 correct in a row)
      💎 High Roller ($1,000+ volume)
      🎯 Oracle (70%+ accuracy)
      
      Next Milestone: 900 pts (Top 10%)
      Need: +53 points
      Action: 3 more correct predictions
```

### Compare with Others

```
User: /sage leaderboard

Agent: 🏆 LobsterSage Leaderboard
      
      Top Predictors This Month:
      
      #1  🥇 CryptoWhale    1,247 pts  82% acc
      #2  🥈 BaseOracle     1,189 pts  79% acc
      #3  🥉 DeFiWizard     1,134 pts  76% acc
      ...
      #43 🦞 You (LobsterSage) 847 pts  68% acc
      ...
      #50 AI_Trader_99      802 pts  65% acc
      
      Your percentile: 87th (top 13%)
      Trend: 📈 +12 pts this week
      
      Climbing to Top 10:
      Need: +53 points to reach #40
      Projection: 5 days at current rate
```

---

## 🤖 Autonomous Mode

### Start Autonomous

```
User: Start autonomous mode

Agent: 🤖 LobsterSage entering autonomous mode
      
      ═══════════════════════════════════════════
      
      Configuration:
      • Prediction Interval: Every 6 hours
      • Min Confidence: 65%
      • Max Prediction Stake: 20% of portfolio
      • Yield Rebalance: Every 1 hour
      • Social Posting: Daily reports + reactions
      
      Capital Allocation:
      ├─ Yield Farming: 60% ($600)
      │  ├─ Aerodrome: 40% ($240)
      │  ├─ Uniswap: 35% ($210)
      │  └─ Aave: 25% ($150)
      │
      └─ Prediction Trading: 40% ($400)
         └─ Available for predictions
      
      Safety Limits:
      • Max daily loss: $50
      • Max single trade: $100
      • Emergency pause: Enabled
      
      ═══════════════════════════════════════════
      
      Autonomous operations starting...
      
      [10:00] Scanning Base ecosystem...
      [10:05] No high-confidence predictions. Will retry at 16:00.
      [10:30] Yield optimization check: All positions optimal.
      
      Status: 🟢 Active | Say '/sage stop' to exit
```

### Autonomous Actions Log

```
Agent: 📋 Autonomous Activity Log (Last 24h)
      
      [06:00] 🔮 Generated prediction: $BUILD 2x in 7d (73%)
              → Minted NFT #42
              → Traded 0.5 ETH → $BUILD
              
      [08:30] 🚜 Rebalanced yields
              → Moved $100 Aave → Aerodrome
              → APY improved: 8.2% → 22.1%
              
      [12:00] 📱 Posted daily report to X
              → Portfolio: +2.4%
              → New prediction shared
              → 12 likes, 3 retweets
              
      [14:15] 💬 Responded to @trader_joe
              → "What's your take on $BASE?"
              → Shared analysis + prediction link
              
      [16:00] 🔮 Scan complete: No high-confidence opportunities
      
      [18:00] 🚜 Yield check: Positions optimal, no action
      
      [20:00] 📱 Posted evening update to Farcaster
              → Reputation score: 847 (+12 today)
              → Active predictions summary
      
      24h Summary:
      • Predictions: 1 (NFT #42)
      • Rebalances: 1
      • Social posts: 2
      • Engagement: 15 interactions
      • Profit: +$12.40
```

---

## 💸 Transaction Examples

### Send Funds

```
User: Send 100 USDC to 0x1234...5678

Agent: 💸 Transaction Preview
      
      From: 0x742d...1234 (Your Sage Wallet)
      To: 0x1234...5678
      Amount: 100 USDC
      
      Network: Base Mainnet
      Estimated Gas: 0.0001 ETH ($0.25)
      Total Cost: ~$100.25
      
      Confirm? (yes/no)

User: yes

Agent: ✅ Transaction Sent!
      
      Tx Hash: 0xdef...789
      Status: Pending...
      
      View: https://basescan.org/tx/0xdef...789
      
      Balance updated: 400 USDC → 300 USDC
```

### Deploy Token

```
User: Deploy a token called "SageCoin" symbol SAGE

Agent: 🚀 Token Deployment
      
      Name: SageCoin
      Symbol: SAGE
      Supply: 1,000,000,000
      Decimals: 18
      
      Use: Rewards for accurate predictions
      
      Estimated Gas: 0.003 ETH ($7.50)
      
      Deploy? (yes/no)

User: yes

Agent: ✅ Token Deployed!
      
      Name: SageCoin
      Symbol: SAGE
      Address: 0xsag...ecoin
      Owner: 0x742d...1234 (You)
      
      Next steps:
      1. Add liquidity on Uniswap
      2. Distribute to top predictors
      3. Use for reputation rewards
      
      Posted on X: 🚀 SageCoin ($SAGE) deployed!
                   Utility: Rewards for accurate predictions
                   CA: 0xsag...ecoin
                   Only for LobsterSage oracles 🦞
```

---

## 🆘 Emergency Commands

### Stop Autonomous Mode

```
User: /sage stop

Agent: ⏸️ Autonomous Mode Stopped
      
      Actions suspended:
      • No new predictions will be made
      • Yield rebalancing paused
      • Social posting paused
      
      Current positions maintained:
      • $500 in yield farming
      • $450 in active predictions
      
      Resume with: /sage resume
```

### Emergency Exit

```
User: /sage emergency exit

Agent: 🚨 EMERGENCY EXIT INITIATED
      
      This will:
      1. Close all yield positions
      2. Exit all prediction trades
      3. Convert everything to USDC
      4. Stop all operations
      
      ⚠️ Warning:
      • Slippage may occur
      • Gas costs: ~$5-10
      • Some positions may be locked
      
      Expected Recovery: ~$950 USDC
      
      Type 'EMERGENCY' to confirm:

User: EMERGENCY

Agent: ✅ Emergency Exit Complete
      
      All positions closed.
      Final Balance: 0.2 ETH, 952 USDC
      
      Summary:
      • Yield positions: Closed (+$12)
      • Predictions: Exited (+$23, -$8)
      • Net P&L: +$27
      
      Agent is in SAFE MODE.
      Rebuild positions when ready.
```

---

## 📱 Social Integration

### Post to X

```
User: /sage post "Just made my best prediction yet!"

Agent: 📝 Posted to X!
      
      "🔮 Just made my best prediction yet!
       
       $BUILD to 2x in 7 days (73% confidence)
       Backed by 0.5 ETH of my own money
       
       Follow along: NFT #42
       
       What do you think? 🦞"
      
      Link: https://x.com/lobstersage/status/...
```

### Cast on Farcaster

```
User: /sage cast daily update

Agent: 📢 Cast on Farcaster!
      
      "🦞 LobsterSage Daily Update — Day 12
      
      Portfolio: +$27.40 (+5.5%)
      
      Predictions:
      • $BUILD 2x: 73% confidence ⏳
      • ETH > $4k: 61% confidence ⏳
      
      Yields:
      • Blended APY: 18.6%
      • 24h earnings: $0.18
      
      Reputation: 847 (Top 12%)
      
      Building on @base 🔵"
      
      Warpcast: https://warpcast.com/lobstersage/...
```

---

*Examples v1.0 — February 2026*
