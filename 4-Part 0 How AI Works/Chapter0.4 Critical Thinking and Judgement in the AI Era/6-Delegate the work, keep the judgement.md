# Lesson 0.4.6: Delegate the Work, Keep the Judgment (Notes)

## Roz marra ki misaal
Jo log hamesha GPS ki hidayat par chalte hain woh sarkon ko seekhna chhor dete hain. Masla tab tak nahi hota jab tak signal chala na jaye, aur woh us ilaqe mein ho jahan se woh sau baar guzre hon.

## Is lesson mein kya seekhna hai
1. Woh **teen stages** jin se log AI ko judge karna chhor dete hain.
2. Ab tak ki **research** kya dikhati hai.
3. Woh **aadatein** jo aap ka judgment mazboot rakhti hain.

**Kyun zaroori hai:** Is chapter ki skills ko mashq chahiye. Shuruaati research dikhati hai jab log AI ko sochne dete hain to kya hota hai.

---

## 1. Teen stages

Addy Osmani (Anthropic mein Claude Code par kaam karte hain) ne bataya ke log kis tarah AI ke kaam ko judge karna chhor dete hain. Aakhri stage ka naam **cognitive surrender** Wharton School ke Steven Shaw aur Gideon Nave ka hai.

| Stage | Kya hota hai | Kaise pehchanein (book ka test) |
|---|---|---|
| **Offloading** | AI kaam karta hai, nateeja phir bhi aap ka hai aur aap check karte hain | Aap bata sakte hain **aap ne kya check kiya** |
| **Deferral** | Aap AI ka output **bina shak** ke maan lete hain | Aap check ka naam le sakte hain, lekin **karte nahi** |
| **Surrender** | AI ka jawab hi aap ka jawab ban jata hai | Aap **bata hi nahi sakte** ke aap kya check karte |

**Goal Offloading hai. Surrender failure hai.**

**Dave kis stage mein tha?** Woh memo bina check kiye aage bhejne wala tha. Lekin woh controller hai. Ana poochti to woh checks ginwa sakta tha: vendor terms, September ke invoices, udhaar ki laagat. Woh check kar sakta tha, magar karne wala nahi tha. Yeh **Deferral** hai. Agar aadat ban jaye to teesra stage aata hai.

---

## 2. Research kya dikhati hai? (2026 ki do studies)

### Shaw aur Nave (Wharton)
- Teen experiments, kul takreeban **1,400** log. Har ek ne logic puzzles hal kiye. Ek chatbot ko chupke se set kiya gaya tha ke kuch puzzles par sahi jawab de aur kuch par **pur-aitmaad ghalat** jawab.
- Pehla experiment (440 log):

| Halat | Sahi jawab |
|---|---|
| Akele | takreeban **46%** |
| Sahi chatbot ke saath | takreeban **71%** |
| Ghalat chatbot ke saath | takreeban **31%** |

- Ghalat chatbot walon ka score **akele kaam karne walon se bhi kam** tha.
- Jab log chat kholte aur salah ghalat hoti, to woh takreeban **80%** dafa us par chale, aur phir bhi **zyada confident** mehsoos karte.
- **Teesre experiment** mein jin ko sahi jawab par chhota inaam mila aur turant pata chalta ke sahi hain ya nahi, unhon ne ghalat salah **dugni dafa** radd ki: **42%** muqabla **20%**. **Feedback madad karta hai.**

### Anthropic ki study
- **52 engineers** jo ek naya coding tool seekh rahe the. Baad ke quiz mein:
  - AI istemal karne wale: ausat **50%**
  - Khud code likhne wale: ausat **67%**
- AI wale group ke andar, jinhon ne AI se **sawal poochhe aur wazahat li** unka score us se **bohat behtar** tha jinhon ne **poora task AI ko de diya.**

**Note:** Kisi study ne saalon tak logon ko follow nahi kiya, is liye lambe arse ki skill ka nuqsan abhi **khatra hai, napa hua fact nahi.** Lekin jis ne skill banayi hi nahi, woh AI ke ghalat hone par us skill ko istemal nahi kar sakta.

