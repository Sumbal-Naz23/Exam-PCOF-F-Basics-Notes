# Lesson 0.4.4: Reasoning Traps, and Using AI to Check AI (Notes)

## Roz marra ki misaal
Aap kisi shehar mein saal ke us ek hafte mein jate hain jab dhoop nikli hoti hai, aur sab ko kehte hain "wahan ka mausam kamaal hai." Aap ka sample asli tha, lekin **typical nahi** tha.

## Is lesson mein kya seekhna hai
1. Aam reasoning ki ghaltiyan (**traps**).
2. Woh traps jinhein **AI aur bigaad deta hai**.
3. AI ko istemal karke us ke apne jawab ki **kamzoriyan** dhoondna.

**Kyun zaroori hai:** Achhi likhai purani ghaltiyon ko chhupa deti hai. Memo mein kai ghaltiyan mil kar ek bohat bari ghalti ban gayin.

---

## 1. Har reasoning ke 5 bunyadi traps
**Trap** woh reasoning ki ghalti hai jo karna aasan aur pakarna mushkil hai. Memo mein inme se **4** maujood hain.

| # | Trap | Doosra naam | Misaal | Check |
|---|---|---|---|---|
| 1 | Aisa sample jo typical nahi | Unrepresentative sample | Ek ghair-mamooli mahina poore saal ke liye istemal karna | Kya yeh sample normal hai? Is mein kya dobara nahi hoga? |
| 2 | Number bina muqabile ke | Missing denominator | "Humne $3,000 bachaye", lekin kitne mein se? | Kis ke muqabile mein? |
| 3 | Bohat wasee claim | Overgeneralization | Chand cases se "har vendor ko faida" | Kitne cases? Konse? |
| 4 | Zaroorat se zyada exact number | False precision | Rate ke kachche andaze se "$3,522.01 mahana" | Inputs kitne exact hain? |
| 5 | Sirf ek taraf gina | Ignoring the cost side | Bachat gini, laagat nahi | Is ki laagat kya hai? |

## 2. Aur aam traps
- **Do cheezein saath hui to ek ne doosri ko karwaya** (correlation as cause). Naye system ke baad late payments barhin, to kya system wajah hai? Poocho: **saath mein aur kya badla?**
- **Sirf agreement dhoondna** (confirmation bias). Sirf woh sources dhoondna jo aap ki pehli raaye ki taeed karein. Poocho: **jo aap se ikhtilaf rakhta hai woh kya dikhayega?**

## 3. Memo mein kaunse traps the?
Brightline ke invoice export mein September mein **ek invoice $148,500 ka** hai, aise vendor se jo discount nahi deta. Yeh mahine ka **84%** hai. Treasury note ke mutabiq yeh leased equipment kharidne ki **ek baar ki payment** hai, aisi koi aur planned nahi.

Memo ne September ko **12 se zarb** diya, jabke 84% ek aisi invoice hai jo dobara nahi aayegi.

| Trap | Memo mein kya hua |
|---|---|
| **Trap 1** | Saalana number ek aisi invoice par bana jo dobara nahi aayegi |
| **Trap 3** | Memo ne har vendor par 2% lagaya. Saat mein se sirf **4** vendors discount dete hain, aur un mein se 2 sirf **1%** |
| **Trap 4** | Mahana bachat paise tak exact di, jabke woh kachche andaze se thi |
| **Trap 5** | Memo kehta hai jaldi payment ka kuch kharch nahi, lekin jaldi payment ka matlab **9% par udhaar** ho sakta hai |

Lab mein invoice data se asal number nikalna hai, jo memo ke number ka sirf ek chhota hissa hai.

---

## 4. Woh traps jinhein AI aur bigaadta hai

