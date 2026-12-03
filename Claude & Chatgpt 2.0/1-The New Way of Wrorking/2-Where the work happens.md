# Where the Work Happens: Quick Revision Notes

## The Basic Idea
- Cloud job aapke laptop par nahi chalti. Wo company (Anthropic ya OpenAI) ke servers par ek **separate, isolated computer** par chalti hai.
- Ye aksar ek **virtual machine** hoti hai: software ke andar bana poora computer.
- Misal: **borrowed desk** kisi aur ke office mein. Kaam kar sakte ho, lekin desk aapki nahi.

> **Rule to keep:** jo cheez rakhni hai, wo **saved file** ban kar aapke paas wapas aani chahiye. Borrowed computer par kuch rehne ki ummeed mat rakho.

## Claude vs ChatGPT
| | **Claude** | **ChatGPT** |
|---|---|---|
| Workspace | Har cloud session ko apna **naya, temporary** computer | **Separate, protected** computers |
| Session ke baad | Computer **delete** ho jata hai (**clean desk** har baar) | Computer **reuse** ho sakta hai, ya replace ho kar **saved work** rakha jata hai |
| Kya bachta hai | **Conversation** aur account mein **saved files** | Saved state, taake adhoora kaam **continue** ho sake |

- Claude ke **Code tab** mein idle session pehle **pause** hota hai, computer baad mein wapas liya jata hai.
- Aapki **attached/uploaded files** company ke servers par **copy** ho jati hain, isliye laptop band hone ke baad bhi kaam unhe use kar sakta hai.
- Borrowed computer **khud se** aapke laptop tak nahi pohanch sakta.

## What This Means for You
**1. Closing your laptop**
- Cloud tasks **chalte rehte** hain.
- Lekin jin steps ko aapke **folders, browser, apps** ya installed **tools** chahiye, unke liye **desktop app open** honi chahiye.

**2. Privacy**
- Claude sirf wahi folders dekhta hai jo aap **connect** karo.
- Lekin jo file wo kholta hai wo **Anthropic ke servers** par process hoti hai, sirf aapke computer par nahi.
- Isliye sirf **zaroori folder** connect karo, aur sirf tab jab **company rules** allow karein.
- **Sensitive files** (financial documents, passwords, personal records) mein extra care karo.
- Misal: weekly payment run ke liye sirf **us hafte ka invoice folder**, poori drive nahi.
- Hamesha **backups** rakho.

**3. Checking connected folders**
- **Settings > Trusted folders** mein list milti hai.

## Where Claude's Work Runs (by Plan)
| Plan | Kahan chalta hai |
|---|---|
| **Pro, Max, Ultra** | **6 Oct 2026** se har naya task **cloud** mein. Koi setting nahi |
| **Team, Enterprise** | **Cloud ya aapka computer** (isolated VM mein). Poori **organization ki setting** decide karti hai. **Team** mein cloud **on** by default, **Enterprise** mein **off** |
| **6 Oct se pehle ke tasks** | Pro/Max/Ultra par wo **khatam hone tak** computer par rehte hain, **banner** ke saath |

- Aapke **folders hamesha aapke computer par** rehte hain.
- Cloud task sirf **connected folders** tak pohanchta hai (**scheduled task** mein bhi).
- Zaroorat par Claude sirf **us ek file ki copy** fetch karta hai.
- Anthropic ye **nahi batata** ke task ki **edits** aapke folder tak kaise pohanchti hain.

## What Panaversity Saw on a Mac (16 Nov 2026)
- Claude ne **do desks** use kiye:
  1. **Cloud desk:** company ke servers par fresh Linux computer.
  2. **Desk on your computer:** chhoti VM jo desktop app ne Mac par chalayi.
- Ye sirf **us din ka observation** hai, **promise nahi**. Aapki app mein shayad sirf **cloud desk** ho.

| **Cloud desk** | **Desk on your computer** |
|---|---|
| Research, Word/Excel/PDF files banana, **code** chalana | Sirf **connected folders** dekhta hai |
| Laptop band ho tab bhi **chalta rehta** hai | Sirf tab chalta hai jab **desktop app open** aur computer **awake** ho |
| Sirf **allowed websites** tak jata hai | Changes aapke **real folder** mein land hoti hain |
| Session ke baad **remove** | File delete karne se pehle **poochta** hai |

## How Files Cross Between the Two Desks
- File sirf **jaan-boojh kar** cross hoti hai:
  - **Stage:** copy upar cloud desk par jati hai.
  - **Commit:** result wapas likha jata hai.
- Agar beech mein file **change** ho gayi ho, to write **refuse** ho jata hai, taake aapki apni **edit** overwrite na ho.
- Dono desks **disk share nahi** karte. Isliye important cheez **connected folder**, **Claude ki di hui file**, ya **artifact** mein rakho.

**Tip:** request mein **folder** aur **job** ka naam likho.
Misal: *"Mere connected Invoices folder mein har PDF ko client ke naam aur date se rename karo."*

## Two Safety Rules
1. **Deleting needs your yes:** Claude permanently delete karne se pehle **poochta** hai (sirf **computer use** mein ye protection lagu nahi).
2. **Limited internet** (computer par chalne wale tasks ke liye):
   - **Settings** decide karti hain ke kaun si websites tak jaa sakta hai.
   - Aam taur par **GitHub** jaisi sites se **download** ho sakta hai, **upload nahi** (upload aap apne computer se karte ho).

## Quiz Answer
**Claude ka har work session apne **temporary computer** par chalta hai, jo session khatam hone par delete ho jata hai.**

## One-Line Takeaway
> **Cloud par kaam udhaar ki desk par hota hai. Jo cheez chahiye usay saved file ke roop mein apne paas wapas lo.**