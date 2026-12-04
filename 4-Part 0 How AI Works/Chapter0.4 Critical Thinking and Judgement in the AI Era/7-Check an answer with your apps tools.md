# Lesson 0.4.7: Check an Answer with Your App's Tools — Notes

**Source:** Part 0 (How AI Works), Chapter 0.4: Critical Thinking and Judgment in the AI Era, AI Agent Factory
**Pichla page:** 0.4.6 Delegate the work, keep the judgment | **Agla page:** Lab 0.4: The discount memo

> **Note:** Aap ne 0.4.3 se 0.4.6 abhi share nahi kiye, isliye in ke notes baqi hain. Is lesson mein un lessons ke hawale aate hain (0.4.3 ka "code se number nikalna", 0.4.6 ka "judgment apne paas rakhna"), lekin unki tafseel yahan se confirm nahi hoti.

## 1. Lesson ka Maqsad

**Kya seekhoge:**
- Jawab **check karne wale features** aap ke apne app mein **kahan** hain (Claude, ChatGPT ya open-source tool), taake **Lab 0.4** mein use kar sako
- Woh **ek farq** jo aap ke kaam karne ka tareeqa badal deta hai

**Kyun zaroori hai:** **Checkpoint har tool par wohi hai** (0.4.2). Lekin **kuch tools apne sources aur soch dikhate hain, kuch nahi.**

### Roz-marra ki Misaal (Teen Kitchens)
- Teeno kitchens mein **ek hi recipe** pak sakti hai
- Lekin **ovens mukhtalif** hain, isliye **shuru karne se pehle controls dhoondo**

> **Note:** Page par steps **dated reference** hain: **"As verified 23 November 2026"**. Features aur buttons ki jagah **badal sakti hai**, isliye app kholo aur is ke sath dekho.

## 2. Poora Lesson Ek Nazar Mein (Diagram)

```mermaid
flowchart TB
  CP["Checkpoint (0.4.2): har tool par wohi"]
  CP --> CL["Claude"]
  CP --> CG["ChatGPT"]
  CP --> OS["Open source (Ollama)"]
  CL --> C1["Thinking section parho"]
  CL --> C2["Web search + sources"]
  CL --> C3["Real file + code"]
  CL --> C4["Fresh answer (naya chat / incognito / doosra model)"]
  CG --> G1["Deep research + sources"]
  CG --> G2["Real file + code"]
  CG --> G3["Temporary chat (Unpersonalized)"]
  OS --> O1["Local model chalao"]
  OS --> O2["Doosra model, second opinion"]
  C4 --> P["Pass: asal source ya file mein woh line mili"]
  G3 --> P
  O2 --> P
```

## 3. Claude ke Steps

**Note:** Jis project mein **bohat si files** hon, uske liye **paid plan** chahiye: Claude **project ki files mein se zaroori hisse dhoondta hai**. **Free plan** par file ko **seedha chat mein attach** karo.

| # | Step | Kaise |
|---|---|---|
| **1** | **"Thinking" section kholo** | Jawab ke upar **"Thinking"** par click karo, Claude ke **soch ka khulasa** parho. **Isay saboot nahi, check karne wala draft** samjho: nazar aane wali thinking se **truth-checker nahi judta** (0.1.3). Claude ke **maujooda models par thinking band nahi** ho sakti (0.1.5). Zyada thinking ke liye **send button ke paas model ke naam** par click karo aur **zyada "Effort"** chuno |
| **2** | **Web search on karo aur sources maango** | Chat window ke **neeche baayein "+"** par click karke **"Web search"** chuno. **Checkmark** dikhe to on hai. **Naye Claude experience** wale accounts mein (jahan chat aur tasks ek hi conversation hain) **koi switch nahi**: Claude **zaroorat par khud search** karta hai. **Web search ke har jawab mein citations** hote hain |
| **3** | **Har source kholo** | Dekho ke **maujood hai** aur **wahi kehta hai jo jawab ne claim kiya**. Agar source **maujood nahi** ya **kuch aur kehta hai** to claim ko **"unsupported"** samjho jab tak **kahin aur check na kar lo** |
| **4** | **Asal data do** | **Jis file ke baare mein claim hai** woh attach karo (jaise spreadsheet jo **`.csv`** ki tarah save ho), aur **code use karne** ko kaho |
| **5** | **Naya jawab lo** | **Naya chat** kholo taake AI **apne pehle jawab par na tike**, aur **file dobara attach** karo (naye chat mein file nahi hoti). Memory bhi hataane ke liye **incognito chat**: project ke bahar naye chat mein **upar daayein kone ka ghost icon**. Incognito chat **Claude ki memory use nahi** karta. Ya **model ka naam** click karke **doosra model** chuno aur jawab compare karo |
| **6** | **Check karo kaam hua** | Woh **ek claim** chuno jis par **aap ka faisla** tikta hai. **Pass** = ek aisi **line jo aap ne khuli hui source ya asal file mein dhoondi** aur woh yeh **kehti hai**. Na mile to claim **unsupported** |

