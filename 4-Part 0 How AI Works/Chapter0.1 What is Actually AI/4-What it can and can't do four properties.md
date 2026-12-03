# 0.1.4 What It Can and Can't Do: Four Properties (Quick Revision Notes)

## In Everyday Life
- **Weather app** kal ke baare mein **achhi**, agle mahine ke baare mein **kamzor** hoti hai.
- **Map app** **mukhya sadkon** ko **chhote qasbe ki nayi gali** se behtar jaanti hai.
- **Har tool kuch jagah strong, kuch jagah weak** hota hai. **Jahan weak ho wahan aap jawab zyada check** karte ho.

## Is Lesson Mein Kya Seekhenge
1. **4 properties** kya hain, aur har ek **kya poochti** hai?
2. Har property ki **limit kaun si cheezein door** dhakelti hain?
3. **Steerability kaise fail** hoti hai, aur **zyada tar failures mein do properties** kyun hoti hain?

> **Kyun zaroori:** Jawab galat ho to **dobara try karke umeed rakhna slow** hai. Agar aap failure ke peeche ki **properties ka naam** le sako, to pata chalta hai **kya check karna aur kya badalna** hai.

---

## The Four Properties
Ye **Claude Academy ke course "AI capabilities and limitations"** se hain. Har property **ek sawal** ka jawab hai jo aap **kisi bhi task** par pooch sakte ho.

| # | Property | Sawal | Matlab |
|---|---|---|---|
| 1 | **Next-token prediction** | **Jawab kahan se aate hain?** | Model **likely text predict** karta hai (0.1.1) |
| 2 | **Knowledge** | **AI actually kya jaanta hai?** | **Sirf wo jo training text mein tha**, **knowledge cutoff** tak (0.1.1) |
| 3 | **Working memory** | **Abhi wo kis par dhyan de raha hai?** | Course ka naam **context window** ke liye. Model **sirf us mein ki cheezon** par attend karta hai (0.1.2) |
| 4 | **Steerability** | **Aap kitne control mein ho?** | **Wo aap ki baat kitni achhi tarah follow** karta hai |

- Har property **capability se limitation tak** ek spectrum hai, aur **wahi machine dono** deti hai.
- **Task jitna limitation ke qareeb, utna zyada aap check karo** aur **utna zyada AI ko khud do.**

### Figure 0.1.12: Capability se Limitation Tak
| Property | **Capability (left)** | **Limitation (right)** |
|---|---|---|
| **Next-token prediction** | **Well-worn paths**: summarize, reformat, aam concepts samjhana | **Novel territory**, kam patterns, **"true" vs "sounds true"** |
| **Knowledge** | **Frequent, training mein recent, consistent** topics: mainstream topics, popular languages | **Rare, cutoff ke baad ke, niche, local ya contested** topics |
| **Working memory** | Material **aaram se fit**, session **current**, aap **relevant context** dete ho | **Bohat lambe documents ya chats** (window bharne par accuracy girti hai), aur **sessions ke beech continuity ki umeed** |
| **Steerability** | **Chhoti, concrete, verifiable** instructions: "respond as a table", "under 100 words" | **Lambe multi-step agent tasks**, **vague asks**, aur **tool ke baghair exact math ya logic** |

> **Banner:** **Asli failures aksar do properties ke milne se hote hain. Unka naam lo to fix pata chal jata hai.**

---

## What Pushes Each Limit Out (Limit Kaise Door Hoti Hai)
- **Next-token prediction ki limit par invented details** **specifics** mein jama hote hain: **names, dates, figures, citations, links aur quotes.**

| Property | Kya madad karta hai |
|---|---|
| **Next-token prediction** | **Citations aur "kitna sure hai" maango**, **jo likh sakta hai usay limit karo**, aur **doosre pass mein output check** karo |
| **Knowledge** | **Web search**, **aapke apne documents window mein**, aur **tools** |
| **Working memory** | **Memory features**, **lambi chat ka summary**, **projects**, **bade windows**, aur **kaam ko todna** |
| **Steerability** | **Standing instructions**, **code chalana**, **visible working**, aur **fixed output format** |

### Working Memory Limit: Cliff ya Slope?
| Source | Kya kehta hai |
|---|---|
| **Claude Academy course** | **Cliff**: jab kuch window se **gir jata** hai, model **bina bataye kho** deta hai (*"has a cliff rather than a gradient"*) |
| **Anthropic ka context rot article** | **Slope**: window bharne par model jo us mein hai usay **kam aur kam accuracy** se yaad karta hai (*"a performance gradient rather than a hard cliff"*) |

