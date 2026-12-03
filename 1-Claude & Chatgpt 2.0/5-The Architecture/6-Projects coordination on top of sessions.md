# Projects: Coordination on Top of Sessions: Quick Revision Notes

## Is Page Ka Point
> **Project architecture ko badalta nahi, usay use karta hai.**

- *Projects: one coordinator, many desks* ne tasveer di thi: **ek coordinator, har thread ke liye ek borrowed desk, ek shared binder aur ek shared shelf.** Ye page Anthropic ke apne alfaaz aur saboot add karta hai.
- Ye page **builders ke liye** hai. Pehli baar baaki detail skip kar sakte ho.

## What a Project Adds
**[Vendor-documented]** *"A project is one ongoing conversation where Claude coordinates a stream of related work for you."*
- Aap batate ho **kya karna hai**, Claude **har task ke liye ek thread** shuru karta hai.
- **Har thread = ek Claude Code session**, **apne sandbox** mein.
- Project add karta hai:
  1. **Coordinator**: jo sessions **shuru aur track** karta hai.
  2. **Standing context** (binder aur shelf): jis se **har naya session shuru** hota hai.

### Code Ke Teen Words
| Word | Matlab |
|---|---|
| **Repo** | **Repository** (code ka folder history ke saath) |
| **Branch** | Repo mein **changes ki alag line** |
| **Commit and push** | Changes **save** karna aur **shared copy** par **bhejna** |

## Goals: Project Kis Liye Hai
**[Vendor-documented]** Anthropic masla batata hai: *"Managing multiple sessions across a build used to require you to divide the work."*

**3 goals:**
1. **Coordination aap se Claude ko dena**: aap project mein Claude ko aise brief karte ho *"the way you'd brief a chief of staff."*
2. **Context ek baar set karna.**
3. **Coordinator ko sharp rakhna.**

## How It Maps Onto the Four Layers
Coordinator aur threads **sab sessions** hain, isliye wo **harness wali layer** mein baithte hain.

| Layer | Project mein | Evidence |
|---|---|---|
| **UI** | **Project conversation, thread cards aur Overview pane.** `claude.ai/code`, desktop **Code tab** aur **mobile app** mein | Vendor-documented |
| **Coordinator** | *"One long-running session where Claude acts as coordinator."* Iska **apna model aur effort setting** hai. **Koi connectors nahi** | Vendor-documented. **Kahan chalta hai: [Unknown]** |
| **Threads** | Har cloud thread *"a Claude Code cloud session working on its own branch and copy of the repo."* **Project ke cloud environment** mein chalta hai | Vendor-documented. **Same kism ki microVM: [Inferred]** |
| **Model** | Threads **cloud ya aapki machine** par, *"with Anthropic as the model provider in both cases"*. **Doosri companies ke clouds** (Amazon Bedrock, Google Cloud Agent Platform, Microsoft Foundry) **se projects nahi milte** | Vendor-documented |

- Sources: Projects page aur launch post (*Projects redesigned: from folder to conversation*, 17 Sep 2026).
- Cloud thread shuru hone par kya load karta hai: *Appendix: runtime details*.

## Where Project State Lives
**[Vendor-documented]** Project **3 qism ka standing context** rakhta hai, har ek **ek baar set** karte ho:

| Context | Kya rakhta hai | Kaun padhta hai |
|---|---|---|
| **Project memory** | Claude ke **notes**, files ki shakal mein, `MEMORY.md` **index** ke saath | **Har cloud thread, shuru mein** |
| **Project instructions** | **16,000 characters tak** standing rules | **Har naya thread aur coordinator** |
| **Repositories, files aur environment** | **Cloned repos**, `/mnt/project-files` ke neeche files, **cloud environment** | **Har cloud thread** |

- **Library tab:** aapki **add ki hui files** aur **threads ki banayi files.**

**Sandbox phir bhi short-lived hai:**
- *"A cloud thread's sandbox pauses between turns and resumes when the thread continues."*
- Resume na ho sake to thread *"from a fresh clone"* se shuru hota hai, *"so uncommitted changes can be lost."*
- **Anthropic ki salah:** *"commit and push work in progress."*
- **[Inferred]** Ye *The sandbox and its state* ka usool hai jo **product mein bana diya gaya.**

> **Figure ka nateeja:** Aap kaam **project conversation** (coordinator, **koi connectors nahi**) ko bhejte ho, wo **Overview pane** ko report karta hai, aur **teen cloud threads** shuru karta hai (har ek apne **sandbox aur branch** ke saath), plus ek **dashed chautha thread aapke computer par Remote Control** se (**sirf jab wo jaag raha ho**). **Har thread** sandbox ke bahar **standing context** (instructions, memory, Library files, pushed branches) **padhta aur likhta** hai. **Local thread ko instructions milti hain, memory nahi.**

## Threads on Your Computer
**[Vendor-documented]** Thread **Remote Control** ke zariye **aapke computer** par bhi chal sakta hai.
- Anthropic: wo instructions ke saath shuru hota hai, *"but not with its memory files loaded"*, aur *"runs only while that computer is awake."*
- Wo **us machine ki files, tools aur permission rules** use karta hai.
- Shuru karne ke steps aur **Claude Code v2.1.280** ki requirement: *Appendix: runtime details*.

