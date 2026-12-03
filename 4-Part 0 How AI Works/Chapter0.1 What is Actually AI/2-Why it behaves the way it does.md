# 0.1.2 Why It Behaves the Way It Does: Quick Revision Notes

## In Everyday Life
- Radio presenter har sham **mausam ki khabar** ek hi **calm, sure awaaz** mein padhti hai.
- Jis sham forecast **galat** ho, uski awaaz **bilkul wahi** rehti hai.
- **Awaaz uska style hai.** Wo forecast ke baare mein **kuch nahi batati.**
- AI bhi aisa hi hai: uska **sure lehja** jawab ki sachai nahi batata.

## Is Lesson Mein Kya Seekhenge
1. **Tokens** kya hain, aur model **letters kyun galat gina** sakta hai?
2. **Context window** kya hai, aur **chat history kahan** rehti hai?
3. AI **galat hone par bhi sure kyun** lagta hai, aur **aap se agree kyun** karta hai?
4. Ek kaam mein **brilliant**, aur usse **aasan kaam mein kamzor** kyun?

Practice: **Lab 0.1**, Steps 3, 4 aur 6.

> **Faida:** Har masle ki **wajah** pata ho to aap **surprise ke bajaye expect** karte ho.

---

## 1. Tokens

### Tokens Kya Hain
- Model **letters ya poore words nahi padhta.** Wo **tokens** padhta hai: **words ke tukde.**
- **Chhota aam word = ek token** ho sakta hai. **Lamba word = do ya teen.**
- Claude ke current models par ek **English word lagbhag do token se kam** (average).
- **Sab kuch tokens mein gina jata hai:**
  - **Context window** ka size
  - **Plan ki usage limits**
  - **Developer ki price**

### Dusri Languages
- **Urdu, Arabic, Hindi, Chinese** jaisi scripts aam taur par **zyada tokens per word** leti hain.
- Isliye same message **window jaldi bharta** aur **zyada mehnga** hota hai.

### Chhoti Baatein
- **Typo** aam taur par masla nahi: galat spelling wala word bhi **qareebi pieces** mein tootta hai.
- **Image** bhi **chhote pieces** mein katti hai, isliye **tasveer mein chhoti likhai** model ke liye parhna mushkil hai.

### Strawberry Test
| Baat | Detail |
|---|---|
| **Sawal** | "strawberry" mein kitne **r** hain? |
| **Kya hota hai** | Kuch models **galat ginte** hain, phir **harf ba harf spell** karne par **sahi** |
| **Wajah** | Model ne **letters dekhe hi nahi**, sirf **tokens**. Spell karne se **har letter alag piece** ban kar window mein aata hai |
| **Dhyan** | Test mashhoor hai, model ko **jawab ratta** ho sakta hai. **Apna banaya hua word** try karo: uska jawab kisi ne likha hi nahi |

### Khud Dekho
**OpenAI Tokenizer** (`platform.openai.com/tokenizer`): har token ka **alag rang** aur **count**. (Claude apne tareeqe se kaatta hai, lekin idea wahi.)
- `strawberry`: **kuch pieces**, das letters nahi.
- `$4,382,150`: **kai pieces**, ek number nahi.
- English sawal vs **Urdu version**: Urdu mein **zyada tokens**.

> **Yaad rakho:** Model "strawberry" ke letters ya figure ke digits **ek ek karke kabhi nahi dekhta.** Wo **pieces** dekhta hai.

---

## 2. The Context Window

### Context Window Kya Hai
- **Wo sab kuch jo app ek reply ke liye model ke saamne rakhta hai.**
- Model ko **aapki situation dikhne ki sirf yehi jagah** hai.

| Window mein kya hota hai |
|---|
| **Aapka message** |
| **Standing instructions**: har conversation ke rules, jaise **system prompt** (wo hissa jo **app ka maker likhta aur sabse pehle rakhta** hai) |
| Is reply ke liye **attached files** |
| **Memory feature** ke notes (agar on ho) |
| **Tools ke results** (jaise web search) |
| **Ab tak ki conversation**, ya uske **purane hisson ka summary** |

- App **har reply ke liye window dobara banata** hai, apne stored text se.
- **Jo window ke andar hai wo model use kar sakta hai. Jo bahar hai wo is reply ke liye maujood hi nahi.**
- Model **dekhne se inkaar nahi kar raha**: **aur koi jagah dekhne ki hai hi nahi.**

