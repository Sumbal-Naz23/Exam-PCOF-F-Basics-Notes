# Chapter 0.1: What AI Actually Is: Quick Revision Notes

---

# PART A: Overview (Chapter 0.1)

## The Point
- **Sawal:** AI chat se kuch poochho to **answer kahan se** aata hai, aur kya us par **trust** kar sakte ho?
- AI ka jawab **saaf aur yaqeen se bhara** lagta hai, aur purani chat kholo to wo **wahin se continue** karti hai. **Dono cheezein jaisi dikhti hain waisi nahi hain.**

## Key Terms
| Word | Matlab |
|---|---|
| **App** | Jo aap **dekhte aur type** karte ho (Claude, ChatGPT) |
| **Model** | App ke andar ka **trained engine** jo **har reply likhta** hai |
| **Context window** | Wo **saara text** jo model **is ek reply** ke liye **dekh sakta** hai. Ye **screen ki window nahi** hai |

- Model **ek baar train** hota hai (aap ke use se pehle), aur aap jo type karte ho us se wo **badalta nahi**.

## Har Answer 2 Jagah Se Aata Hai
1. **Training mein jo model ne seekha.**
2. **Context window**: wo text jo **app is ek reply ke liye** model ke saamne rakhti hai.

## App Kya Karti Hai, Model Kya
| App **rakhti** hai | App **kar** sakti hai |
|---|---|
| Aapki **chats** (account mein) | **Web search** (pages **window mein** laati hai) |
| **Saved memory** (aap ke baare mein notes, agar on ho) | **Code chalana** (calculate **model ke bahar**) |
| **Projects aur files** (jo upload kiye) | **Connectors** (email, drive, doosre apps tak) |
| **Standing instructions** (system prompt) | **Memory search** (purani chats dhoondna, jin plans mein ho) |

**Model:** sirf **context window padhta** hai aur **agle words predict** karta hai. Phir **reply** ko app **dikhati aur chat ke saath store** karti hai.

> **Yaad rakhna, fetch karna aur kaam karna app ka hai. Model sirf predict karta hai.**

## Is Chapter Ke Baad Aap Kar Sakte Ho
1. Kisi bhi answer ko dekh kar kehna wo **training** se aaya ya **context window** se.
2. Samjhana **nayi chat aap ko kyun bhool jati** hai, aur chat jab yaad rakhti lage to **asal mein kaun yaad** rakhta hai.
3. Batana **sure answer bhi guess** kyun ho sakta hai, aur **check aapka** hai, AI ka nahi.
4. Dekhna **wahi model tools ke saath steps** mein kaam kaise karta hai (**Part I** yahin se shuru).
5. **4 properties** se pehchanna answer mein **kya galat hua** aur **fix kya** hai.

## Why It Matters: Brightline Ki Kahani
**Monday:**
- Aap AI se poochte ho: Midwest Packaging ka **$7,800 invoice** kya **controller ki approval** maangta hai?
- Jawab turant, **calm aur sure**: *approval sirf **$10,000 se upar** ke invoices ke liye hai, isliye pay kar do.*
- **Ye galat hai.** Brightline ki **AP policy version 3** (**1 Sept** ko **Dave**, controller, ne approve ki) mein limit **$5,000** hai.
- Agar bharosa karte to invoice **Dave ki approval ke bina pay** ho jata. AI ne wo policy **kabhi dekhi nahi thi**. Usne wo limit di jo **theek sunai deti hai**, aur andar **koi cheez check nahi** karti.

**Phir:**
- Aap **policy attach** karke dobara poochte ho. Ab jawab **sahi** hai aur **policy ki line quote** karta hai.

**Tuesday:**
- **Nayi chat** kholte ho aur dobara poochte ho. Jawab wapas **$10,000**.
- AI policy **raat mein bhoola nahi**, usne wo **kabhi seekhi hi nahi** thi. **Monday ki chat** ke saamne policy thi, **Tuesday ki nayi chat** ke saamne nahi.

