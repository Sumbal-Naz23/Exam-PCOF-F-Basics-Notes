Ye page ke notes main pehle bana chuka hoon, lekin shayad aap se miss ho gaye, isliye wahi notes dobara de raha hoon.

# Scheduled Tasks: Quick Revision Notes

## Is Page Ke Baare Mein
- Ye page **builders ke liye** hai. Pehli baar padhte waqt sirf pehla section **"Every run is a new session"** uske **table tak** padho aur aage badh jao.
- **Tour** mein scheduled tasks **set up** karna dikhaya gaya hai. Ye page batata hai ke wo **architecture mein kaise fit** hote hain.

## Main Point
> **[Vendor-documented]** **Har scheduled task run ek naya session shuru karta hai.** (Ye wahi **naya organizer** hai jo **har Friday** aata hai, *Work that runs while you sleep* se.) Session **kahan chalta hai** ye **task ki qism** par depend karta hai.

## 3 Qism Ke Tasks
`/loop` = ek command jo **khule Claude Code session ke andar** ek prompt **baar baar** chalati hai.

| | **Cloud task** | **Desktop (local) task** | **`/loop`** |
|---|---|---|---|
| **Kahan chalta hai** | **Anthropic ka managed cloud**, ya **organization ka self-hosted environment** | **Aapki machine** | Aapki machine, **khule session ke andar** |
| **Machine on honi chahiye?** | **Nahi** | **Haan**, desktop app **khula** | **Haan** |
| **Har run** | **Har baar naya cloud session**, poora Claude Code cloud session | **Fresh local session** | **Usi session ke andar repeat** |
| **Workspace** | **Har run par har repository ki nayi copy.** Setup script ka result cached | Aapka **local folder jaisa hai waisa**, ya **isolated Git worktree** (alag working copy) | Session ka apna |
| **Triggers** | **Schedule** (recurring ya ek baar), **API call** ya **GitHub event** | **Schedule**, ya **Run now** | **Interval** |
| **Permissions** | **Default auto mode**: Claude har action se pehle nahi rukta; ek **doosra AI model (classifier)** allow ya block karta hai | **Har task ka apna permission mode** | Session se **inherit** |
| **Minimum interval** | **1 ghanta** | Form mein **1 ghanta**; jab Claude set kare to **1 minute** | **1 minute** |

- **Same dialog** claude.ai chat ke liye bhi scheduled tasks banata hai, lekin uska runtime alag document nahi hai.
- **Ek exception:** **project ke andar** banaya hua task (*Projects and coordination* page).

## Five Kinds of State
| State ki qism | Scheduled run ko milti hai? |
|---|---|
| **Us chat ki conversation history** jis ne task banaya, ya **pichhle runs** ki | **Nahi** |
| **Runtime continuity**: pichhli VM ki **files, packages aur processes** | **Nahi** |
| **External state**: memory, saved files, artifacts, Drive, repositories, connected apps | **Haan, agar run unhe padhe** |
| **Task khud**: prompt, trigger, connectors, permissions | **Task ke saath stored** |
| **Project instructions aur memory** (project ke andar wale task ke liye) | **Haan.** Uske runs us project ke **threads** hain |

> **Nateeja:** Har run **fresh session** hai. **Sirf external state agle run tak jati hai.**

## Writing Tasks That Run Without You
**3 rules** (*Work that runs while you sleep* se), har qism par lagte hain:
1. Instruction aisi likho ke **ajnabi follow** kar sake.
2. Results **lasting jagah** save karo.
3. Tay karo **kaunsi actions ko aapki "yes"** chahiye, kyunke **connectors ke zariye actions aap ke naam se** dikhte hain.

Anthropic: prompt *"must be self-contained and explicit about what to do and what success looks like."*

### Documents Ke 4 Aur Facts
| # | Fact | Detail |
|---|---|---|
| 1 | **Trigger approval nahi hai** | Chala hua prompt *"can't act as approval or consent for actions during the run."* Run ke dauran fetch kiya hua content **untrusted** rehta hai |
| 2 | **Approvals task ki qism par** | **Desktop task Manual mode** mein aapke jawab ka intezar karta hai. **Cloud run auto mode** mein shuru hota hai. **Ask rules** (rules jo kisi named action se pehle puchwate hain) aur baar baar blocks phir bhi run rok dete hain. Desktop tasks mein `requiresUserInteraction` wale MCP tools **har call par puchte** hain (sirf Desktop tasks ke liye documented) |
| 3 | **Timing** | **Desktop task computer ke sone par skip** hota hai, phir **ek baar catch-up** karta hai (sabse aakhri miss hue waqt ke liye, **7 din ke andar**). Isliye prompts ko **late chalne** se bachana chahiye. **Cloud tasks research preview** mein hain, **100 scheduled runs per hour per account** tak |
| 4 | **Halka option** | **Ek baar ka reminder** usi conversation mein wapas deliver ho sakta hai (tool-documented) |

## Sources
| Baat | Source |
|---|---|
| Local tasks, cloud tasks, `/loop`, missed runs, permissions | **Schedule recurring tasks in Claude Code Desktop** (verified 9 Nov 2026) |
| Cloud runs, fresh repo copies, auto mode, limits | **Automate work with scheduled tasks** (verified 9 Nov 2026) |
| Project ke andar task | **Let Claude coordinate ongoing work with Projects** (verified 9 Nov 2026) |

## Quiz Answer
**Standalone cloud scheduled task ka naya run pichhle runs se kya paata hai?**
**B: Kuch nahi, siwaye us external state ke jo wo padhe.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Har run** | **Naya session** |
| **Cloud task** | Machine on zaroori nahi, fresh repo copy, auto mode, min 1 ghanta, 100 runs/ghanta/account |
| **Desktop task** | Machine on + app khula, per-task permission mode, sleep par skip phir ek catch-up (7 din) |
| **`/loop`** | Khule session ke andar, min 1 minute, permissions inherit |
| **Carry-over** | **Sirf external state.** Chat history, packages, processes nahi |
| **Project ke andar task** | Project instructions aur memory milti hain |
| **Trigger ≠ approval** | Fetch kiya content untrusted |

## One-Line Takeaway
> **Har scheduled run ek bilkul naya session hai jis ke paas chat history, packages ya processes nahi hote, sirf external state agle run tak jati hai, isliye prompt self-contained likho, results lasting jagah save karo, aur kaunsi actions ko aapki "yes" chahiye ye pehle se tay karo.**

Agar aap ko **agle page (Projects: coordination on top of sessions)** ke notes chahiye the, to uska link bhej do.