# ΣIGMAI — Trade Intelligence

AI-powered crypto chart analyzer + trade journal. Powered by Claude Vision.

## Setup

1. Install dependencies: `npm install`
2. Run locally: `npm run dev`
3. Build for production: `npm run build`

## Deploy to Vercel

1. Push this folder to a GitHub repo
2. Go to vercel.com → New Project → Import your repo
3. Vercel auto-detects Vite — just click Deploy
4. Enter your Anthropic API key in the app on first load

## Features

- 📸 Drop/paste any MEXC or TradingView screenshot
- 🤖 Claude reads every indicator visually
- 📊 Full trade decision: entry, SL, TP1, TP2, R:R, position size
- 📓 Trade journal with win/loss tracking
- 💾 Journal persists in your browser (localStorage)