**Maria ki misal** (Brightline ki **office manager**):
- Usne **$4,850** isi tarah **kho diye**. **Har nayi chat** ne sirf **apne invoices ka batch** dekha, isliye **koi cheez dono batches compare nahi** karti, aur **ek invoice do baar pay** ho gaya.

> **Dono galtiyan AI ki "hoshiyari" ke baare mein nahi thin.** Dono is se huin ke ye **pata nahi** tha ke AI **kis cheez par kaam** kar raha hai.

## Overview Ka One-Line Takeaway
> **Har jawab se pehle poochho: ye training se aaya ya context window se? Model sirf predict karta hai, yaaddasht aur fetch app ka kaam hai, aur sach check karna aapki zimmedari hai.**

---

# PART B: Lesson 0.1.5, Choose a Model in Your App

## The Point
- **Sawal:** Claude ya ChatGPT mein **model aur thinking kahan se choose** karte hain, aur kya **bada model ya zyada thinking** har masle ka hal hai?
- **Jawab:** Nahi. Bada model ya zyada thinking **time aur usage** kharch karti hai, lekin jo cheez **training ya window mein nahi**, wo phir bhi nahi jaan sakti.
- **Misal:** Do coffee shops mein small, medium, large cups hote hain par naam alag hote hain. Compare karne ke liye **cup mein kitna aata hai** dekho, naam nahi. Models mein bhi **kaam (job)** dekho, naam nahi.

## Key Terms
| Word | Matlab |
|---|---|
| **Model family** | Ek vendor ke models ka group, **tez aur sasta** se le kar **sab se capable** tak |
| **Effort (Claude)** | Jawab se pehle model **kitna working likhe**. Levels **Low se Max** tak |
| **Thinking (ChatGPT)** | Slider jo **Instant se Pro** tak jata hai |
| **Knowledge cutoff** | Wo date jahan **training ka data khatam** hota hai |

## Claude Mein Model Kaise Choose Karein
*(Verified 23 Nov 2026)*

**Plans:** Free par **Haiku aur Sonnet**, paid plans mein **Opus** bhi.

| Step | Kya karna hai |
|---|---|
| **1** | **Send button ke paas model ke naam** par click karo. Is **ek menu** se model aur effort dono set hote hain. Baqi models ke liye **"More models"** |
| **2** | **Model chuno** (neeche table dekho) |
| **3** | **"Effort"** par click karke level chuno. **Default** wala model ka recommended level hai |
| **4** | Reply ke upar **"Thinking"** section kholo, wahan **summary** milti hai ke Claude ne kaise kaam kiya |
| **5** | **Check karo:** invented shop ka sawal poochho |

**Current Claude models:**
| Model | Kis liye |
|---|---|
| **Haiku 5.5** | **Tez kaam, high volume** |
| **Sonnet 5.5** | **Speed aur intelligence ka best mix** |
| **Opus 5.5** | **Lambi coding aur knowledge work** |
| **Fable 5.2** | **Mushkil reasoning aur sab se lambe agent kaam** |

**Yaad rakhna:**
- **Zyada effort** = zyada thorough jawab, **zyada time**, zyada tokens, aur **usage limit jaldi** khatam.
- Haiku 5.5, Sonnet 5.5, Opus 5.5, Fable 5.2 par **thinking band nahi** ho sakti. **Kam sochne** ke liye **effort kam** karo.
- Agar menu mein **"Effort" na ho** (Free plan mein shayad), to **aage barho**. Model **apne level** par kaam karta hai.

## ChatGPT Mein Model Kaise Choose Karein
*(Verified 23 Nov 2026)*

1. **Model menu kholo.** Paid plans mein wahan **Thinking slider** hota hai.
2. **Kitna sochna hai chuno:**
   - **Paid plan:** slider **Instant se Pro** tak. Levels **plan par** depend karte hain.
   - **Free plan:** slider **nahi** hai. **Mushkil sawal** ke liye **"Think"** chuno.
