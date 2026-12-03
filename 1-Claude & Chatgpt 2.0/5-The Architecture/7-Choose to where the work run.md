# Choosing Where to Run Work: Quick Revision Notes

## Is Page Ka Point
- Ye page **builders ke liye** hai, pehli baar skip kar sakte ho. **Lekin ek cheez zaroor lo: aakhri (5th) habit.**

> **Payments, sends aur deletes ki approval us service mein enforce karo jo wo kaam karti hai.**

- Claude chalane ka **har tareeqa** do cheezein tay karta hai:
  1. Kaam **kis qism ki machine** par chalta hai.
  2. Baad mein **kya bachta hai.**

## Match the Job to the Runtime

| Aapko kya chahiye | Kya use karein | Kahan chalta hai | Kya bachta hai |
|---|---|---|---|
| **Research, code ya files, abhi, Claude ke saath aage peeche** | **Claude chat** (examine ki gayi chat mein cloud session; har chat ke liye confirmed nahi) | **Session ka cloud sandbox.** Examine kiye session mein **apni VM** | **Conversation aur saved files.** VM ki state **reclaim ya session khatam hone tak** |
| **Apne computer ki files par kaam** | **Computer se linked chat**, ya **Claude Code aapki machine par** | **Pro, Max, Ultra:** cloud sandbox jo **khule desktop app** ke zariye **connected folders** tak pahunchta hai. **Team aur Enterprise:** organization ki setting **aapke computer par VM** mein chala sakti hai. Ya **aapki apni machine** | **Aapki files** |
| **Recurring kaam jab computer band ho** | **Cloud scheduled task** | **Har run ke liye naya cloud session**, repo ki **fresh copy** aur **cached setup script** | **Sirf external state** |
| **Related tasks ki stream jo ek session se zyada chale** | **Claude project** | **Har task apne thread** mein, aam taur par **naya cloud session apne sandbox** ke saath. **Coordinator session** kaam route karta hai | **Project memory, instructions, Library, pushed branches.** **Uncommitted sandbox changes kho sakte hain** |
| **Local files par recurring kaam** | **Code tab (Claude Code Desktop) mein local scheduled task** | **Aapki machine**, jab **app khula** aur **computer jaag raha** ho | **Aapka local folder** |
| **Session ke dauran check dohrana** | **`/loop`** | **Khule session ke andar** | **Session ki state** |
| **Cloud sessions jo internal systems tak pahunchein, ya code apni machines par rahe** | **Self-hosted environment** (beta, Team aur Enterprise) | **Aapke runners** (apne hosts par programs), **aapke network ke andar.** **Anthropic phir bhi sessions organize karta aur conversation receive** karta hai | **Code ki copies, build results aur files aapke hosts par.** **Anthropic transcript store** karta hai |
| **Team ka kaam Slack mein Claude ko dena** | **Claude Tag** (beta, Team aur Enterprise) | **Har Slack thread ke liye sandbox**, **organization-level environment** mein | **Thread, pushed branches aur posted results.** **Sirf sandbox mein rakhi files thread ke shant hone par kho jati hain** |
| **Bot, service ya database jo 24/7 chale** | **Aapka apna server** ya **managed service.** Claude Code us par **SSH** (doosre computer se secure connection) se kaam kar sakta hai | **Wo server** | **Durable stored data**, service ke storage aur backup design ke mutabiq |

### Aakhri Row Ki Wajah
- **Aam conversation, task ya Code tab session** aapke account ke liye **cloud VM chalta nahi rakhta.**
- **Claude Duet** (research preview) **lagatar chalta hai**, lekin Anthropic **nahi batata** uski machine **kitni der** tikti hai.
- **Jo kaam kabhi na ruke** use **aisi service** chahiye jo **aap ya koi provider chalaye.**

## Inside One Conversation: Kaunsi Do VMs Mein Se
- **Computer se linked conversation** **do VMs** use kar sakti hai: **cloud workspace** aur **desktop workspace.**
- **Apni request mein naam lo** ke aap kaunsi chahte ho.
- *Where the work happens* page dikhata hai kaunsa kaam kis desk par gaya. Technical cases (jaise **company network ke host tak pahunchna**): *Appendix: runtime details*.

## Five Habits (Jo Bhi Chunein)

