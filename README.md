# Buckme on Base 🔵

**One link. Everything on Base.**

Pay by link, send a gift link, swap, check your Base Profile, play the game, and keep your daily GM streak — all in one small app on Base.

🌐 **Live:** https://buckmeonbase.xyz
𝕏 **App:** [@buckmeonbase](https://x.com/buckmeonbase)
𝕏 **Builder:** [@RHanifx](https://x.com/RHanifx)

No bank. No sign-up. Your wallet, your keys. Buckme never holds your money and never asks for your private key or seed phrase.

---

## Features

Buckme is a single `index.html` file — no backend, no database, no account. Your wallet is your login.

1. **💳 Pay Card** — Make a payment card with your name and photo, a QR code, and a short payment link with the amount already filled in. The payer opens the link and approves in their own wallet. No copying a long wallet address, no typing mistakes.
2. **🎁 Claim Link / Gift Link** — Load USDC on Base into a link and send it to anyone, anywhere. The receiver claims it to any wallet — no address needed. Claiming is two steps (Lock, then Collect) so nobody can copy a claim and steal it. If nobody claims, the sender can refund.
3. **🔁 Swap** — Swap 217 embedded Base coins with photos and verified badges matched to Uniswap's list, routed through existing Base pools via KyberSwap for the best price. Balances, gas, price impact, liquidity, volume and market cap are shown in the quote. Approval is for the exact swap amount only.
4. **👤 Base Profile** — Paste any Base address and see its Base Score out of 100, portfolio, holdings, and activity history (active age, unique days, longest streak, heatmap) where the data source answers. Read-only — no funds involved.
5. **🎮 Game** — Flappy Bird on Base. One play costs 0.1 USDC on Base, paid wallet-to-wallet to the builder. Your highest score of the month is recorded onchain on the top-20 leaderboard.
6. **🔥 GM Streak** — Say GM onchain once a day and build your streak. GM = 0.05 USDC on Base + tiny gas; the fee builds the monthly reward. Miss a day and the streak resets. New GM day at 12 UTC.

Every in-app transaction carries a Builder Code so Base can count the activity.

---

## Monthly competition 🏆

- **Monthly reward: $20**, paid manually by the builder to the winning wallet.
- The reward **can increase — $50 next month, $100 after — if users stay consistent.**
- The wallet with the **highest score and the longest daily GM streak** wins. At month end the builder checks both onchain records (the score board and the GM streak) before paying.
- The builder plays too, but **the builder's score doesn't count** — the reward goes to the top user.
- The winner may be asked for a play video before payout.
- The game gets very hard past 100, and the contract rejects any score above **381**.

Increase your chance to win: follow [@buckmeonbase](https://x.com/buckmeonbase) and the builder [@RHanifx](https://x.com/RHanifx) on X, GM daily, play the game, swap, and send gift links.

---

## Safety

- **Buckme never asks for your private key or seed phrase.** Anyone who does is a thief.
- Connecting a wallet only shares your wallet address. A Pay Card can be made by pasting an address, with no connection at all.
- Every payment is approved inside the payer's own wallet. Check the address, network (**Base**), token (**USDC on Base**) and amount before confirming.
- A claim/gift link is like cash — anyone who has the link can claim it. Send it only to the person it is for.
- The contracts are **unaudited**. Start with small amounts first.
- This is not a bank card and does not work in ordinary shops. It is wallet-to-wallet on Base; converting USDC to local currency is your own step.

Native USDC on Base: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`

---

## Contracts (Base mainnet)

All contracts were deployed by the builder from his own wallet via Remix. Compiler **v0.8.28+commit.7893614a**, optimization **200 runs**.

### ClaimLink — gift/claim link escrow
- Address: `0xf5dD177d4FF34767E6aD7514E0566aA9A3d2BA2C`
- Deployed 2026-12-26 (OKX Wallet), verified on Basescan
- Constructor `_usdc`: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (native USDC on Base)
- No owner, admin, pause, upgrade or withdraw function. Funds can only go to the claimer or back to the sender as a refund. Commit-reveal claiming stops front-running.
- Builder Code: `bc_zfbo4ffp`

### BuckmeGM — daily GM streak
- Address: `0xbe0371D4163c0332edd7E01d929CAED2351Be80e`
- Deployed 2026-12-31 (OKX Wallet), no constructor arguments
- Records streaks only. Holds no money, has no owner/admin/withdraw function.

### BuckmeGame — monthly leaderboard
- Address: `0x1e96A08e3c3ff3012F4F4336Ee41b57302A1600E`
- Deployed 2026-12-31 (OKX Wallet), no constructor arguments
- Keeps each wallet's highest score per calendar month and the top-20 board; rejects scores above 381. Holds no money, has no owner/admin/withdraw function. Game fees go wallet-to-wallet to the builder, and the monthly reward is paid manually by the builder.

> Scores are computed in the player's browser and submitted onchain. The contract caps and records them but cannot see the run itself — that is why plays are paid, difficulty past 100 is brutal, and the winner may be asked for a play video.

---

## Tech

- One static `index.html` — no backend, no build step, no database.
- Wallet connection via named wallet picker (MetaMask, Coinbase Wallet, Trust Wallet, Rabby, OKX Wallet) with mobile deep links, plus WalletConnect.
- Swap routing via the KyberSwap aggregator through existing Base pools; no liquidity of our own.
- Token list and logos are embedded in the file so the picker works even when external list hosts are unreachable.
- Hosted on Vercel at [buckmeonbase.xyz](https://buckmeonbase.xyz).

## History

Buckme started in December 2026 as a simple USDC payment card ("Base Pay Card") and grew module by module — claim/gift links, swap, profile, game and GM streak — into Buckme on Base. The first real payment (0.1 USDC) was made on 2026-12-25, the ClaimLink contract was deployed on 2026-12-26, and the GM + game competition contracts on 2026-12-31.

Built by Rajab Ali ([@RHanifx](https://x.com/RHanifx)) — *I check numbers, not noise.*
