# Exhibits: Notes

**Note:** Yeh sab 8 November 2026 ke practical ka asli record hai (practical log, 6 draft files, ChatGPT review file se). 2.0 Lab ka koi hissa nahi.

## Exhibit 1: Nisha ka method (6 steps + 3 human checks)

| Stage | Kaun | Kya hota hai | Kyun zaroori |
|---|---|---|---|
| Step 1 | Claude | Pehla draft | Nisha ko react karne ke liye kuch concrete milta hai |
| **Check 1** | Nisha | Draft parhti, sawalon ke jawab, context add, scope kam, ghaltiyan theek, **grading se pehle** | Grades usi book ko judge karen jo woh chahti hai |
| Step 2 | Claude | 10 mein se grade (accuracy, quality, ease) | Kamzor area dikhta hai |
| **Check 2** | Nisha | Claude akela kaam kare us se pehle **likhe hue rules** | Solo rounds hadood mein rahen |
| Step 3 | Claude | Khud improve, grade, repeat (target 9.5) | Bohat masail bina uske theek, aur dikhata hai self-review kahan rukta hai |
| Step 4 | ChatGPT | Review + grade, exact fixes | Jis ne draft nahi likha woh alag masail pakarta hai |
| **Check 3** | Nisha | 27 points: accept / change / "not now" | Review faisla ya kaam ka phailao na kare |
| Step 5 | Claude | Review ko istemal karke dobara improve | Jo confirm nahi hota us par challenge kar sakta hai |
| Step 6 | Nisha | Facts official sources se check, khule masail, **kab khatam yeh faisla** | Raaye ki jagah saboot; sirf woh tay karti hai kab ruknaa hai |

Class ka method 6 steps ka hai; **3 human checks Nisha ne khud add kiye** (chart mein gold, step 6 par laal border).

## Exhibit 2: Key prompts (jaise bheje gaye)
- **(a) Pehla prompt (Claude):** apna introduction (CA, ICAP, gold medalist), IFRS vs US GAAP ka masla, **do reader groups** (IFRS-trained jo US companies/Big 4 mein jana chahte hain, aur US GAAP-trained jinhein IFRS chahiye), aur do cheezein: book ka concept + chapters ka outline.
- **(b) Grading prompt:** teen areas (accuracy: har standard number check karo aur shak ho to batao; quality: publisher/Big 4 manager seriously le?; ease: readers basic accounting jaante hain, ESL). Har area mein: score, wajah, masail **aur unki jagah** (jaise "Preface, paragraph 2"), 9.5 ke liye kya badalna hai. **"Be strict"** aur **"abhi kuch badlo mat, sirf grade karo."**
- **(c) Self-improvement:** dobara grade karo, 9.5 tak repeat, **score tab hi barhao jab masla sach mein theek ho**, har round ke baad chhota table, final ko v3 save karo.
- **(d) ChatGPT review prompt:** strict expert (IFRS + US GAAP dono), jo **faisle ho chuke woh reverse na karo**, har source link khol kar dekho, har area mein score + masla + exact fix, **aakhir mein jo check na ho saka uski list**, aur "poora document dobara mat likho, sirf masail aur fixes."

## Exhibit 3: Saare grades (Accuracy / Quality / Ease)
| Version | Kis ne | A | Q | E | Kya ho raha tha |
|---|---|---|---|---|---|
| v2 | Claude | 7 | 6.5 | 7 | Step 2 |
| v3 round 1 | Claude | 8.5 | 8.0 | 7.5 | Nisha ke faisle apply |
| v3 round 2 | Claude | 9.5 | 9.2 | 9.0 | Fixes + fact checks |
| v3 round 3 | Claude | 9.5 | 9.5 | 9.3 | Final polish, Claude ruk gaya |
| v3 | **ChatGPT** | 8 | 7 | 8 | Second opinion |
| v4 | Claude | 9.3 | 8.8 | 9.0 | ChatGPT review ke baad |
| v5 | Claude | 9.2 | 9.0 | 9.3 | Nisha ke edits check (aakhri grade) |

- Grades AI ki raaye hain, **percentage ya correctness ki probability nahi**; target har area mein 9.5; **v6 grade nahi hua** (Nisha ki hidayat); ease round 3 ke baad kabhi 9.5 nahi hui.