| # | Habit | Detail |
|---|---|---|
| **1** | **Jo ahem hai wo VM ke bahar save karo** | (*Why the borrowed desk gets cleared*). **Aapke computer ka connected folder bhi gina jata hai** |
| **2** | **Idle gap ke baad fresh VM expect karo** | Scripts **khud zaroori cheezein install** karein. **Cloud scheduled tasks** ke liye installs **environment ke setup script** mein rakho (uska result **cached** hota hai) |
| **3** | **Scheduled prompts complete, standalone instructions** likho | *Scheduled tasks* page wajah batata hai |
| **4** | **Long-lived secrets sandbox ke bahar rakho** | **Connectors** ke zariye services tak jao, ya **narrow network secret** use karo. **Jo key koi serious kaam kar sake (jaise payment) wo apne alag check wale connector mein** honi chahiye |
| **5** | **Consequential actions ki approval us service mein enforce karo jo wo karti hai** | **Consequential actions** = jin ke **asli asar** hon: **payments, sends, deletes.** **Claude mein approval prompt ek extra layer hai, safeguard nahi** |

- **5th habit** = *Staying safe* ka **"second signature"**. *Worked example* isay asli design mein dikhata hai.

## Sources
| Baat | Source |
|---|---|
| **Team/Enterprise: "can run in two places"**, **"Run Cowork in the cloud"** Team par default on, Enterprise par default off | Anthropic, Use Claude Cowork on Team and Enterprise plans (verified **20 Nov 2026**) |
| **6 Oct 2026** se Pro/Max/Ultra par naye Cowork tasks cloud mein | Anthropic, Use Claude Cowork on web, desktop, and mobile (verified **20 Nov 2026**) |
| **Registries aur github.com download-only** jab tak **sab domains allow** na hon; push/publish ke liye **apne computer ka terminal** | Anthropic, Network access for shell commands (verified **16 Nov** aur **20 Nov 2026**) |
| Projects | Anthropic, Let Claude coordinate ongoing work with Projects (verified **9 Nov**, dobara **21 Nov 2026**) |
| Self-hosted | Anthropic, Self-hosted environments (verified **9 Nov 2026**) |
| Claude Tag | Anthropic, Claude Tag docs: Security and data handling (verified **9 Nov 2026**) |
| **Claude Duet** *"runs continuously even after you close the app"*; browser **apni dedicated cloud VM** mein; **machine ya files kitni der** rehti hain **kisi page par nahi likha** | Anthropic, Claude Duet Safety, Privacy, and Security (verified **20 Nov 2026**) |

## Quiz Answer
**Aapko aisa bot chahiye jo 24 ghante chale. Kya use karein?**
**B: Apna server ya managed service.**

*(Baqi galat: khuli cloud chat session, har minute chalne wala cloud scheduled task, aur khule session mein `/loop`: kisi ne bhi VM chalta nahi rakhta.)*

## Quick Revision Table
| Job | Tool |
|---|---|
| **Abhi kaam, aage peeche** | **Claude chat** |
| **Apne computer ki files** | **Linked chat / Claude Code local** |
| **Computer band, recurring** | **Cloud scheduled task** |
| **Related tasks ki lambi stream** | **Claude project** |
| **Local files par recurring** | **Local scheduled task (Code tab)** |
| **Session ke andar check** | **`/loop`** |
| **Internal systems, code apni machines par** | **Self-hosted environment** |
| **Team ka kaam Slack mein** | **Claude Tag** |
| **24/7 service** | **Apna server / managed service** |

| # | 5 Habits |
|---|---|
| 1 | Ahem cheez **VM ke bahar** save karo |
| 2 | **Idle ke baad fresh VM** expect karo |
| 3 | Scheduled prompts **standalone** likho |
| 4 | **Secrets sandbox ke bahar**, serious key apne check wale connector mein |
| 5 | **Payments, sends, deletes ki approval us service mein** jo karti hai |

## One-Line Takeaway
> **Har runtime tay karta hai ke kaam kaisi machine par chalega aur kya bachega, isliye job ke hisaab se chuno (chat, linked chat, cloud ya local scheduled task, project, self-hosted, Claude Tag, ya apna server 24/7 ke liye), aur har surat mein ahem cheez VM ke bahar save karo, secrets sandbox ke bahar rakho, aur payments, sends aur deletes ki approval us service mein enforce karo jo wo kaam karti hai, kyunke Claude ka approval prompt sirf ek extra layer hai.**

Agla page **Security boundaries** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.