# SolPulse - Solana Ecosystem Analytics & Media Briefing Engine

Real-time Solana new DEX pool discovery, global trending coin tracker, and automated market briefing generator powered by **CoinGecko API** and **Solana Mainnet RPC**.

## How CoinGecko API is Used
Queries `/onchain/networks/solana/new_pools` and `/search/trending` via a secure serverless proxy (`api/pulse.js`) to track newly launched Solana liquidity pools alongside global crypto search trends.

## How Solana is Used
Queries Solana Mainnet RPC (`getEpochInfo` and `getSlot`) to anchor every analytics briefing to live Solana epoch progress and slot height.