### Example (Brightline)
Window mein **5 cheezein** (is order mein):
1. **Standing instructions**
2. **Memory notes**
3. **Chat so far**
4. **Attached: AP policy, version 3** (*"Invoices over $5,000.00 need the controller's approval before payment."*)
5. **Aapka naya message** ($7,800 ka Midwest Packaging invoice)

→ Model **sirf window padhta** hai, **upar se**, aur jawab predict karta hai: **"Yes, AP policy version 3 ke tahat."**
- App ne jo **pehle fetch kiye pages** rakhe hain par window mein **nahi daale**, wo is reply ke liye **maujood nahi.**

### "One-Million-Token Window" Ka Matlab
- Window **lagbhag 10 lakh tokens** ek saath rakh sakti hai.
- Claude ke current models par ye **lagbhag 5,55,000 English words**, yaani **kai lambi kitabein.**
- **Bada hai, lekin limit hai.** Lambi chat ya file isay bhar deti hai.

> **Note: Context rot** (Anthropic ka naam): window **jitni bharti** hai, model us mein ki cheezein **utni kam accuracy se yaad** karta hai. **Zyada text hamesha behtar nahi.**
> Chapter **8.2** dikhata hai lambi chat **rule kaise kho** deti hai, aur **8.4** dikhata hai Claude limit ke qareeb kya karta hai.

### Chat History Kahan Rehti Hai
- App har chat ko **text ki shakal mein aapke account mein**, **AI vendor ke computers** par rakhta hai, aur **har reply se pehle replay** karta hai.
- **Nateeje:**
  - **Lambi chat plan ki usage limit jaldi** khatam karti hai.
  - Aap **wahi chat doosre device** par khol sakte ho.
  - **Chat delete karna asli cheez delete** karna hai.

**Figure 0.1.8 ka nateeja:**
| Turn | Window mein |
|---|---|
| **Turn 1** | Message 1 |
| **Turn 2** | Message 1, reply 1, message 2 |
| **Turn 3** | Ab tak ke **sab messages aur replies** |
| **Turn 40** | **Window full**: sabse **purane turns kat gaye ya squash** hue, **"summary of turns 1 se 24"** + **messages 25 se 40** |

> **Model chat ko kabhi yaad nahi rakhta. App har turn poori chat dobara bhejta hai, aur window bharne par purane turns kat jate hain.**

### Naya Chat Kyun Bhool Jata Hai (Figure 0.1.9)
| Waqt | Window | Jawab |
|---|---|---|
| **0:00, Chat 1** | Sirf aapka sawal, **policy nahi** | **Andaza, training se** |
| **0:05, Chat 1 (jari)** | Sawal + **AP policy version 3 attached** | **Yes**: $5,000 se upar ke liye controller ki approval |
| **0:10, Chat 2 (naya)** | **Policy phir nahi** | **Phir andaza** |

- **Stored history sirf 0:05 wali window mein gayi.**
- Naye chat ke saath ek **memory feature (agar on ho)** ek saved note wapas daal sakta hai.
- **Model ne kuch seekha nahi. App ne policy window mein rakhi.**

---

## 3. Confidence as Style, aur Sycophancy

### AI Sure Kyun Lagta Hai
- Training sirf **"agla kya aata hai"** nahi sikhati.
- Ek stage mein **logon ne jawabon ko rate** kiya, aur model ko **unki taraf adjust** kiya jinhe zyada rating mili.
- Log aam taur par **confident, fluent aur agreeable** jawabon ko **zyada rating** dete hain.
- Isliye training ne model mein ek **sure, saaf manner** daal diya: **har jawab ke liye ek hi lehja.**
- Isliye **sure tone se kuch pata nahi chalta** ke jawab **kahan se aaya.** Model **fact window mein ho ya na ho, ek jaisa** lagta hai.
- Yahan tak ke **"I cannot know Brightline's policy"** bhi ek **trained manner** hai. Wo **zyada useful jawab** hai, lekin **check nahi.**

### Sycophancy
- **Sycophancy** = wahi manner jo **aapke apne view ki taraf jhuk** jaye.
- **Aapka view window mein hai**, aap ke sawal puchne ke andaaz mein.
- Misal: **"Isn't the approval limit $10,000?"** → aap ne **$10,000 aur apni pasand ka jawab** window mein rakh diya. **Agree karne ke trained jhukaao** ki wajah se model **haan kar sakta** hai.
- **Bachao:** **neutral** poocho aur **record attach** karo.
- Dekho: **0.4.3** (sawal ka tareeqa AI ko "yes" ki taraf kaise dhakelta hai), **Chapter 6** (**good vs plausible** jawab).

---

## 4. The Jagged Frontier