**[Inferred]** Project **koi nayi qism ki machine nahi** jodta. Wo **cloud workspace ko multiply** karta hai aur **upar coordinator** add karta hai. Do cheezein **normal conversation ki do VMs** se alag hain:

| Project part | Kahan chalta hai | Normal conversation se farq |
|---|---|---|
| **Local thread** | **Aapka computer, Remote Control** se | **Aapke allow kiye ek folder mein Claude Code session.** **Desktop workspace se alag raasta**, jo conversation desktop app ke zariye use karti hai |
| **Instructions, memory, Library** | **Project ke saath stored, har VM ke bahar** | Workspaces ke beech **staging aur committing ki jagah hand-off** |

## Scheduled Work Inside a Project
**[Vendor-documented]**
- Project ke andar **scheduled work** usi project ke **threads** ki tarah chalta hai (*Scheduled tasks* page).
- Jo thread **aapke plan ki usage limit** par ruk jaye wo *"waits and by default continues on its own when the limit resets."*

## Authority in a Project
**[Vendor-documented]**
- Threads **auto mode** mein chalte hain jab **model support kare.**
- **Approval prompt** *"inside that thread"* intezar karta hai. **Coordinator ko "go ahead" kehna usay nahi pahunchta.**
- Rule jaise *"run at most two threads at a time"* **memory mein save** hota hai, lekin wo *"not enforced settings"* hai.
- **Enforced limits sirf:** aapke **plan ki limits** aur *"500 new threads per day across your projects."*

**[Inferred]** Project mein **alfaaz authority na dete hain na limit karte hain.** (*Security boundaries* page)

## Sessions That Message Each Other
**[Vendor-documented]**
- Jo Claude Code sessions aap khud chalate ho wo ek doosre ko **plain-text messages** bhej sakte hain (jaise koi finding).
- **Message information hai, aapki awaaz nahi.** *"It can't approve anything."* **Receiving session mein permission prompts phir bhi fire** hote hain.
- Messages kaise safar karte hain aur settings: *Appendix: runtime details*.
- **Worked example** (Brightline ka payment run project ke andar): *Worked example* page.

## Why a Project Is Still a Personal Tool
**[Vendor-documented]**
- Project **ek insaan ka** hai (*Words are not locks*).
- Anthropic: *"no organization-level controls for projects during the beta."*
- **Kai log mil kar Claude ko kaam dein** to Anthropic **Claude Tag** ki taraf point karta hai.

**[Inferred]** Project **ek insaan ke AI Worker** ko achhe se coordinate karta hai, lekin ye **business layer nahi** hai: **koi worker identity nahi, aapke control wala koi business record nahi, aur thread ke bahar koi enforced approval nahi.**

**[Unknown]** **ChatGPT projects** Chat aur Work ke liye **files aur context** rakhte hain (Tour ke mutabiq). **Parallel threads wala documented coordinator nahi mila.**

## Sources
| Baat | Source |
|---|---|
| Projects ki definition, memory, instructions, limits, thread rules | **Let Claude coordinate ongoing work with Projects**, Anthropic (verified **9 Nov 2026**; usage-limit aur thread limit **16 Nov**; ownership rule **21 Nov**; local thread steps aur v2.1.280 **16 Nov**) |
| Goals, chief of staff | **Projects redesigned: from folder to conversation**, Anthropic, **17 Sep 2026** |
| Scheduled work | **Automate work with scheduled tasks**, Anthropic |
| Cross-session messages | **Message your other Claude Code sessions**, Anthropic (verified **9 Nov 2026**) |

## Quiz Answer
**Claude project mein thread kya hai?**
**B: Ek poora session, aam taur par cloud session apne sandbox ke saath.**

*(Baqi galat: thread conversation ka message nahi, Library nahi, aur coordinator ka memory note nahi.)*

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Project** | **Ek chalti conversation** jahan Claude **related kaam ki stream coordinate** karta hai |
| **Thread** | **Ek Claude Code session**, **apna sandbox, branch aur repo copy** |
| **Coordinator** | **Lambi chalne wali session**, **apna model/effort**, **koi connectors nahi** |
| **Standing context** | **Memory** (`MEMORY.md`), **instructions (16,000 chars)**, **repos/files/environment** |
| **Library tab** | Aapki files + threads ki banayi files |
| **Sandbox** | **Turn ke beech pause**, resume na ho to **fresh clone** → **commit aur push karo** |
| **Local thread** | **Remote Control**, **sirf jab computer jaag raha ho**, **instructions milti hain, memory nahi** |
| **Scheduled work** | Project ke **threads** ki tarah |
| **Authority** | **Approval thread ke andar**; coordinator ko "go ahead" nahi pahunchta; **"max 2 threads" jaise rules enforce nahi**; **enforced: plan limits + 500 naye threads/din** |
| **Messages** | **Information, approval nahi** |
| **Project = personal tool** | **Beta mein koi organization-level controls nahi**; teams ke liye **Claude Tag** |
| **Business layer?** | **Nahi**: worker identity, business record, enforced approval nahi |

## One-Line Takeaway
> **Project koi nayi machine nahi balke ek coordinator hai jo har task ke liye apne sandbox wala thread (Claude Code session) shuru karta aur track karta hai, instructions, memory aur Library sandbox ke bahar rehti hain (isliye commit aur push karo), alfaaz authority nahi dete (approval thread ke andar hota hai), aur project ek insaan ka personal tool hai, business layer nahi.**

Agla page **Choosing where to run work** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.

