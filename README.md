# Base Pay Card 🔵

A free USDC payment card on Base. Create your card, share your link or QR, and get paid wallet-to-wallet — anywhere in the world.

**No bank. No card machine. No middleman. No sign-up.**

## How it works

1. Open the site and enter your name, Base handle and wallet address (or connect your wallet).
2. Your blue payment card is created with a QR code and a shareable payment link.
3. Anyone can pay you in USDC on Base:
   - Scan the QR with their wallet app, or
   - Open the link and pay from MetaMask, Coinbase Wallet, Trust Wallet, Rabby, OKX Wallet, WalletConnect (full wallet list + QR connect) or any other wallet, or
   - Copy your address and send manually.

Payers never need to connect their wallet to the site. Every payment is approved inside the payer's own wallet.

## Why

Payments should be simple. Like a QR code at a shop — but for USDC on Base, and it works across borders in seconds.

## Builder Code + WalletConnect (v2)

- **Builder Code (ERC-8021):** in-app payments carry the app's Builder Code data suffix,
  so Base can attribute transactions to this app. Set it in `CONFIG.BUILDER_CODE` at the
  top of `index.html` (get yours at dashboard.base.org → Settings → Project Settings).
  QR-scan payments made inside a wallet app cannot carry the suffix from this page.
- **WalletConnect:** full wallet list and QR connect via Reown. Set your own free
  Project ID from cloud.reown.com in `CONFIG.REOWN_PROJECT_ID`. Without it, the
  WalletConnect button explains the setup and every other route still works.
- **Base App listing ready:** `manifest.json`, 1024×1024 `icon.png`, and Open Graph /
  Twitter meta tags are included. See `BUILDER_GUIDE.md` for the full owner guide:
  Builder Code, Reown setup, verification on Basescan, and Base App listing steps.

## Tech

- Single static `index.html` — no backend, no database, no smart contract deployment
- Payments go directly wallet-to-wallet through Base's native USDC contract
  `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (Base mainnet, chain ID 8453)
- EIP-681 payment QR that updates live with the amount
- Profile is remembered locally in the browser (`localStorage`)
- Download your card as a PNG and share it anywhere
- Installable web app manifest + icon, mobile-first layout

## Safety

- Creating a card does **not** require connecting a wallet — pasting your address is enough.
- Connecting only shares your wallet address. The site can never move your funds.
- Every payment must be approved by the payer inside their own wallet.
- **Never share your private key or seed phrase with anyone.**
- Always check the address, amount, USDC and Base network before approving a payment.

## Run it yourself

Just open `index.html` in a browser, or deploy the folder to any static host (Vercel, Netlify, GitHub Pages).

---

Built on [Base](https://base.org) by [Rajab Ali](https://x.com) — `rajabalix.base.eth`
*I check numbers, not noise.*
