# Chesto Bot

**Versi:** 1.0.0 · **Harga:** Rp 120.000 (~$8) · **Kontak pembelian:** [@rmndkyl](https://t.me/rmndkyl)

Chesto social tasks require a mature X/Twitter account: - Account age: 240+ days - Followers: 50+ - Following: 30+ - Tweets: 300+ - Blue badge: NOT required

## Kebutuhan

| Item | Detail |
|---|---|
| Runtime | Node.js 18+ |
| Wallet | EVM / sesuai chain proyek (kamu sendiri) |
| Proxy | opsional (1 proxy per akun) |
| Captcha | tidak perlu |
| Akses | akun proyek yang kamu kelola sendiri |

## Pembayaran

E-Wallet: DANA / GoPay / ShopeePay · Bank: BCA / Seabank · Crypto: contact for wallet address.
Pembeli menghubungi [@rmndkyl](https://t.me/rmndkyl), kirim bukti transfer, lalu terima license key.

---

> Automated KARMA + USDC farming bot for Chesto.AI — Human Action API platform

## Info

| | |
|---|---|
| **Category** | XP Social Tasks (KARMA + USDC) |
| **Chain** | Base (USDC payouts via FluxaPay) |
| **Version** | 1.0.0 |
| **Platform** | Node.js |
| **Modal** | GRATIS (no capital needed) |

## Features

- ✅ Auto-register accounts (email+password, no captcha)
- ✅ Auto email verification (via catch-all domain + Gmail IMAP)
- ✅ Auto login → JWT token persistence
- ✅ Task discovery (73+ tasks: social, proof, survey, referral)
- ✅ Social task auto-submit (follow, like, retweet, comment)
- ✅ Proof task claim (manual proof submission)
- ✅ Multi-account support (accounts.json)
- ✅ Proxy rotation (HTTP/SOCKS5)
- ✅ Daily mode (`--daily` for cron/scheduled runs)
- ✅ Dry-run mode (`--dry-run` for testing)
- ✅ License check with owner bypass

## Requirements

| Item | Required? | Cost |
|------|-----------|------|
| Node.js 18+ | ✅ | Free |
| Email account (@ralies.id or any) | ✅ | Free (catch-all domain) |
| Twitter/X account | ✅ (for social tasks) | Free |
| Proxy (optional) | ❌ | Free-$5/mo |
| Capsolver API key (optional) | ❌ | $3+ balance |

## Cost Assessment

| | |
|---|---|
| **Type** | GRATIS (free) |
| **Modal** | Rp 0 (no capital needed) |
| **Earnings** | KARMA points + USDC ($0.12-$0.50/task) |
| **Twitter Required** | Yes (min 240 days, 50 followers, 30 following, 300 tweets) |

## How It Works

```
1. Register Account    → POST /api/auth/register (email+password)
2. Verify Email        → Click link from verification email
3. Login               → POST /api/auth/login → JWT token
4. Link Twitter        → OAuth2 PKCE (one-time, manual in browser)
5. Discover Tasks      → GET /api/tasks (73+ social/proof/survey tasks)
6. Complete Tasks      → POST /api/submissions (auto-verified by Chesto)
7. Earn KARMA + USDC   → Withdraw to Base wallet (min $0.01)
```

## Installation

```bash
# 1. Clone
git clone https://github.com/layerairdrop/chesto-bot.git
cd chesto-bot

# 2. Install
npm install

# 3. Configure accounts
cp accounts.json.example accounts.json
# Edit accounts.json with your accounts

# 4. (Optional) Add proxies

# 5. Run
node index.js

# Daily mode (unattended)
node index.js --daily

# Dry run (test without submitting)
node index.js --dry-run
```

## Menu Options

```
1) Run All Tasks (auto)    — Social + Proof tasks combined
2) Social Tasks Only       — X follow/like/repost/comment
3) Proof Tasks Only        — Product tests, signups, screenshots
4) Discover Tasks          — Preview available tasks
5) Register New Account    — Create new Chesto account
6) Login                   — Get JWT token
7) Platform Info           — Chesto.AI platform stats
8) Multi-Account Run       — Run all accounts sequentially
0) Exit
```

## Account Requirements (Twitter)

Chesto social tasks require a mature X/Twitter account:
- Account age: 240+ days
- Followers: 50+
- Following: 30+
- Tweets: 300+
- Blue badge: NOT required

## Project Info

| | |
|---|---|
| **Website** | https://chesto.ai |
| **Category** | Human Action API |
| **Token** | KARMA (internal points) + USDC (Base chain) |
| **Airdrop Status** | KARMA points system (future token likely) |
| **Referral** | Per-campaign referral codes |
| **API** | Full REST API (documented) |
| **Rate Limit** | 1000 req/day per agent |

## File Structure

```
chesto-bot/
├── src/
│   ├── api.js          # API client (register, login, tasks, submit)
│   ├── auth.js         # Auth flow (register → verify → login → JWT)
│   └── tasks.js        # Task automation (discover, claim, submit)
├── utils/
│   ├── logger.js       # Colored logger
│   ├── banner.js       # LYID banner
│   ├── proxy.js        # Proxy manager
│   ├── axios-retry-setup.js  # Auto-retry
│   └── wallet-queue.js       # Queue wrapper
├── config.json         # Configuration
├── accounts.json       # Account credentials (.gitignored)
├── tokens.json         # JWT tokens (.gitignored)
├── license-check.js    # License verification
├── .gitignore
├── package.json
└── README.md
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Please verify your email" | Check email for verification link |
| "Please link your X account" | Open OAuth URL in browser, authorize |
| "Insufficient Karma" | Complete simpler tasks first to earn KARMA |
| "Task not open for claims" | Task completed or paused |
| "Maximum completions reached" | Task slots full, try another |

## Contact

| | |
|---|---|
| **Telegram** | [@rmndkyl](https://t.me/rmndkyl) |
| **Channel** | [@layerairdrop](https://t.me/layerairdrop) |
| **Discussion** | [@layerairdropdiskusi](https://t.me/layerairdropdiskusi) |
| **Discord** | [discord.gg/ZK2NVkfSNn](https://discord.gg/ZK2NVkfSNn) |
| **GitHub** | [github.com/layerairdrop](https://github.com/layerairdrop) |

---

*Built by [Layer Airdrop ID](https://t.me/layerairdrop)*