## Exhibit 4: Draft kaise badla
| Ver | Kis ne | Kya badla | Words | Sources |
|---|---|---|---|---|
| 1 | Claude | Poora book concept, 25 detailed chapters | 2,470 | 4 |
| 2 | Claude (check 1 ke baad) | Preface + TOC tak, Nisha ki awaaz, plain English | 1,531 | 4 |
| 3 | Claude (steps 2-3) | Short forms ki key, ghaltiyan theek, plain titles | 2,247 | 9 |
| 4 | Claude (step 5) | ChatGPT ke 27 mein se **23 points** (zyada tar rewrite) | 2,606 | 15 |
| 5 | Nisha | 6 groups ke chhote edits (8 jagah) | 2,611 | 15 |
| 6 | Claude (Nisha ke kehne par) | Ek unconfirmed note hata | 2,599 | 15 |

(Words poori file ke hain, sources ki list samet.) **Dhyan dein:** pichle page par "ChatGPT ke 20 accept + 3 modify" tha; yahan likha hai 23 points istemal hue, yaani wohi 20+3.

## Exhibit 5: Kis ne kya pakra (12 masail)
**Warning:** controlled test **nahi**. Claude ne apne drafts apne project ke andar review kiye; ChatGPT ne sirf v3 aur uske sources dekhe, v4 kabhi nahi.

| # | Masla | Claude self-review | ChatGPT |
|---|---|---|---|
| 1 | Preface: "foreign companies US mein IFRS use kar sakti hain" bohat broad | Caught | Already fixed |
| 2 | Ek source 2018 ka | Caught | Already fixed |
| 3 | Ch. 22 ghalat US standard | Caught | Already fixed |
| 4 | Ch. 12 mein equity investments ka US standard missing | Caught, fix nahi hua | Caught |
| 5 | "Most books only list differences" bina saboot | Caught | Already fixed |
| 6 | Ch. 13 (debt) mein main US debt standard missing | Missed | Caught |
| 7 | Ch. 5 brackets mein IAS 1 tha, IFRS 18 nahi | Partly | Caught |
| 8 | Ch. 25 mein jaldi purani hone wali news | Missed (Claude ne hi add ki thi) | Partly |
| 9 | Kai chapter lines ek line se bohat lambi | Partly | Missed, aur uske fixes ne lines lambi kar dein |
| 10 | Foreign companies wala preface paragraph beginners ke liye technical | Missed | Missed, uske fix ne aur technical kar diya |
| 11 | Ch. 18 mein "some subsidiaries" bina batae kaun se | Missed | Caught |
| 12 | Ch. 22 (v4) mein "foreign private issuer" jo book ne kabhi samjhaya nahi (step 6 mein mila) | Missed | v4 nahi dekha |

- **Subsidiary** = woh company jo kisi doosri (parent) company ke control mein ho.
- **Foreign private issuer** = non-US company jo US mein listed hai aur SEC ki shartein poori karti hai, isliye US GAAP ke bajaye IFRS mein accounts bana sakti hai.
- Notes 1-6 v2 parhte waqt, 7-11 v3 parhte waqt, 12 step 6 mein.

**Ek ahem observation:** #9 aur #10 mein ChatGPT ne sirf miss nahi kiya, uske fixes ne masla **aur bigara**. Review ko seedha lagana khatarnak hai.

## Exhibit 6: Nisha ka fact check (12 points)
| # | Fact | Source | Nateeja |
|---|---|---|---|
| 1 | 140+ jurisdictions IFRS require karte hain | IFRS Foundation roadmap, March 2025 | Confirmed |
| 2 | US-listed US companies US GAAP, kuch foreign IFRS | SEC release 33-11376, SEC 2007 rule | Confirmed |
| 3 | IFRS 18, IAS 1 ko 1 Jan 2027 se replace karta hai, early use allowed | IFRS Foundation | Confirmed |
| 4 | US expense disclosure rule (ASU 2024-03) ki start dates | FASB ASU 2025-01 | Confirmed |
| 5 | FPI status khone par US GAAP par switch | SEC Financial Reporting Manual Topic 6 | Confirmed |
| 6 | Kaun si subsidiaries IFRS 19 use kar sakti hain | IFRS 19 para 7 | Confirmed |
| 7 | IFRS 1 = pehli baar IFRS apnana | IFRS Foundation | Confirmed |
| 8 | PCAOB kya oversee karta hai | PCAOB Oversight page | Confirmed |
| 9 | IFRS S1/S2 June 2023 mein, accounting standards se alag | ISSB introduction | Confirmed |
| 10 | SEC ne climate rules pause kiye, 29 May 2026 ko withdraw ka proposal | SEC proposal, press release 2026-49 | Confirmed |
| 11 | US GAAP topic numbers (ASC 320, 321, 835-20, 360, 105-10-05-1) | FASB Codification | Confirmed |
| 12 | Plain-English lines ab bhi sahi baat kehti hain | Nisha ka apna accountant judgment | Accepted after review |