**Claude ka Step 2 ka sample prompt:**
```
Give me three published sources on how much water an adult should drink each day.
```

**Claude ka Step 4 ka sample prompt:**
```
Use code on this file, not your memory, and show me the rows you used. What do the amounts dated in March add up to?
```

## 4. ChatGPT ke Steps

**Note:** **Deep research ka mahana allowance** plan par depend karta hai. **App mein ek counter** dikhata hai kitne tasks baaqi hain.

| # | Step | Kaise |
|---|---|---|
| **1** | **Deep research shuru karo, sources maango** | Message box mein **`/Deepresearch`** type karo, ya **tools menu (+)** ya **sidebar** se **Deep research** chuno. Report **citations ya source links** ke sath aati hai. **OpenAI ke jin pages ka hawala diya gaya** woh yeh **nahi batate** ke ChatGPT apni **reasoning dikhata hai ya nahi**, isliye **sources check karo, reasoning nahi** |
| **2** | **Har source kholo** | Wohi usool: **maujood hai aur wahi kehta hai?** Warna **"unsupported"** |
| **3** | **Asal data do** | **File chat mein attach** karo. Ya sidebar mein **New project** chuno aur wahan file daalo, taake **project ke har chat** mein file ho. **Code use karne** ko kaho |
| **4** | **Naya jawab lo** | **Naya chat** kholo, **Temporary** chuno, aur **pehle message se pehle "Unpersonalized"** chuno. App mein **Temporary ek dashed circle** hai, naye chat ke **upar daayein**. **Personalized temporary chat** phir bhi **aap ki saved memories aur custom instructions** use kar sakta hai. **Unpersonalized dono nahi** karta. **Chat shuru hone ke baad badal nahi sakte**, aur chat **history mein save nahi** hota. **File dobara attach karo** |
| **5** | **Check karo kaam hua** | Wohi pass ka usool: **khuli hui source ya asal file mein ek line** jo claim kehti ho. Na mile to **unsupported** |

## 5. Open Source (Ollama) ke Steps

| # | Step | Kaise |
|---|---|---|
| **1** | **Ollama install karo** | **Ollama ki apni site** se, **macOS, Windows ya Linux** ke liye. **Models sirf wahin se** download karo |
| **2** | **Model chalao** | App kholo aur **local model** chuno. Agar **terminal** (jahan commands type karte hain) use karte ho to **`ollama run gemma4:e2b`** type karo: Ollama model download karta hai aur **aap ke computer par chat shuru** karta hai. **`/bye`** se bahar niklo |
| **3** | **Wohi sawal poochho** | Ollama model **aap ke apne computer** par chalata hai, isliye **ek hi sawal doosre model se** poochh kar **second opinion** le sakte ho |
| **4** | **Check karo kaun sa kism chal raha hai** | Banane walon ke mutabiq **local model chalane par** woh aap ke **prompts ya data nahi dekhte**. Yeh sirf **local models** ke liye sach hai: Ollama **cloud models** bhi deta hai, jo **prompts apne servers ko bhejte** hain. Setup mein **local model chuno**, cloud models ke liye sign in na karo. Ollama ka **local-only mode** bhi hai, jise **FAQ** mein on karna bataya gaya hai |
| **5** | **Check karo kaam hua** | Jahan **do jawab mukhtalif** hon, claim ko **asal file** se check karo. **Chhote local models zyada ghalti** karte hain. Inhein **second opinion** ki tarah use karo, **aakhri judge nahi** |

## 6. Teeno Tools ka Mukabla

| | **Claude** | **ChatGPT** | **Ollama (open source)** |
|---|---|---|---|
| **Soch dikhata hai?** | Haan, **"Thinking" section** | Page nahi batata, **sources check karo** | Local model par dikhne ka zikr nahi |
| **Sources ka tareeqa** | **Web search**, har jawab mein **citations** | **Deep research**, report mein **citations/links** | **Nahi** (apne aap sources nahi) |
| **Asal file + code** | File attach + **"use code"** | File attach (ya **project**) + **"use code"** | Page ke steps mein nahi |
| **Fresh answer** | Naya chat, **incognito (ghost icon)**, ya **doosra model** | **Temporary + Unpersonalized** | **Doosra model**, second opinion |
| **Memory se bachna** | **Incognito chat** | **Unpersonalized** temporary chat | Local model aap ke computer par |
| **Privacy ka note** | | Personalized temporary memory use kar sakta hai | **Local = prompts nahi dekhte. Cloud models = prompts servers par jate hain** |
| **Plan ki shart** | Bohat files wale project ke liye **paid plan**; Free par file seedha attach | Deep research ka **mahana allowance** | Free app, **local model** |

