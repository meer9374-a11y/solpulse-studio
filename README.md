# SolPulse Narrative Studio — Solana Capital Rotation, FDV Float Risk & Media Brief Generator

> **Live Analytics & Media App:** https://meer9374-a11y.github.io/solpulse-studio/  
> **Track:** CoinGecko × Superteam Long Tail Hackathon — *Analytics, Data & Media with CoinGecko Data*  
> **Market Data Attribution:** Market cap, volume, price, and FDV data **Powered by [CoinGecko API](https://www.coingecko.com/en/api)**.

Raw token price tables hide supply unlock overhang and wash-volume traps. **SolPulse Narrative Studio** transforms live CoinGecko Solana ecosystem data and Solana Mainnet RPC metrics into **derived capital-rotation insights**, **FDV dilution warnings**, **automated daily Markdown media briefs**, and **1-click downloadable 1200×630 PNG Data Story Cards**.

---

## Screenshots

### 1. Ecosystem Capital Rotation Heatmap & Velocity Matrix
![SolPulse Studio Dashboard](./solpulse_dashboard.png)

### 2. Sector Filtering & Onchain SPL Mint Supply Inspector
![SolPulse DeFi View](./solpulse_defi_view.png)

---

## How CoinGecko API Is Used

1. **Solana Ecosystem Market Telemetry (`/api/v3/coins/markets`):**
   - Queries leading Solana DeFi, Infra/DePIN, and Meme/Culture assets (`solana`, `jupiter-exchange-solana`, `raydium`, `jito-governance-token`, `render-token`, `pyth-network`, `helium`, `bonk`, `dogwifcoin`) with 60-second `localStorage` caching (`solpulse_cg_eco_v1`).
2. **Derived Analytical Signals (Beyond Raw Numbers):**
   - **24h Volume-to-MCap Velocity:** Identifies genuine capital rotation (`ORGANIC BREAKOUT`) vs. low-turnover stagnation.
   - **Circulating Float-to-FDV Ratio (`market_cap / fully_diluted_valuation`):** Flags tokens trading with `<45%` circulating float as **`FDV UNLOCK RISK`**.
   - **Sector Rotation Aggregator:** Compares weighted turnover intensity and 24h returns across Solana `DeFi`, `Infra/DePIN`, and `Meme/Culture`.
3. **Attribution:**
   - Features prominent **"Market Data Powered by CoinGecko"** attribution badges, table headers, exported PNG story card watermarks, and Markdown brief footers.

---

## How Solana Is Used

1. **Live Network Throughput & Epoch Telemetry (`Solana Mainnet JSON-RPC`):**
   - Calls `getRecentPerformanceSamples` and `getEpochInfo` on `https://solana-rpc.publicnode.com` to display live Solana Mainnet TPS and epoch completion alongside market capital velocity.
2. **Interactive Onchain SPL Mint Supply Auditor (`getTokenSupply`):**
   - Clicking any Solana asset row (or pasting any SPL mint address such as `JUP`, `RAY`, `JTO`, `PYTH`, `BONK`) queries live onchain token supply directly from Solana Mainnet RPC to cross-verify FDV & circulating metrics.

---

## Local Setup Steps

```bash
git clone https://github.com/meer9374-a11y/solpulse-studio.git
cd solpulse-studio
cp .env.example .env
npx serve .
```