| Trap | Doosra naam | AI isey kyun bigaadta hai | Check |
|---|---|---|---|
| Achhi likhai ko sach samajhna | Fluency as truth | Saaf, pur-aitmaad likhai bharosemand lagti hai | **Evidence** ko judge karo, likhai ko nahi |
| Machine par apne se zyada bharosa | Automation bias | Log machine ke jawab ko apne shak se zyada maante hain | Shak ho to **check karo** |
| Pehle jawab par atke rehna | Anchoring | Pehla draft har tabdeeli ko shape karta hai | Naye chat mein dobara poocho, ya pehle doosre options maango |
| AI ka aap se sahmat hona | Sycophancy | Aap ke alfaaz uska nateeja ban jate hain | **Neutral** sawal poocho, aur khilaf dalil maango |
| Ghadha hua support | Hallucination | Number ya citation asli lagta hai lekin peeche kuch nahi | Source maango aur **khol kar dekho** |
| Aam jawab | Generic output | AI aap ki sorat-e-haal nahi jaanta, aam baat karta hai | "Is mein hamare case ka kya chhoot gaya?" |

> **Yaad rakho:** Naam jaanne se trap notice karne mein madad milti hai, lekin **bachata sirf check karna hai.**

---

## 5. AI se AI ko check karwana

Ana ne memo naye chat mein paste karke kaha: *"Is recommendation ke ghalat hone ki teen sab se mazboot wajahein batao. Har ek ke liye batao kaunsa data jawab dega."* Jawab mein teen cheezein aayin: ek mahine ka sample, vendors ke alag discount rates, aur cash ki laagat.

**Kaam aane wali requests:**
1. **Sab se mazboot objection maango.** Jaan boojh kar objections maangne ko **red-teaming** kehte hain.
2. **Naya chat kholo.** Naye chat mein aap ke pehle alfaaz nahi hote, is liye AI apne pehle jawab par nahi atkta.
3. **Poocho AI kya nahi jaan sakta:** *"Jo maine diya us se aap kya nahi jaan sakte the?"* Aksar jawab bata deta hai ke aap ko kaunsa data check karna hai.
4. **Do models compare karo** (jaise Nisha ne Case 1 mein kiya). Claude aur ChatGPT se wahi neutral sawal poocho aur dono jawab teen tarah parho:
   - Jahan **dono agree** hon, wahan pehle dekho.
   - Jahan **ikhtilaf** ho, wahan check karne ko kuch mila.
   - Phir poocho **dono mein kya ghaayab hai.** Wahi jagah hai jahan aap ka apna ilm sab se zyada kaam aata hai.

## 6. Hadood (Limits)
- **Do models ka agree karna evidence nahi.** Dono ne bohat sa ek jaisa text parha hota hai, to ek hi ghalti share kar sakte hain.
- AI ka **objection ek point hai check karne ka**, abhi fact nahi. Data se mila kar dekho.
- AI **kisi bhi side ke liye achha argue** kar sakta hai. Agar dono taraf mazboot lagein to sawal abhi khula hai, yeh nahi batata ke sahi kaun hai.
- Usi chat mein **"Are you sure?"** poochne par AI apna jawab dohra sakta hai, ya aap ko khush karne ke liye badal sakta hai. **Dono check nahi hain.**

**Aage kitaab mein:** Part III mein AI workers ek doosre ka kaam khud check karte hain, aur wahan bhi yahi hadood lagu hoti hain.

---

## Quick revision
- **5 bunyadi traps:** unrepresentative sample, missing denominator, overgeneralization, false precision, ignoring cost side.
- **Do aur:** correlation as cause, confirmation bias.
- **AI wale traps:** fluency as truth, automation bias, anchoring, sycophancy, hallucination, generic output.
- AI se check karwane ke liye: **strongest objection**, **naya chat**, "kya nahi jaan sakte", **do models**.
- Do models ka agree karna ya "Are you sure?" **check nahi** hai.
- AI ki objection ko **data se verify** karo.

Page ke quiz ka pehla sawal: *September saalana andaze ke liye bura mahina kyun hai?* Jawab: **is ka zyada hissa ek aisi invoice hai jo dobara nahi aayegi.**

Chahein to 0.4.5 (Deciding, and explaining why) ke notes bhi bana doon.