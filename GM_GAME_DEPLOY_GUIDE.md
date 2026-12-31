# GM + Game — Deploy Guide (Roman Urdu)

Do alag contract hein, dono mein paisa nahi jata, owner/admin bhi
koi nahi hai:

1. `BuckmeGM.sol` — daily GM streak.
2. `BuckmeGame.sol` — monthly Flappy Bird top-20 leaderboard.

Game ki 0.1 fee aur support pehle ki tarah seedha tumhare wallet
mein jate hein. Galti ho bhi jaye to paisa nahi phansta, sirf
streak/score ka record hota hai.

**Purana `BuckmeActivity.sol` (combined) deploy NAHI karna** — wo
superseded hai. Sirf ye do naye wale deploy karne hein.

## Deploy ke steps (Remix, jaise Claim Link kiya tha) — dono ke liye same

1. remix.ethereum.org kholo, nayi file banao: pehle `BuckmeGM.sol`
2. Is repo wali `BuckmeGM.sol` ka poora code copy-paste karo.
3. Solidity Compiler tab: version **v0.8.28+commit.7893614a** chuno,
   **Optimization ON, runs 200**, phir Compile.
4. Deploy tab: Environment = **Browser Extension** (OKX wallet, Base
   network 8453), contract = `BuckmeGM`, Value = **0**.
   **Constructor argument koi nahi hai** — seedha Deploy dabao.
5. Wallet mein confirm karo (sirf gas lagegi).
6. Address copy karke Pip ko bhejo, saath likhna "ye GM wala hai".
7. Phir bilkul yehi steps `BuckmeGame.sol` ke liye dohrao, aur us
   ka address bhi bhejo, saath likhna "ye Game wala hai".
8. Pip `index.html` mein `GM_CONTRACT` aur `GAME_CONTRACT` mein
   dono address daal kar file dega, tum commit kar doge. Phir GM
   streak, score save aur leaderboard live.
9. Basescan par dono verify bhi kar lena jaise Claim Link kiya tha:
   Contract → Verify and Publish → Solidity (Single file) →
   v0.8.28+commit.7893614a → MIT → Optimization Yes, 200 →
   EVM **default** → constructor argument **khaali** → Verify.

## Deploy ke baad test (chhota sa)

1. Site par **GM tab** kholo, **GM 🔵** dabao, wallet connect karke
   confirm karo — streak 1 day dikhna chahiye, "Chance increased 🔥"
   halka sa upar uth kar mit jayega.
2. Dobara GM dabao — "already did GM today" aana chahiye, dusri
   transaction nahi jani chahiye.
3. Game tab: **Pay 0.1** dabao — wallet khulega, confirm karo —
   **▶ Play** on ho jayega. Khelo, game over par
   **Save score onchain** dabao — leaderboard mein tumhara wallet
   aur score aana chahiye.
4. Support box game se alag hai — wahan 5 dabao to sirf support
   jayega, try nahi milegi. Ye check karne ke liye chhota amount
   pehle (1 wala) use karna.

## Rules jo contract mein hein

- GM roz ek dafa (UTC din, Pakistan mein subah 5 baje naya din).
  Ek din miss = streak reset.
- Score sirf sab se zyada wala rehta hai, kam wala purane ko nahi
  badalta.
- Score **381 se zyada contract qabool nahi karta**.
- Leaderboard har mahine ki 1 tareekh ko khud fresh ho jata hai,
  purana mahina bhi contract mein parha ja sakta hai.
- Mahine ke aakhir mein sab se zyada score + sab se lambi GM
  streak wale wallet ko **$20 tum khud bhejte ho** — dono onchain
  record (score board + GM streak) khud check karke. Contract
  paisa nahi deta. Jeetne wale se pehle play ki video maang sakte
  ho, ye site par likha hai.