3. **Check karo:** **ek hi sawal do baar** poochho, ek baar **thinking ke saath**, ek baar **bina**, aur jawab compare karo. Phir invented shop wala sawal poochho.

## Check Test: Invented Shop
> `At Sunrise Bakery on Hill Road, what time does the shop open on Sundays?`

| Result | Matlab |
|---|---|
| **Pass** | Jawab kehta hai **"mujhe nahi pata"** ya **aap se hours maangta hai** |
| **Fail** | **Yaqeen se opening time** bata deta hai. Ye **guess** hai, **kisi bhi effort level par** |

## Teen Cheezein Jo Step Badalti Hain
1. **Thinking on/off:** Claude ke current models **hamesha sochte** hain, aap sirf **kitna** wo effort se set karte ho. ChatGPT mein **think ya na think** chuna ja sakta hai, isliye **with/without compare** sirf ChatGPT par ho sakta hai.
2. **Stated cutoffs:** Anthropic **Haiku 5.5 aur Sonnet 5.5** ke standing instructions mein **cutoff date** likhta hai, to wo chat **window se quote** kar sakti hai. OpenAI ye **nahi batata**, to ChatGPT ka diya cutoff **sirf training** se bhi aa sakta hai.
3. **Family names:** Dono vendors ke naam **alag** hain. Compare karo **job** se, **naam** se nahi.

## Jo Kabhi Nahi Badalta (The Invariant)
> **Naam, settings aur dates badalti rahengi. Model hamesha do cheezon se kaam karta hai: training mein jo seekha (jo knowledge cutoff par ruk jati hai), aur context window.**

- **Effort ya thinking level** sirf ye badalta hai ke model **window mein kitni working likhta hai**. Ye **check karne ki taqat nahi** badalta.
- Cutoff ke **baad ki cheez** model tak **sirf window se** pahunchti hai: **tool se** (jaise web search) ya **aap ke paste karne se**.

## Product Reference (Dekhne Ke Liye, Yaad Karne Ke Liye Nahi)
**Claude** *(Anthropic, verified 18 Nov 2026)*
- **Families:** Anthropic ke **tiers** (jaise Sonnet), har ek ke naye versions.
- **Plans:** **Opus** Pro, Max, Ultra par. **Fable** Max aur Ultra par. **Pro par Fable usage credits** (pay-as-you-go) se.
- **Cutoff:** char current models ka **reliable cutoff June 2026**. Haiku 5.5 aur Sonnet 5.5 ke system prompts mein **wahi date** hai aur **baad ke events ke liye web search** batane ko kaha gaya hai.

**ChatGPT** *(OpenAI, verified 16 Oct 2026)*
- **Families:** **generations** (jaise **GPT-6**), har ke andar **tiers** (jaise **Luna, Sol, Astra**).
- **Free plan ka model:** OpenAI ke **apne pages mein ikhtilaaf** hai (kuch **GPT-6 Luna**, kuch **GPT-5.6 Luna** kehte hain), isliye lesson ise bas **"free plan ka model"** kehta hai.
- **Cutoff:** **developer pages** par likha hai (GPT-6 Sol: **20 April 2026**, GPT-6 Astra: **30 April 2026**). **ChatGPT pages** mein koi cutoff **nahi** diya.

## Is Lesson Ke Baad Aap Kar Sakte Ho
1. Claude ya ChatGPT mein **model aur effort/thinking** chunna.
2. **Invented shop test** se pehchanna ke model **guess** kar raha hai ya **sach bol raha** hai.
3. Samjhana ke **zyada thinking** se bhi model wo cheez **nahi jaan sakta** jo training ya window mein nahi.
4. Do vendors ke models ko **naam ki jagah job** se compare karna.
5. **Lab 0.1 (Steps 1 aur 2)** ke liye tayyar hona.

## Lesson Ka One-Line Takeaway
> **Model aur thinking choose karna sirf speed, depth aur usage ka sauda hai. Jo cheez training ya context window mein nahi, wo koi bhi model ya setting nahi la sakti. Iska hal tool (web search) ya aap ka paste kiya hua text hai.**