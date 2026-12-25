# Base Pay Card v2 — Builder Guide
### WalletConnect + Builder Code + Base App listing

Bro, app tayyar hai. Tumhe sirf **2 cheezein paste** karni hein, dono free, dono tumhare apne account se.
Accounts tumhare apne honge — **private key / seed phrase kabhi kisi ko mat dena, mujhe bhi nahi.**

Dono khaali hon to bhi app chalta hai: QR scan, copy address, aur named wallet buttons
(MetaMask, Coinbase, Trust, Rabby, OKX) kaam karte hein. Ye 2 cheezein app ko "full" banati hein.

---

## Step 1 — Builder Code lo (taake Base tumhari app ko track kare)

Builder Code ek chhota sa code hai (`bc_...`) jo har in-app payment ke saath jud jata hai.
Isi se Base ko pata chalta hai ke ye transaction **tumhari app** se aayi hai — grants aur
listing ke liye yehi proof kaam aata hai.

1. **dashboard.base.org** kholo aur apne wallet / account se sign in karo.
2. Apna project register karo (name: **Base Pay Card**, apni live website ka URL jab Vercel se mil jaye).
3. Project mein jao: **Settings → Project Settings → Builder Code**.
4. Wahan mila `bc_` wala code copy karo.

## Step 2 — Code app mein paste karo

1. GitHub repo mein `index.html` kholo. File ke bilkul top par ye milega:

```js
var CONFIG = {
  BUILDER_CODE: "",
  REOWN_PROJECT_ID: ""
};
```

2. Apna code quotes ke andar paste karo, aise:

```js
  BUILDER_CODE: "bc_tumhara_code",
```

3. **Commit** kar do (message: `Add Builder Code`). Vercel khud site update kar dega.
4. Site khol kar dekho — creator screen par line aayegi:
   *"Builder Code: bc_... ✓ — Base can track in-app payments from this site."*

**Ek honest baat:** Builder Code sirf un payments par lagta hai jo **is page ke andar** se
hon (wallet button / WalletConnect se). Jo banda QR scan karke apne wallet app se pay kare,
us payment par hamari page code nahi laga sakti — paisa phir bhi waisa hi aata hai, bas
Base usay app ke naam count nahi karta. Isi liye page ke andar wala pay route main rakha hai.

## Step 3 — WalletConnect on karo (full wallet list + QR connect)

1. **cloud.reown.com** kholo, free account banao (tumhara apna).
2. **Create Project** → name: **Base Pay Card** → **Project ID** copy karo.
3. `index.html` ke top par paste karo:

```js
  REOWN_PROJECT_ID: "tumhara_project_id",
```

4. Commit kar do. Ab **WalletConnect** button dabane par poori wallet list khulegi —
   koi bhi wallet choose karo ya QR scan karo, phir payment usi wallet se confirm hoga.

Kisi aur app ka Project ID kabhi use mat karna — apna free wala hi sahi hai.

## Step 4 — Test karo ke Builder Code lag raha hai

1. Live site se **chhoti si test payment** karo page ke andar wale wallet button se
   (apne dusre wallet ko, ya dost ko $0.10 — khud ko confirm karne se paisa aur gas dono lagta hai,
   to amount bilkul chhota rakho).
2. Transaction ka **Basescan** link kholo → **Input Data** dekho.
3. Input data ke **bilkul end** par `80218021802180218021802180218021` marker nazar aana chahiye —
   yehi Builder Code ki pehchan hai. Us se pehle tumhara `bc_` code hex mein hoga.
4. Chaho to Base ka **builder-code-checker** tool bhi use kar sakte ho transaction check karne ke liye.

QR test ke liye purani hidayat waisi hi hai: scan karke amount, address, Base aur USDC
check karo, phir **Cancel** — sirf test ho to confirm mat karo.

## Step 5 — Base App par listing

Pehle app **live** hona chahiye (GitHub public repo + Vercel link). Phir:

1. **dashboard.base.org** mein apna project kholo aur metadata complete karo:
   - **Name:** Base Pay Card
   - **Icon:** repo wali `icon.png` (1024×1024, tayyar hai)
   - **Tagline:** Get paid in USDC on Base — scan, pay, done.
   - **Description:** Make your free blue payment card for USDC on Base. Share your card
     or QR code and get paid wallet to wallet, anywhere in the world. No bank, no sign-up,
     no middleman. Payers can scan a QR, use WalletConnect, or copy the address.
   - **Category:** Payments
   - **Website URL:** tumhara live Vercel link
   - **Screenshots:** neeche wali checklist se lo
2. Metadata save karke **featured / listing review** ke liye submit karo.
3. Note: April 2026 ke baad Base App apps ko **standard web apps** ki tarah treat karta hai —
   Farcaster manifest ki zaroorat nahi. Hamari site mein pehle se `manifest.json`, icon aur
   social (OG) tags lage hein, to listing ke liye tayyar hai.
4. Review Base team ke haath mein hai — listing ki guarantee koi nahi de sakta, lekin
   complete metadata + Builder Code se tracked real usage tumhara case strong karta hai.

### Screenshots checklist (phone se lo, live site par)
- [ ] Creator screen — tumhara real card (demo badge na ho)
- [ ] Payment screen — amount bhara hua, wallet buttons nazar aayein
- [ ] QR scan wala hissa
- [ ] "Is it safe?" wala hissa
- [ ] Card PNG jo X par post karne ke liye download hota hai

---

## Short mein tumhara kaam

| # | Kya | Kahan se | Kahan paste |
|---|-----|----------|-------------|
| 1 | Builder Code `bc_...` | dashboard.base.org → Settings → Project Settings | `CONFIG.BUILDER_CODE` |
| 2 | Reown Project ID | cloud.reown.com (free) | `CONFIG.REOWN_PROJECT_ID` |

Dono paste karke commit kar do, Vercel auto deploy karega. Phir live link mujhe bhej dena —
main check karke bataunga sab sahi laga hai ya nahi, phir listing submit karenge.