---

## 3. Apna judgment mazboot rakhna

### AI ko kya do, kya rakho?
- **AI ko do:** chhote faislay jahan ghalti ki laagat kam ho (jaise teen milte-julte hotels mein se chunna).
- **Khud rakho:** jahan ghalti mehngi ho (jaise payment policy).
- Yeh 0.4.5 ka usool hai, aap ki apni tawajjuh par lagaya hua.
- **Kaam** aur kaafi hadd tak **checking** AI ko de sakte hain, **zimmedari nahi.** Osmani ke alfaaz mein: *"a human has to take responsibility."*

### AI ki report kaise parhein?
1. Pehle dekho AI ne **asal mein kya kiya aur banaya**: file, number, test ka nateeja, ya **log** (jo hua uska record).
2. **Uske baad** uska khulasa parho. Khulase aksar evidence se zyada kamyab lagte hain.
3. **"Checked" ka matlab kaam shuru hone se pehle** tay karo, nateeja dekhne ke baad nahi.

### Skill mazboot rakhne ki aadatein
| Aadat | Matlab |
|---|---|
| **Pehle socho, phir poochho** | AI se poochne se pehle apna chhota jawab likho. Apne aur AI ke jawab ke farq se seekhte ho |
| **Calculate karne se pehle andaza lagao** | Pehle "takreeban 40 invoices" kaho, phir ginte hue 43 nikle. Farq bara ho to dono mein se ek ghalat hai |
| **Wapas samjhao** | Apne alfaaz mein samjha nahi sakte to abhi seekha nahi |
| **Apna reaction notice karo** | Maanne ya radd karne se pehle poocho: mujh par kya asar hua? Kya assume kar raha hoon? Aur kya sach ho sakta hai? Apni soch ke baare mein sochna **metacognition** hai. Sab se chhota sawal: *main AI ke saath soch raha hoon, ya AI mere liye soch raha hai?* |
| **Logon se baat karo** | Faisle se pehle colleague se baat karo. Jo insaan aap ki sorat-e-haal jaanta hai woh woh cheezein dekhta hai jo AI nahi dekh sakta |
| **Chuno kaunsi skills chhorni hain** | Un skills ki list banao jo ab istemal nahi hotein. Soch samajh kar tay karo ke kaunsi AI sambhale |

### Teams ke liye
- Log wahi mashq karte hain jo **napa jata hai.** Agar team sirf **raftaar aur miqdar** gine to checkpoint sab se pehle chhootta hai.
- **Checking ko kaam ka hissa gino:** kya check hua, aur us ne kya pakra.

**AI kam istemal karna jawab nahi hai. Poora istemal karo, aur judgment apne paas rakho.**

---

## Quick revision
- **Teen stages:** Offloading (check karte ho) → Deferral (check kar sakte ho par karte nahi) → Surrender (bata hi nahi sakte kya check karte).
- Test: *"Main bata sakta hoon main ne kya check kiya?"*
- Ghalat AI ke saath log akele se bhi **bure** (31% vs 46%), aur ~80% dafa us par chalte hain.
- **Feedback** se ghalat salah radd karna dugna ho gaya (42% vs 20%).
- Sawal poochhne aur samajhne wale AI users, poora task dene walon se behtar seekhte hain.
- **Kaam do, zimmedari nahi.**
- Pehle **asal output/log** dekho, khulasa baad mein.
- Aadatein: **pehle socho, andaza lagao, wapas samjhao, apna reaction dekho, logon se baat karo, skills soch kar chhodo.**

Page ke quiz ka pehla sawal: *Aap AI reports approve karte hain lekin bata nahi sakte ke kya check karte. Konsa stage?* Jawab: **Surrender.**

Baaqi rehta hai 0.4.7 (Check an answer with your app's tools) aur Lab 0.4. Chahein to un ke notes bhi bana doon.