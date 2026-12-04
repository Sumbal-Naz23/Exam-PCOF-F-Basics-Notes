# Lesson 0.4.3: Claims, Evidence and Assumptions (Notes)

## Roz marra ki misaal
Dukaan kehti hai "naye phone ki battery do din chalti hai." Yeh **claim** hai. Test report jo aap parh sakein, ya do din ka apna istemal, **evidence** hai.

## Is lesson mein kya seekhna hai
1. Claim ki **kism** pehchanna.
2. Uska **evidence status** tay karna.
3. **Source** ko parakhna.
4. Jawab aur sawal, dono mein chhupi **assumptions** dhoondna.

**Kyun zaroori hai:** AI ka jawab facts, andaazay aur opinions ko ek hi confident awaaz mein mila deta hai. Unhein alag aap ko khud karna hai.

---

## 1. Claims aur Evidence

- **Claim:** woh baat jo koi aap se manwana chahta hai.
- **Evidence:** maanne ki wajah. Yaani data jo aap dekh sakein, source jo kholein, ya hisaab jo dohra sakein.
- Achha output har ahem claim ka evidence deta hai. Khoobsurat likha hua output aksar nahi deta.

### Sawal 1: Claim ki kism kya hai?

| Kism | Kya kehta hai | Memo ki misaal |
|---|---|---|
| **Fact** | Kya sach hai ya tha | "Brightline jaise zyada-tar distributors har discount lete hain." |
| **Prediction** | Kya hoga | "Saaton vendors ke saath rishte behtar honge." |
| **Cause** | Kyun hua ya hoga | "Vendors jaldi payment pasand karte hain, is liye rishte behtar honge." |
| **Value** | Achha hai ya bura | "Bachat bari hai." |
| **Recommendation** | Kya karna chahiye | "Brightline ko har early-payment discount lena chahiye." |

- Fact, prediction aur cause ko **evidence se test** kiya ja sakta hai.
- Value aur recommendation inhi par **depend** karte hain.
- Recommendation check karni ho to uske neeche ke facts aur predictions check karo.

### Sawal 2: Evidence status kya hai?

| Status | Matlab | Kya karna hai |
|---|---|---|
| **Supported** | Aap ne evidence dekha hai | Istemal karo aur batao evidence kahan hai |
| **Not supported** | Abhi tak evidence nahi diya gaya | Unknown samjho, evidence maango ya dhoondo |
| **Contradicted** | Evidence kuch aur kehta hai | Mat istemal karo, batao evidence kya dikhata hai |
| **Uncertain** | Evidence abhi faisla nahi karta | Kaho aisa hai aur woh check batao jo faisla karega |

### Memo ke 4 claims ki misaal

| Claim | Kism | Status |
|---|---|---|
| Q3 invoices saat vendors se hain | Fact | **Supported**, invoice file mein saat hain |
| "Zyada-tar distributors har discount lete hain" | Fact | **Not supported**, memo koi source nahi deta |
| "20 din pehle payment se Brightline ka kuch kharch nahi hota" | Fact | **Contradicted**, treasury note kehta hai kuch early payments ke liye 9% saalana line of credit lagegi |
| "September mein Brightline ne vendors ko $176,100.25 diye" | Fact | Lab mein check hoga, dekho file asal mein kya dikhati hai |

**Yaad rakho:** Teesra claim opinion jaisa lagta hai, lekin woh **test hone wala fact** hai. Bohat se opinion-jaise claims asal mein facts hote hain jinka evidence check hona baaqi hota hai.

**Tip:** AI se poocho: *"Is mein evidence kya hai aur aap ki apni raaye kya hai?"* Phir jo hissay woh evidence kahe, unhein check karo.

---

## 2. Kya citation kaafi hai?
**Nahi.** Citation do cheezein kehti hai: source maujood hai, aur source yeh kehta hai. **Dono ko source khol kar check karo.**

**Source ki taqat:**
1. **Sab se mazboot:** asal record (invoice export, vendor ki signed terms)
2. **Kamzor:** record ka khulasa (AI summary, news article)
3. **Sab se kamzor:** koi source nahi ("Zyada-tar companies aisa karti hain")

**Taareekh bhi dekho:**
- Source asli ho kar bhi purana ho sakta hai. Prices, laws, features aur vendor terms badalte hain.
- AI ka ek **cutoff date** hota hai, is liye woh purane facts ko aaj ka bata sakta hai.
- Poocho: *"Yeh kab sach tha?"* Agar jawab aaj ke facts par depend karta hai to **web search on** karo aur diye gaye sources kholo.
- AI ne search nahi kiya to jawab ko cutoff se pehle ki malumat samjho.

