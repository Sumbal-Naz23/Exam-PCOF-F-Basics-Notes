# 0.1.3 From Predictor to Worker: Quick Revision Notes

## In Everyday Life
- Aap **recipe se soup** bana rahe ho. Aap sochte rehte ho ke **namak kam hai ya nahi**, lekin **dimaagh** nahi bata sakta.
- Isliye aap **chamach se chakhte** ho, **thoda namak** daalte ho, aur **phir chakhte** ho.
- **Chamach wo batata hai jo dimaagh nahi bata sakta**, lekin **judge phir bhi aap hi karte ho** ke kya chakha.
- AI mein bhi **tool = chamach**, aur **aapka check = judge.**

## Is Lesson Mein Kya Seekhenge
1. **Text predictor ko agent kya banata hai?**
2. Kya **tool jawab ko sach bana deta** hai?
3. Jab model **"think"** karta hai to wo **kya kar raha hota hai?**

Practice: **Lab 0.1**, Step 7.

> **Kyun zaroori:** **Part I** un AI ke baare mein hai jo **poore tasks** karte hain. Task ke andar **galat andaza galat action** ban sakta hai, sirf galat jumla nahi.

---

## 1. Tools and the Loop

### Predictor Ko Agent Kya Banata Hai
> **Tools aur ek loop.**

- **Akela model sirf text likh** sakta hai.

| Term | Matlab |
|---|---|
| **Tool** | Wo **action jo app model ko use karne deti hai**: web search, file padhna, chhota program chalana |
| **Agent** | **Loop mein model, tools ke saath, ek goal ki taraf kaam karta hua** |

- **Model tool khud nahi chala sakta.** Wo ek **request predict** karta hai (jaise **"search for this"**), aur **app ka organizer** tool chalata hai.
- Phir app **result context window mein daalti** hai, aur model **wahin se aage badhta** hai.
- **Wahi predictor hai, bas tools aur loop ke saath.**

### Loop Ke 3 Qadam (Figure 0.1.11)
| Qadam | Kya hota hai |
|---|---|
| **1. Predict** | Model **agla step likhta** hai |
| **2. Act** | **Tool chalta** hai (search, file read, code) |
| **3. Observe** | **Result window mein** jata hai, aur loop **wapas Predict** par |

- **Part I ke alfaaz** mein wahi loop: agent **"plans, acts, checks the result and acts again".**
- **Act se Observe ka teer** = **"the only check from outside the model: a tool's result".**
- Har result **agle step se pehle window mein** wapas jata hai.

### Kya Tool Jawab Ko Sach Bana Deta Hai?
> **Nahi.**

- Tool **duniya ka aur hissa window mein laata** hai, ya **act karke window mein report** karta hai.
- **Dono tarah, koi teesra source add nahi hota.**
- Model **ab bhi** training aur window se kaam karta hai, bas window mein **ab tool ka result bhi** hai.
- **Result galat ho sakta hai**, aur model **phir bhi usi se predict** karta hai.
- **Lekin ye evidence hai jo aap bhi parh sakte ho.**
- Is loop mein **check = tool ka bheja hua result parhna.**

### Ek Chat Ke Do Turns (Interactive Walkthrough)
**4 kirdar:** **Aap** (computer) → **App** (aap aur model ke beech) → **Tools** (app chalati hai) → **Model** (frozen weights, text predict karta hai).

| Step | Kya hota hai |
|---|---|
| **Turn 1: naya chat** | |
| 1 | Aap → App: **"Hi"** |
| 2 | App → Model: **window** (instructions, tool list, memory notes aur "Hi") |
| 3 | Model → App: **reply**. App → Aap: **dikhati aur chat store** karti hai |
| **Turn 2: wahi chat** | |
| 4 | Aap → App: **"Create me an expense tracker spreadsheet"** |
| 5 | App → Model: **window** (context, turn 1, naya request) |
| 6 | Model → App: **request: "run this Python code"** (model ne **code likha**) |
| 7 | App → Tools: **code chalati** hai. **expense_tracker.xlsx bani** |
| 8 | Tools → App: **result: file ban gayi** |
| 9 | App → Model: **window, ab result ke saath** |
| 10 | Model → App: **"Your expense tracker is ready."** App → Aap: **reply aur file** |

> **Nateeja:** **Model ne sirf text likha. App ne har message carry kiya, tool chalaya aur result window mein daala.**

- Har reply se pehle app model ko bhejti hai: **instructions, jin tools ko wo use kar sakta hai ki list, aur ab tak ki chat.**

### Warning: Agent Ke Apne Khatre
| Khatra | Detail |
|---|---|
| **Shuru ki ghalti** | Task ke **har agle step** tak carry ho sakti hai |
| **Prompt injection** | Jo **page ya file agent parhta hai** usme **chhupi hui instructions** ho sakti hain |