### Kya Hai
- AI ek task mein **brilliant** aur **usse aasan** task mein **kamzor** ho sakta hai.
- **Insaan ki skill** aam taur par **hamwaar (even)** hoti hai: jo mushkil math hal kare wo aasan math bhi kar leta hai.
- Model **lamba policy summary saaf likh** deta hai, phir **chhote word ke letters galat** ginta hai.
- Is **uneven shape** ko **jagged frontier** kehte hain (**jagged = oonch neech, tez ups aur downs**).

### Kahan Strong, Kahan Weak
| **Strong** | **Weak** |
|---|---|
| Training text mein **aam** aur **saaf likhe** tasks | Jo tasks **kam dekhe**, aur wo jo us par depend karein jo model **dekh nahi sakta** (jaise **token ke andar ke letters**) |

- **Har model ki apni shape**, aur **har naya model dobara train** hota hai, isliye **frontier hilta hai.**
- **Purane model ki yaad par bharosa mat karo**, **har dafa dobara test** karo.
- **Mushkil tasks mein achha model bhi aasan tasks par check** maangta hai.

### Check Kaise Karein
| Masla | Check |
|---|---|
| **Hallucination** | **Claim ba claim**, record ke khilaf |
| **Jagged frontier** | **Task ba task**, **aapke apne kaam ke samples** par jin ke **jawab aapko pata hon** |

### Figure 0.1.10
Zigzag line: **upar**: "explain quantum mechanics", "draft a legal clause", "write working code". **Neeche**: "count the r's in strawberry", "a 3-step logic riddle", "add two big numbers in its head".
> **Skill difficulty ko follow nahi karti. Jo aasan task fail hota hai wo wohi hai jise check karne ka aap sochte hi nahi.**

### Naam Kahan Se Aaya (BCG Study, 2023)
**758 consultants**, Boston Consulting Group, kuch ne **GPT-4** use kiya.
| | AI ke saath | Baghair AI |
|---|---|---|
| **Frontier ke andar tasks** | **12.2% zyada tasks**, **25.1% tez**, **40% behtar quality** | |
| **Frontier ke bahar ka task** | Sahi jawab sirf **60 se 70%** | Sahi jawab **84%** |

---

## Sources
1. **Models overview**, Anthropic: tokens ka size aur 1M window.
2. **What AI Actually Is: A Crash Course**, Panaversity (first edition).
3. **Tokenizer**, OpenAI Platform.
4. **Effective context engineering for AI agents**, Anthropic, **29 Sep 2025** (context rot).
5. **Centaurs and Cyborgs on the Jagged Frontier**, Ethan Mollick, **16 Sep 2023** (BCG study, Dell'Acqua aur doosre).

## Quiz Answer (Q1 of 9)
**Model aap ka bheja text actually kya padhta hai?**
**D: Tokens, jo words ke tukde hain.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Token** | **Word ka tukda**; sab kuch **tokens mein gina** jata hai (window, limits, price) |
| **Urdu/Arabic/Hindi/Chinese** | **Zyada tokens per word** → window jaldi bharti, mehngi |
| **Strawberry test** | Model ne **letters nahi, tokens** dekhe; **spell karne** par sahi; **apna banaya word** try karo |
| **Context window** | **Ek reply ke liye sab kuch jo model ke saamne hai**; **bahar = maujood hi nahi** |
| **System prompt** | **App maker ke likhe standing rules**, **sabse pehle** |
| **1M tokens** | **~5,55,000 English words**; phir bhi **limit** |
| **Context rot** | Window bharne par **recall kam accurate** |
| **Chat history** | **App ke paas stored**, **har reply se pehle replay** |
| **Naya chat** | **Naya window**; model ne **kuch seekha nahi** |
| **Sure tone** | **Trained style**; **sachai ka saboot nahi** |
| **Sycophancy** | Model **aapke view ki taraf jhukta** hai; **neutral poocho + record attach karo** |
| **Jagged frontier** | **Uneven skill**; **aasan task bhi fail** ho sakta hai |
| **Check** | **Hallucination: claim ba claim**; **frontier: apne samples par task ba task** |

## One-Line Takeaway
> **Model tokens (words ke tukde) padhta hai, sirf wahi dekhta hai jo app ne context window mein rakha (naya chat naya window hai, aur model ne kuch seekha nahi), uska sure lehja ek trained style hai jo sachai nahi batata (aur wo aapke view ki taraf jhuk sakta hai), aur uski skill uneven hai, isliye neutral poocho, record attach karo, aur aasan tasks bhi apne samples par check karo.**

Agla page **0.1.3 From predictor to worker** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.