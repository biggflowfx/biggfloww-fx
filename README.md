# Biggfloww FX

**Your Trusted Crypto Vendor**

A modern, secure cryptocurrency buy & sell platform specializing in major tokens and more.

## Features

- **Buy Crypto**: Select coin + amount, live market rates, auto location detection for local fiat, optional USD view.
- **Sell Crypto**: Dedicated wallets & QR codes for BTC, ETH, USDT (TRC20), with network warnings.
- **Nigeria-optimized pricing**:
  - Buy: Market rate + ₦50 per $1 profit margin
  - Sell: Market rate − ₦70 per $1 profit margin
- Auto-detect visitor country and display prices in local currency (with USD toggle)
- Meet the CEO section for trust & transparency
- WhatsApp & Instagram integration
- Fully responsive design
- Clean, professional UI inspired by the Biggfloww FX logo (green/gold trading motif)

## Tech Stack

- Pure HTML5, CSS3, Vanilla JavaScript
- CoinGecko API for live crypto prices
- IP geolocation for automatic fiat currency detection
- No backend required (static hosting ready)

## Project Structure

```
biggfloww-fx/
├── index.html          # Home / Welcome page
├── buy.html            # Buy flow
├── sell.html           # Sell flow
├── css/
│   └── style.css       # Main stylesheet
├── js/
│   ├── main.js         # Shared utilities (geo, rates, etc.)
│   ├── buy.js          # Buy page logic
│   └── sell.js         # Sell page logic
├── assets/
│   ├── logo.jpg
│   ├── favicon.png
│   ├── btc-qr.jpg
│   ├── usdt-qr.jpg
│   └── eth-qr.jpg
├── README.md
└── .gitignore
```

## How to Run

1. Open `index.html` in any modern browser, **or**
2. Serve locally:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8000
   ```
3. For production: Deploy the entire folder to any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages, etc.)

## Live Rates & Location

- Prices are fetched live from CoinGecko.
- Country/currency is detected via IP (ipapi.co).
- Special NGN buy/sell margins are applied automatically when Nigerian Naira is selected.

## Contact

- WhatsApp: https://wa.me/2349164727772?s=t
- Instagram: https://www.instagram.com/biggfloww

## CEO

**Taiwo O. Gbemisola**  
Crypto Enthusiast · Web Developer · Executive Producer

---

© Biggfloww FX — Your trusted crypto vendor
