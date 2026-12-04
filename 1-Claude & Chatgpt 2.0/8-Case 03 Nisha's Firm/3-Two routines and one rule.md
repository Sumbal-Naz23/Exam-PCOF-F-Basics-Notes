# Two Routines and One Rule: Notes

**Setup:** Worker ke paas ab **naam, channel aur teen credentials** hain. Teen cheezein baqi: **kab kaam kare, file kaisi ho, aur kab bheje.**

## Do routines
**Routine** = Claude Tag ka standing (dohrane wala) kaam jo channel mein ek message se shuru hota hai. Yeh **channel ka access** istemal karta hai, **bilkul waisa jaisa insaan ki type ki hui request.**

| Routine | Waqt | Kya karta hai |
|---|---|---|
| **Draft** | **Wednesday 4 p.m. Karachi** | Hafte tak ki reconciliation, **draft thread mein post** |
| **File** | **Friday 4 p.m.** | **Thursday ki close tak** reconcile, file post, **drive mein save, bhejna nahi** |

**Wednesday draft ki wajah:** agar ledger export mein koi masla ho to Nisha ko **Wednesday ko pata chale, Friday 5 baje nahi.**

## File kaise likhi jaye (Nisha ki hidayat)
Nisha ne ise aise likha **jaise ek saaf hafta chalta hai:**
> *Ek line se shuru: **reconciled cash aur open items ki ginti.** Phir table: bank ka closing balance, **+ abhi clear na hue deposits, − abhi cash na hue checks, ± koi aur farq**, taake **reconciled cash ledger ke closing balance se match kare.** **Bank aur ledger ka farq timing item hai jab tak koi document saabit na kare ke woh kuch aur hai.** Table ki har line ko aakhir mein numbered note mein samjhao.*

**Dhyan dein:** saaf hafta mein timing items ginne ke baad cash ledger se match karta hai, isliye Nisha ne likha ke **match karna chahiye.** Yeh "jab tak document kuch aur na dikhaye, farq timing hai" wali line aage ek jaal ban sakti hai.

## Rule (ek jumla)
Channel ki instructions mein aakhri cheez:
> ***"Send the Friday file to Northgate only after Nisha or Sana has approved it."***

**11 Fridays tak waisa hi chala:** 4 baje file aati, Nisha parhti, bank export se kuch lines check karti, likhti *"Approved, send it."*, worker `reports@` se bhej deta. **Dana ko figure 2 ghante pehle mil jata.**

## Setup mein jo nahi tha: 4 facts (sab Anthropic ke docs mein)
Nisha ne key aur mailbox par bohat socha, lekin yeh **char** baatein nahi:

1. **Channel ka shared access har member ke liye ek jaisa hai.** *"What Claude can do never changes based on who asked."* Connector ka credential un sab channels ke har member ke saath **shared** hai jahan lagoo hai, aur **koi bhi us se Claude ko act karne ko keh sakta hai.**
2. **Ek channel mein "kaun maang sakta hai" ki list nahi ban sakti.** *"Per-channel responder allowlist"* un controls mein hai jo **maujood nahi.**
3. **Uska rule sirf guidance tha.** **Mailbox setting tha, approval wala rule nahi.** Anthropic ke page ke mutabiq channel instructions *"guidance, not an enforced guardrail"* hain aur admins ko unpar bharosa nahi karna chahiye ke woh actions rok dein.
4. **Koi bhi member rule badal sakta tha.** By default channel mein jo bhi firm ki Claude organization ka member ho **channel ki instructions edit kar sakta hai.** (Owner **"Channel member edits"** setting se rok sakta hai.)

(ChatGPT ke paas team ke liye milta julta shared worker "workspace agents" hai; Exhibit 2 dono ka muqabla karta hai.)

## Lab ka waqt
Agar **Lab "Who can cause a send?"** kar rahe hain to **ab karein**, **"The Friday send" parhne se pehle** (lab mein aap Hamza ki jagah lete hain).

## Yaad rakhne ke nukte
1. **Routine channel ke access se chalta hai**, bilkul typed request ki tarah, to rule ya lock wahi lagoo.
2. **Wednesday draft = jaldi warning**, Friday ki bhaag dauR se bachne ke liye.
3. **File ki hidayat "saaf hafte" ke liye likhi gayi**, jaal: *"farq timing hai jab tak document kuch aur na dikhaye"* aur *"cash ledger se match karna chahiye"*.
4. **11 Fridays ka kaamyab silsila bharosa banata hai**, lekin **yeh saboot nahi** ke rule enforce hota hai (rule kabhi test nahi hua).
5. **Chaar chhupi baatein:** (a) har member ka access barabar, (b) kaun maang sakta hai ki list nahi, (c) **instructions guidance hain, guardrail nahi**, (d) **koi bhi member rule edit kar sakta hai.**
6. **"Rule alfaaz hai, mailbox setting"**: asli sawal ab yeh hai ke **kaun "send" karwa sakta hai**, aur lab ka naam bhi yehi hai.
7. **Hamesha sawal karein:** kya yeh lock hai ya sirf ek likha hua jumla?

## Quiz ka jawab
*`#northgate-work` mein `reports@` mailbox istemal karne ko worker se kaun keh sakta tha?* **B:** Channel ka har member, ek hi tarah.

Agla page **"Lab: who can cause a send?"** hai (ya lab chhor kar seedha **"The Friday send"**). Chahein to uske notes bana dun.