> **Dono ka ek hi aadat:** **Jo ahem hai wo window mein rakho**, aur **sabse ahem material pehle** rakho.

---

## Steerability Kaise Fail Hoti Hai (2 Tareeqe)
| Failure | Matlab |
|---|---|
| **Reasoning drift** | **Chhoti errors** kai steps mein **jama** ho jati hain |
| **Letter over spirit** | Model aap ki instruction **lafz ba lafz** follow karta hai lekin **aap ka matlab miss** kar deta hai |

**Misal (Brightline):**
- Aap ne **vendor summary shorter** maangi, aur chhoti version mein **overdue invoices chhoot** gaye.
- **"Make it shorter" zor se dohrana kaam nahi karega.**
- **Goal batao:** *"Make it shorter. My goal is that Dave sees every overdue invoice on the first page."*

---

## When Two Properties Meet (Do Properties Ka Takrao)
Course kehta hai **zyada tar asli failures do properties ka milna** hain, aur **do jodiyan** pehchanne ko batata hai.

| Jodi | Kya dikhta hai | Fix |
|---|---|---|
| **Next-token prediction + Knowledge** | **Invented specifics**: **precise name, date, figure ya citation** aise topic par jise model **kam jaanta** tha | **Specifics ko record ke khilaf check** karo |
| **Working memory + Steerability** | **Long-chat drift**: **shuru mein set kiye rules** chat barhne par **dhundle** ho jate hain | **Rule dobara do**, ya **summary ke saath nayi chat** shuru karo (8.2) |

**Brightline mein dono:**
| Case | Jodi | Fix |
|---|---|---|
| **Nayi chat** AP policy ki ek line aur **$10,000 limit** batati hai | **Prediction + knowledge** | Figure ko **policy version 3** se check karo |
| **60 messages ke baad** chat invoices par **$5,000 rule** lagana band kar deti hai | **Working memory + steerability** | Chat ko **rule dobara do** |

> **Properties ka naam fix tak le jata hai:** **specifics check karo**, **context dobara do**, **exact math code ko do**, ya **AI se push back karne ko kaho.**

---

## Sources
1. **AI capabilities and limitations**, Claude Academy (4 properties, aur har property ke alag lessons: **Next Token Prediction, Knowledge, Working Memory, Steerability, When Properties Collide**).
2. **Effective context engineering for AI agents**, Anthropic, **29 Sep 2025** (context rot).

## Quiz Answer (Q1 of 4)
**Chat ek precise citation (page number ke saath) deti hai us topic par jise wo kam jaanta tha. Kaun si properties hain?**
**B: Next-token prediction aur knowledge, isliye record ke khilaf check karo.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **4 properties** | **Next-token prediction, Knowledge, Working memory, Steerability** |
| **Har ek ka sawal** | **Kahan se aate jawab? / Kya jaanta? / Abhi kis par dhyan? / Kitna control?** |
| **Rule** | **Limitation ke qareeb task = zyada check + zyada context khud do** |
| **Invented details kahan** | **Specifics**: names, dates, figures, citations, links, quotes |
| **Prediction ka fix** | **Citations aur certainty maango, output limit karo, second pass check** |
| **Knowledge ka fix** | **Web search, apne documents, tools** |
| **Working memory ka fix** | **Memory, summary, projects, bade windows, kaam todna** |
| **Steerability ka fix** | **Standing instructions, code chalana, visible working, fixed format** |
| **Working memory limit** | **Cliff (Academy) ya slope (Anthropic)**, **ahem cheez window mein, pehle rakho** |
| **Steerability failures** | **Reasoning drift** (errors jama), **Letter over spirit** (lafz follow, matlab miss) |
| **Vague "shorter" ka fix** | **Goal batao** |
| **Jodi 1** | **Prediction + knowledge** → invented specifics → **record se check** |
| **Jodi 2** | **Working memory + steerability** → long-chat drift → **rule dobara do / summary ke saath nayi chat** |

## One-Line Takeaway
> **AI ki 4 properties (next-token prediction, knowledge, working memory, steerability) har ek capability se limitation tak chalti hain, aur zyada tar asli failures do properties ke takrao se hote hain (prediction + knowledge se invented specifics, working memory + steerability se long-chat drift), isliye failure ke peeche ki do properties ka naam lo aur fix karo: specifics record se check karo, rule ya context dobara do, aur vague "shorter" ki jagah goal batao.**

Agla page **0.1.5 Choose a model in your app** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.