Nisha ke final prompt ne nateeja "All confirmed" likha. (Item 7 aur 8 wahi do sach baatein hain jo Claude ne step 5 mein chhor di thin.)

## Exhibit 7: Final TOC (Version 6)
**The Bilingual Accountant: Moving Between IFRS and US GAAP**, by Nisha

- **Part I: Background**
  1. Do frameworks aur kaun inhein use karta hai
  2. Principles-based aur rules-based: alfaaz ka asal matlab
  3. Jawab kaise dhoondhein: standards aur vocabulary
  4. US financial reporting: SEC, auditors, controls
- **Part II: Topic-wise farq**
  5. Presentation of financial statements and cash flows
  6. Revenue
  7. Inventory
  8. PP&E and investment property
  9. Intangibles, R&D
  10. Impairment, held for sale, discontinued operations
  11. Leases
  12. Financial instruments I (classification, measurement, credit losses)
  13. Financial instruments II (derivatives, hedging, debt, equity)
  14. Provisions, contingencies, events after reporting period
  15. Income taxes
  16. Employee benefits and share-based payment
  17. Foreign currency and hyperinflation
  18. Business combinations and consolidation
  19. EPS, segments, interim reporting, related parties
  20. Special industries ke rules
- **Part III: Ek se doosre framework mein jana**
  21. Financial statements ki conversion
  22. Jab company framework badle
  23. Career guide A: IFRS → US GAAP
  24. Career guide B: US GAAP → IFRS
  25. Kya badal raha hai
- **Appendices:** A. Master differences tables, B. Terminology dictionary, C. Journal-entry quick reference, D. Self-test aur interview questions, E. Reading list, F. Excel conversion toolkit

Poori v6 file mein short preface, har chapter ki ek line aur main standards, short forms ki key, aur 15 official sources bhi hain.

## Exhibit 8: Waqt aur kharcha
- **1 ghanta 40 minute** (22:09 se 23:49), **6 versions**, **9 prompts** (7 Claude ko, 2 ChatGPT ko), **~Rs 60,000/month** (dono subscriptions, farzi qeemat).

| Saved at | Kya mukammal hua |
|---|---|
| 22:09 | V1: Claude ka pehla draft |
| 22:27 | V2: Nisha ke pehle check ke baad |
| 22:50 | V3: grading aur 3 improvement rounds |
| 23:11 | ChatGPT ka review |
| 23:29 | V4: ChatGPT review istemal karke |
| 23:36 | V5: Nisha ke apne edits |
| 23:49 | V6: final |

Pehle prompt likhne mein jo waqt laga woh shamil nahi.

## Yaad rakhne ke nukte
1. **Kisi ek reviewer par poora bharosa nahi:** Claude ne 4 pakre, ChatGPT ne alag 4, aur ek (foreign private issuer) dono ne chhoda, Nisha ne pakra.
2. **Review ke fixes bhi masla bigar sakte hain** (#9, #10), isliye chhanti zaroori.
3. **Draft limits ke baghair phailta hai:** 1,531 se 2,611 words.
4. Grades scientific measure nahi; fact check **official sources** se hota hai.
5. Poora kaam 1 ghanta 40 minute mein, lekin yeh **plan** hai, book nahi.
6. Exhibit 5 ka "not a controlled test" warning har dafa yaad rakhein jab bhi "kaun behtar" ka sawal ho.

Agla page "Lab: take Nisha's method to 2.0" hai. Chahein to uske notes bhi bana dun.