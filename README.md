# $BRIDGE Token Trading Bot

Cross-chain trading bot for BSC tokens with real-time dashboard. Perfect for livestream demos!

## Quick Start (2 minutes)

1. **Install dependencies:**
```bash
npm install
```

2. **Start the bot:**
```bash
npm run start:dev
```

3. **Open dashboard:**
Navigate to http://localhost:3000 in your browser

4. **Start trading:**
Click the "START BOT" button on the dashboard

## Features

- 📊 Real-time BSC token monitoring via DexScreener API
- 💰 Paper trading mode (no real money required)
- 🎯 Automatic buy/sell based on volume and trends
- 📈 Live P&L tracking
- 🌐 WebSocket-powered dashboard
- 🎨 Hacker aesthetic dark theme

## Configuration

Edit `src/config.ts` to adjust:
- Trading parameters (position size, stop loss, take profit)
- Scan intervals
- Minimum volume/liquidity requirements
- Display settings

## Dashboard Features

- **Treasury Stats**: Balance, P&L, win rate, trade count
- **BSC Trending Tokens**: Top 10 by volume
- **Open Positions**: Real-time position tracking
- **Trade History**: Complete trade log
- **Activity Feed**: Live bot activity

## Project Structure

```
crypto_project/
├── src/
│   ├── index.ts          # Main entry point
│   ├── server.ts         # Express + WebSocket server
│   ├── config.ts         # Configuration file
│   ├── services/
│   │   ├── dexscreener.ts    # DexScreener API integration
│   │   ├── paperTrading.ts   # Paper trading engine
│   │   └── tradingBot.ts     # Bot logic
│   └── types/            # TypeScript interfaces
├── public/               # Dashboard files
│   ├── index.html
│   ├── styles.css
│   └── app.js
└── package.json
```

## For Your Livestream

1. Bot starts in paper trading mode with $10,000
2. Scans BSC every 10 seconds for trending tokens
3. Automatically buys promising tokens
4. Shows real-time P&L (simulated)
5. Dashboard updates live via WebSocket

## Troubleshooting

- **Port already in use**: Change ports in `src/config.ts`
- **No tokens showing**: DexScreener API might be rate limited, wait a minute
- **WebSocket disconnected**: Refresh the dashboard page

## Notes

- This is a DEMO bot for educational purposes
- Uses paper trading (no real transactions)
- Perfect for demonstrating on livestream
- Easy to modify for real trading (change `tradingEnabled` in config)

Good luck with your $BRIDGE token launch! 🚀