## 3. Kya AI khud ek source hai?
- **Mazboot nahi.** AI doosre text se seekha hua dohrata hai aur asal source ko ghalat bhi bayan kar sakta hai.
- AI ko **asal document dhoondne** ke liye istemal karo, phir asal ko khud parho aur usi ko cite karo.
- AI ka summary bhi document ke baare mein ek **claim** hai. Faisla us par depend ho to asal ka woh hissa khud parho.

## 4. Jawab mein jo cheezein *nahi* hain
- Unhein bhi check karo: **Kya ghaayab hai?** Konse vendors, mahine, kharche ya log zikr nahi hue?
- Memo mein **qarz ki laagat** ka zikr hi nahi tha.
- Ghaayab fact har jumle ko check karke nahi milta, use **jaan boojh kar dhoondna** parta hai.

## 5. Hisaab kaun karta hai?
- **Code karta hai, chat ki memory nahi.**
- Jo model yaaddasht se jawab deta hai woh number ka *andaza* lagata hai, jo ghalat ho sakta hai. Code chalane par number *calculate* hota hai.
- Jis number par faisla ho, AI se kaho ke asal file par code chalaye aur **istemal hui rows dikhaye**. Phir ek number khud file se mila lo.
- Steps dikhane par bhi koi step ghalat ho sakta hai.

---

## 6. Assumptions aur Framing

**Assumption:** woh cheez jo jawab ke sahi hone ke liye sach honi chahiye, lekin kisi ne usay kaha ya check nahi kiya.

### Assumptions kahan chhupti hain?
- **Jawab mein:** memo ke liye do cheezein sach honi chahiye jo likhi nahi gayin: *har vendor discount deta hai* aur *September ek aam mahina hai.* Dono sach nahi. Teesri cheez ("jaldi payment ka kuch kharch nahi") likhi hui hai, is liye woh claim hai, aur upar dekha ke woh contradicted hai.
- **Sawal mein:** Dave ne AI se "confirm" karne ko kaha. AI models poochne wale se **sahmat hone ka rujhan** rakhte hain. Isey **sycophancy** kehte hain (Chapter 0.1). "Confirm that..." se shuru hone wala sawal AI ko "haan" ki taraf dhakel sakta hai. "Should we...?" na ka imkaan bhi rakhta hai. Sawal ke alfaaz ka tareeqa **framing** kehlata hai.

### Assumptions kaise dhoondein?
- Argument ke har step par poocho: *"Yeh sach hone ke liye aur kya sach hona chahiye?"*
- Jawabon ki list likho aur check karo. Har faisle mein kuch assumptions hoti hain. **Khatarnak woh hain jo kisi ne notice nahi ki.**
- AI se bhi poocho: *"Aap ne kya assumptions ki? Ab ulte nuqta-e-nazar se jawab do."* Uski list shuruaat hai, jo assumptions usne nahi dekhin woh aap jodein.

### Neutral sawal kaise poochein?
1. **Faisla maango, confirmation nahi:** "Kya hum har early-payment discount lein? Kin vendors ke liye aur kyun?"
2. **Dono taraf maango:** "Haq aur khilaf mein sab se mazboot dalail do."
3. **Jo nahi pata woh batao:** "Humne check nahi kiya ke cash hai ya nahi. Is se jawab kaise badlega?"

Neutral sawal se neutral jawab ka imkaan barhta hai, phir bhi jawab aap ko check karna hai.

---

## Quick revision
- **Claim ki 5 kismein:** Fact, Prediction, Cause, Value, Recommendation.
- **4 evidence status:** Supported, Not supported, Contradicted, Uncertain.
- **Source ki taqat:** asal record > khulasa > koi source nahi.
- Citation khol kar dekho, **taareekh** bhi dekho.
- AI ko source nahi, **asal source tak pahunchne ka zariya** samjho.
- **Jo ghaayab hai** use bhi dhoondo.
- Ahem numbers ke liye **code chalwao** aur ek number khud check karo.
- **Assumptions** ko likh kar check karo, aur sawal ko **"confirm"** ke bajaye **neutral** rakho.

Page par 9 sawalon ka quiz hai. Pehla sawal: *"Zyada-tar distributors har discount lete hain" ka evidence status kya hai?* Jawab: **Not supported**, jab tak koi evidence na de.

Chahein to isi chapter ke baaqi lessons (0.4.1, 0.4.2, 0.4.4 se aage) ke notes bhi bana doon.