- **Bachao:** tool ne jo fetch kiya usay **parhne ka material** maano, **hukm nahi.**
- Builder kaise bachta hai: **25.5**.

---

## 2. "Thinking"

### Model "Think" Karte Waqt Kya Karta Hai
- Wo **jawab dene se pehle apna working likhta** hai. Isay **thinking** kehte hain, aur apps aksar isay **isi label** se dikhati hain.
- App jo dikhati hai wo **working ka summary** ho sakta hai, **sab kuch nahi.**
- **Thinking bhi predicted text hai.** Model working **context window mein pehle likhta** hai, phir **us working se jawab** tak jata hai.
- **Mushkil masle par** achhi working se aaya jawab **aksar behtar** hota hai, jaise insaan **kaagaz par hal** karke behtar karta hai.

### Thinking Kya Nahi Karti
| Baat | Detail |
|---|---|
| **Sources** | Wahi **do**: **training aur window.** **Koi nayi source nahi** |
| **Truth-checker** | **Nahi.** Jab model apni working **check** karta lagta hai, wo **dobara predict** kar raha hota hai, **usi process se jo galat ho sakta hai** |
| **Lambi working** | Phir bhi **sure, galat jawab** par khatam ho sakti hai |
| **Dikhayi gayi working** | **Hamesha asli tareeqe ka sahi record nahi** hoti |

> **Thinking jawab behtar karti hai, lekin record ke khilaf aapka check replace nahi karti.**

### Effort (Reasoning Effort)
- **Setting** jo tay karti hai model **jawab se pehle kitni working** likhe.
- **Zyada effort = zyada working = zyada waqt aur zyada tokens.**
- **Koi nayi source ya checker add nahi hota.**

---

## For Reference: Connectors, Skills, Plugins Kahan Baithte Hain
| Cheez | Kahan aur kya |
|---|---|
| **Model** | **Text likhta** hai |
| **App** | Jo tools model maange, wo **computer par chalati** hai (jaise **vendor ke cloud mein temporary machine**) |
| **Connector** | **Tool jo app ko aapki kisi aur app se jodta** hai. **Sirf wahi tak pahunchta jo aap allow karo.** Jo fetch kare wo **window mein text** ki shakal mein aata hai, **kisi bhi tool ke result jaisa** |
| **MCP** | **Model Context Protocol**: ek **open standard** jise kai connectors follow karte hain, taake **ek app kai services se ek hi tareeqe** se jud sake (**Chapter 17**) |
| **Skill** | **Saved procedure** jo app **tab load** karti hai jab task ko chahiye |
| **Plugin** | **Skills aur connectors ka package** |

> **Har cheez jo aap add karte ho AI ko zyada kaam karne deti hai, isliye har ek ek faisla hai.**

---

## Sources
1. **What AI Actually Is: A Crash Course**, Panaversity (first edition).
2. **Tool use with Claude**, Anthropic documentation.
3. **Reasoning models don't always say what they think**, Anthropic, **3 Apr 2025**.

## Quiz Answer (Q1 of 9)
**Model "web search" karta hai. Search asal mein kaun chalata hai?**
**A: App chalati hai, phir result window mein daalti hai.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Tool** | **App model ko jo action use karne deti hai** (search, file, code) |
| **Model tool khud chalata?** | **Nahi**: wo **request predict** karta hai, **app chalati** hai |
| **Agent** | **Loop mein model + tools + goal** |
| **Loop** | **Predict → Act → Observe** (result window mein, phir dobara) |
| **Tool jawab sach banata?** | **Nahi.** **Koi teesra source nahi.** Result galat ho sakta hai, lekin **evidence** hai jo aap bhi parh sakte ho |
| **Outside check** | **Tool ka result** |
| **Agent ke khatre** | **Shuru ki ghalti carry**, **prompt injection** (fetched content = parhne ka material, hukm nahi) |
| **Thinking** | **Jawab se pehle predicted working**; **summary** dikha sakti hai |
| **Thinking kya nahi** | **Nayi source nahi, truth-checker nahi**; **working asli tareeqe ka sach record nahi** ho sakti |
| **Effort** | **Kitni working**; zyada = **zyada waqt aur tokens**, **koi nayi source nahi** |
| **Connector / MCP** | **App ko aapki apps se jodta**; **MCP = open standard** |
| **Skill / Plugin** | **Saved procedure / skills + connectors ka package** |

## One-Line Takeaway
> **Model sirf text predict karta hai, tools aur loop (predict, act, observe) use agent banate hain jahan app tool chalati aur result window mein daalti hai, lekin tool aur thinking dono koi nayi source ya truth-checker add nahi karte (tool ka result sirf wo outside evidence hai jo aap bhi parh sakte ho), isliye fetched content ko hukm nahi parhne ka material maano aur jawab ko record ke khilaf check karo.**

Agla page **0.1.4 What it can and can't do: four properties** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.