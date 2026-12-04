# Steps 1 to 3: Claude Writes and Grades Its Own Work: Notes

## Step 1: Pehla draft
- Nisha ne Claude mein ek **project** banaya (ek hi conversation, koi special instructions nahi, koi threads nahi).
- Model: **Claude Sonnet 5.5**, "High" setting (yeh tay karti hai ke model sochne mein kitni mehnat kare).
- Prompt: apna introduction, IFRS vs US GAAP ka masla, readers ka zikr, aur do cheezein maangi: (1) book ka concept/description, (2) chapters ka outline.
- **Claude ka jawab:** 2,470 words. Title *The Bilingual Accountant*, market ki description, readers ka table, 25 chapters (3 parts mein), 6 appendices, 5 faislon ke sawal, aur web search se 4 sources.

**Do ahem baatein:**
1. **Claude ne Nisha se ikhtilaf kiya.** Nisha ne likha tha IFRS principle-based aur US GAAP rule-based hai. Claude ne kaha yeh sirf "partly true" hai, kyunke revenue jaise bare areas mein ab dono lagbhag same hain. Ek poora chapter suggest kiya.
2. **Claude ne apni hadd batayi.** Kuch dates web par check ki thin, lekin chapter-wise differences "apne knowledge se" the, aur ICAP se US qualification ka route check nahi kiya tha.

## Human Check 1: Nisha ka control
Grading se pehle Nisha ne draft khud accountant ki nazar se parha ("agar abhi grade karun to us cheez ko grade karungi jo maine maangi hi nahi"). Uske faisle:
- Claude ke 5 sawalon ke jawab: book **IFRS → US GAAP** direction se shuru hogi (uska apna raasta).
- Woh baatein jo bhool gayi thi: personal wajah, aur yeh ke bohat se readers ki English doosri zubaan hai, is liye likhai **saada aur plain**.
- **Scope kam kiya:** sirf preface aur table of contents. "Baqi sab hata do."
- Principles/rules wali correction qabool ki.
- **Ghalti pakri:** Claude ne "inventory" aur "stock" ka jora ulta likha tha. Sahi: IFRS mein "inventories", "stock" British usage hai, aur US mein "stock" ka matlab shares.
- **Official sources** maange: IFRS Foundation, FASB (US GAAP likhta hai), SEC (US stock markets ka regulator).
- Title tay kiya: *The Bilingual Accountant: Moving Between IFRS and US GAAP*.

**Version 2:** 1,531 words, Nisha ki awaaz mein, plain English. Claude ke do chhote sawal (gold medal ka zikr, length) par Nisha ne haan kaha.

## Step 2: Claude khud ko grade karta hai
- Version 2 ko 10 mein se grade karne ko kaha, teen areas mein: **accuracy, quality, ease of understanding**. Strict rehne aur abhi kuch badalne se mana kiya.
- **Yaad rakhein:** yeh grades AI ki apni raaye hain, koi test result nahi. Doosra reviewer alag score de sakta hai.
- **Grades:** accuracy **7**, quality **6.5**, ease **7**.
- Claude ne apni asli ghaltiyan pakri:
  - Ek chapter shayad ghalat US standard ki taraf ishara kar raha tha.
  - "Foreign companies US mein IFRS choose kar sakti hain" sirf kuch companies ke liye sach hai.
  - Ek source 2018 ka tha.
  - Apni likhi line "I am also a gold medalist" par sawal uthaya: kis cheez ka gold medal?
- **Apni hadd:** US GAAP ke **19 references** official **Codification** (ASC database) se check nahi hue the, kyunke woh login ke peeche hai. (ASC = topic numbers, jaise ASC 330 = inventory.)

**Nisha ki do fikrein:**
1. Claude ki salahen aapas mein takrati thin: accuracy ke liye "standard numbers add karo", ease ke liye "lists chhoti karo". Faisla kisi insaan ko karna tha.
2. Claude ka mushkil sawal: jab Nisha abhi ek framework seekh rahi hai, to woh kaise keh sakti hai ke "dono samajhti hoon"?

## Human Check 2: Claude akela kaam kare us se pehle rules
Nisha jaanti thi ke rules ke baghair draft phir barh jayega. Uske rules:
- **Koi naya chapter nahi.** Missing topics maujooda chapters mein jayein.
- Har side ke sirf 2-3 main standards, plus abbreviations ki ek chhoti key.
- Gold medal line ke exact alfaaz.
- Nisha ka daava kam kiya: book "jo maine seekha woh dikhane" ka zariya hai, expert hone ka saboot nahi.
- "Jo check ho sakta hai us par accuracy grade karo, aur jin ASC numbers ko check na kar sako unki list do. Aakhir mein main khud check karungi."
- Phir khud behtar karo, "jab tak har area 9.5 na ho", har round ke baad scores ka table. Rounds ki koi had nahi.

## Step 3: Claude khud ko behtar banata hai
- **3 rounds**, scores **7 / 6.5 / 7 → 9.5 / 9.5 / 9.3** (accuracy / quality / ease).
- Claude **ruk gaya** jabke ease 9.5 se kam thi. Wajah: aakhri gap sirf **asli readers par test** karke bhar sakta tha, jo woh nahi kar sakta. Usne target poora dikhane ke liye apna score nahi barhaya.
- **Version 3:** har abbreviation khola gaya, plain chapter titles, short forms ki key. Unchecked US GAAP numbers **19 se 2** reh gaye (FASB ke published documents se check hue, Codification se nahi). Claude ne yeh bhi kaha ke number confirm karna aur yeh dekhna ke topic chapter se fit hota hai, do alag cheezein hain.
- **Nuqsan:** document phir barh gaya, aur **sources 4 se 9** ho gaye.
- Version 2 se Nisha ne **private notes** rakhe jo kisi AI ko nahi dikhaye, taake baad mein dekh sake ke kaun sa reviewer kya pakarta hai (Exhibit 5).

## Yaad rakhne ke nukte
1. **AI ke andaza lagane se pehle insaan khud parhe** aur faisle kare, warna ghalat cheez grade hoti hai.
2. AI **ikhtilaf** bhi kar sakta hai aur apni **hadd** bhi bata sakta hai (maine kya check nahi kiya).
3. AI ke grades uski apni raaye hain, objective test nahi.
4. **Autonomous loop se pehle rules** tay karo (scope, no new chapters, kya check hoga), warna kaam phailta jata hai.
5. Aakhri check insaan ka: jo AI verify nahi kar sakta uski list maango aur khud check karo.
6. Acha AI apna score barha kar target poora nahi dikhata, ruk kar wajah batata hai.

## Quiz ka jawab
*Nisha ne grading se pehle draft khud kyun parha?* **D:** Kyunke woh aisi cheez grade kar rahi hoti jo usne maangi hi nahi thi.

Agla page "Steps 4 to 6" hai. Chahein to uske notes bhi bana dun.