## 7. Ek Farq Jo Kaam Badal Deta Hai

> ### ⚠️ Important Note
> **Kya tool aap ko sources aur soch dikhata hai jo aap inspect kar sako?**
> **Agar nahi, to har claim ko "unsupported" samjho jab tak aap usay kahin aur check na karo.**

## 8. Jo Har Tool Par Wohi Rehta Hai

1. **Achhi likhi hui jawab sirf draft hai.** Isay check karna aap ka kaam hai (0.4.1)
2. **Jis number par faisla tikta hai, woh asal file par chalaye gaye code se aana chahiye**, aur phir aap usay check karo (0.4.3)

## 9. Lab 0.4 mein Yeh Steps Kahan Use Honge

| Lab step | Is lesson ka kaun sa hissa |
|---|---|
| **Step 4**: numbers ko file se check karo | **File aur code** |
| **Step 6**: AI se memo ke khilaf dalil do | **Doosra jawab** (fresh answer) |
| **Step 7**: kya alfaaz badalne se jawab badalta hai | **Memory ke baghair chat** |
| **If you want more** | **Sources** |

Lab **Claude ya ChatGPT** mein chalta hai.

## 10. Page ke Quiz ka Jawab (Question 1 / 6)

**Sawal:** Ek tool aap ko model ki **soch (thinking) dikhata hai**. Aap isay **kaise** treat karoge?
**Sahi jawab: A.** **Soch ke draft ki tarah jisay check karna hai.**

(B "naya data use hua" ka sign nahi, C "jawab sahi hone ka saboot" nahi, D "private notes jinhein chhor do" nahi.)

*Quiz mein 6 sawal hain, sirf pehla nazar aaya. Baqi ke liye "Check yourself" page share karo.*

## 11. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| **Maqsad** | Jawab check karne wale features **apne app mein dhoondna** |
| **Verified date** | **23 November 2026** (buttons badal sakte hain) |
| **Checkpoint** | **Har tool par wohi** (0.4.2) |
| **Asal farq** | Tool **sources aur soch dikhata hai ya nahi** |
| **Agar nahi dikhata** | Har claim **unsupported** jab tak kahin aur check na ho |
| **Claude: Thinking** | **Draft** hai, saboot nahi. Zyada ke liye **Effort** badhao |
| **Claude: Web search** | **"+" menu**, har jawab mein **citations** |
| **Claude: fresh answer** | **Naya chat**, **incognito (ghost icon)** ya **doosra model** |
| **ChatGPT: sources** | **`/Deepresearch`**, report mein citations |
| **ChatGPT: fresh answer** | **Temporary + Unpersonalized** (shuru mein chuno, baad mein badal nahi sakte) |
| **ChatGPT: project** | **New project**, taake har chat mein file ho |
| **Ollama** | Local model, **second opinion**, **cloud models prompts bhejte hain** |
| **Chhote local models** | **Zyada ghalti**, aakhri judge nahi |
| **File dobara attach** | **Naye chat mein file nahi hoti** |
| **Pass ka usool** | **Khuli source ya asal file mein ek line** jo claim kehti ho |
| **Source na mile** | Claim **unsupported** |
| **Number ka usool** | **Asal file par code**, phir aap check karo |
| **Prompt (sources)** | *"Give me three published sources on how much water an adult should drink each day."* |
| **Prompt (data)** | *"Use code on this file, not your memory, and show me the rows you used..."* |

## 12. Is Lesson se Seekhne Wali Baatein

1. **Recipe wohi, oven alag.** Checkpoint ek hai, lekin har tool mein uske controls ki jagah mukhtalif hai.
2. **Dikhne wali soch bhi sirf draft hai.** "Thinking" parhna check karne ki madad hai, saboot nahi.
3. **Source kholna lazmi hai.** Citation ka hona kafi nahi: wahi source kholo aur dekho ke woh wohi kehta hai ya nahi.
4. **Number ke liye code aur asal file.** "Yaad se" ya andaze se nahi.
5. **Fresh answer ke liye memory se bhi bacho.** Naya chat kafi nahi ho sakta agar tool aap ki purani memory use kare, isliye incognito ya Unpersonalized.
6. **Privacy ka khayal.** Local model aur cloud model mein farq hai: cloud models prompts bhejte hain.

Agla page *Lab 0.4: The discount memo* hai. Share karo to uske notes bhi isi style mein bana dunga, aur agar chaho to 0.4.3 se 0.4.6 ke notes bhi bana dunga.