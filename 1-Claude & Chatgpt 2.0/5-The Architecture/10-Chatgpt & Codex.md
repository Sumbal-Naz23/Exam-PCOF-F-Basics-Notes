# ChatGPT and Codex: Quick Revision Notes

## Is Page Ka Point
- Ye page **OpenAI ke ChatGPT aur Codex** ko **Claude** se compare karta hai.
- **Codex** = OpenAI ka **coding agent**.
- **ChatGPT Work** = aapke liye **tasks karta hai**, **cloud mein ya aapke computer par.** OpenAI cloud hisse ko **"hosted task execution"** kehta hai.
- Comparison **ek hisse (harness)** par tika hai. **Dono stacks ki shakal ek jaisi hai.** Farq **saboot** mein hai:
  - **Claude ka harness observed** (dekha gaya).
  - **Codex ka harness OpenAI ne document** kiya.
- Note: baaki page **builders ke liye**, pehli baar skip kar sakte ho.

## What Is Known, and How Well
| Label | Baat |
|---|---|
| **[Vendor-documented]** | OpenAI **Codex harness** aur uska **App Server** document karta hai. **App Server** = wo program jo **app ko harness se baat** karne deta hai. **Codex Web** harness ko **container** (halka sandbox) ke andar chalata hai |
| **[Vendor-documented]** | **ChatGPT Work ke cloud tasks wahi harness** use karte hain. OpenAI: *"Work Cloud uses the Codex task-execution harness."* Work aur Codex *"share core execution and isolation mechanisms"*, lekin unke **tools, permissions aur controls** *"aren't identical"* |
| **[Unknown]** | Kya **aam ChatGPT chat** Codex harness par chalti hai |

- **Chat, Work aur Codex ab bhi alag experiences** hain, chahe neeche kuch parts share hon.

## ChatGPT Ke 4 Tiers
1. **Regular chat** (apne **Python tool** ke saath)
2. **ChatGPT agent**: **purana feature**, apne **virtual computer** par kaam karta hai
3. **Codex**
4. **ChatGPT Work**

- **Regular chat** ke liye OpenAI **publish nahi karta** harness **kahan chalta** hai ya **kya rakha** jata hai.
- Chaaron ka side by side: *Appendix: runtime details*.

## How the Codex Harness Is Built
OpenAI ka write-up **Claude Code jaisa setup** batata hai:
- **Codex core** = wo hissa jo **agent loop chalata** aur **har conversation save** karta hai.
- **Cloud mein:** ek server **container** banata hai (aapke project ki files ke saath) aur **harness uske andar** shuru karta hai. OpenAI: *"work continues even if the tab disappears."*
- **Aapki apni machine par:** Codex commands **operating system ke sandbox** mein chalata hai. Misal: **Mac par Apple ka Seatbelt**.
  - **macOS:** **Seatbelt**
  - **Linux aur WSL2:** **bubblewrap**
  - **Windows (PowerShell):** **native Windows sandbox**
- Parts aur unke naam: *Appendix: runtime details*.

## Side by Side (Claude Cloud Session vs Codex, Work jahan documented)

| Dimension | **Claude (cloud session)** | **ChatGPT: Codex, Work jahan documented** |
|---|---|---|
| **Product experience** | **Chat aur tasks ek conversation**, plus **Code tab**, ek app mein (documented, nayi experience wale accounts par). Examine ki gayi chat **in tasks ke peeche wale cloud system** par chali (observed) | **Chat, Work aur Codex alag experiences**, ek app mein |
| **Agent loop (harness)** | **Claude Code** (observed) | **Codex core, App Server mein** (Codex aur Work ke cloud tasks ke liye documented) |
| **Computing kahan** | **Har session ka sandbox** (documented). **Apni VM** (observed, aur Anthropic ki security guide mein) | **Har task ke liye container** (Codex Web, documented). **Work ke cloud tasks VM-based sandboxes** mein. Work **wahi sandbox baad ke tasks ke liye rakh** sakta hai ya **naya** de sakta hai, isliye **har task ko fresh sandbox zaroori nahi** (documented) |
| **Local option** | **Haan, 3 cases mein** (documented) | **Desktop app, CLI aur code editors**, har ek **operating-system sandbox** ke saath (documented) |
| **Regular chat harness par?** | **Haan**, examine ke session mein (observed) | **Unknown** |
| **Conversation persistence** | **Aapke Claude account** mein save (documented) | **Thread history server par** (Codex ke liye documented) |
| **Scheduled tasks: har run** | **Har run naya session**, ek exception projects ke liye (documented) | **Standalone task har run ke liye nayi chat** shuru karta hai. **Chat ke andar bana task usi chat mein wapas** jata hai. **Eligible plans par** web aur mobile tasks **Gmail, Slack, GitHub ya plugin event** par bhi shuru ho sakte hain (documented) |
| **Scheduled tasks: approvals** | **Cloud runs auto mode** mein shuru, kuch actions phir bhi **ruk kar aapka intezar** karte hain (documented) | Runs **bina kisi ke dekhe**, aapki **default sandbox settings** ke tahat (documented) |
| **Scheduled tasks aapke computer par** | **Desktop runs aapki machine** par, **jab app khula aur computer jaag raha** ho (documented) | **Desktop app** mein task **local project** mein chal sakta hai, **jab computer on aur app chal rahi ho**. **Web par task aapke computer ke folder mein kaam nahi kar sakta** (documented) |
| **Aapka computer** | **Sirf desktop app ke zariye, jab online** ho (documented) | **Work ke cloud tasks "online, connected computer"** par **approved tools** call kar sakte hain. Cloud turn ke dauran **computer offline** ho to uski **files ya tools tak nahi** pahunch sakta (documented) |

## The Same Layers, Different Evidence
| Layer | **Claude cloud session** | **Codex cloud task** |
|---|---|---|
| **App aur backend** | **Sessions aur files save** (documented) | **Thread history store** (documented) |
| **Harness** | **Claude Code**, **Firecracker microVM** mein (observed, examine ke session mein) | **App Server**, **worker ke container** mein (documented) |
| **Model** | Claude model (inferred) | OpenAI model (inferred) |

- **Work ke cloud tasks Codex harness** use karte hain.
- Figure **layers** compare karta hai, **behavior nahi.**

## A Reported Inspection of a ChatGPT Execution Environment
**Source aur limits:** **9 Nov 2026** ko hamari request par ChatGPT ne **apne Python aur terminal tools** mein **alag conversation** mein commands chalaye aur results **report** kiye. **Raw output kisi ne independently check nahi kiya**, isliye label **Reported by ChatGPT**.

| Label | Finding |
|---|---|
| **[Reported by ChatGPT]** | Environment **Linux**, **Python 3.13.5**. Baaki details **VM ya container** hone ke **ishaare** hain (*Appendix: reproducing the observations*) |
| **[Reported by ChatGPT]** | Python tool se **`/mnt/data`** ke neeche likhi file **baad ki terminal call** mein padhi ja saki. Yani **tool calls ke beech working files carry over** hoti hain. **Ye saabit nahi karta ke nayi conversation ya reset ke baad bhi bachti hain** |
| **[Reported by ChatGPT]** | **Koi Codex App Server process nazar nahi aaya**, aur **koi model-serving process (inference chalane wala)** bhi nahi. ChatGPT ne **apni dekh sakne wali running programs ki list** mein dekha |
| **[Unknown]** | ChatGPT ka **conversation harness kahan** aur **inference kahan** chalta hai. Ye bhi **unknown** ke ChatGPT ke environments **kab banaye aur destroy** hote hain. **Codex parts shayad wahan chal rahe hon jahan ChatGPT dekh nahi sakta** |

> Isliye comparison **kuch hadd tak** is par depend karta hai jo **vendors publish** karte hain.

### Dono Vendors Ke Liye Sabak
**4 kaam alag hain:**
1. **Model inference**
2. **Agent loop**
3. **Tools chalana**
4. **Durable state rakhna** (wo information jo **save hoti aur tikti** hai)

Har platform in kaamon ko **alag boundaries ke peeche** rakh sakta hai.

## Sources
| Baat | Source |
|---|---|
| **Codex harness aur App Server** | OpenAI, *Unlocking the Codex harness: how we built the App Server*, **4 Feb 2026** (verified **20 Nov 2026**) |
| **Work Cloud Codex harness use karta hai**, apna execution environment manage karta hai | OpenAI, **ChatGPT Work cloud security** (verified 20 Nov 2026) |
| **Sandboxes**: Seatbelt (macOS), bubblewrap (Linux, WSL2), native Windows sandbox | OpenAI, **Sandbox, ChatGPT Learn** (verified 20 Nov 2026) |
| **Claude chat aur Cowork ek conversation** (Pro, Max, Ultra par rollout; Team/Enterprise par jahan on) | **Claude Cowork and chat are one Claude**, Claude Help Center (19 Nov 2026) |
| **Anthropic security guide** | **Unified Claude Security Best Practices v1.3.6**, 7 Nov 2026 |
| **Claude Cowork sessions aur files account mein save** | **Use Claude Cowork on web, desktop, and mobile** (19 Nov 2026) |
| **Claude scheduled tasks** | **Automate work with scheduled tasks**, **Schedule recurring tasks in Claude Code Desktop** |
| **ChatGPT scheduled tasks** | OpenAI, **Scheduled tasks, ChatGPT Learn** (verified 20 Nov 2026) |
| **ChatGPT inspection** | ChatGPT ki khud ki inspection, Panaversity ko **reported**, raw output **review nahi** hua |

## Quiz Answer
**OpenAI ChatGPT Work ke cloud tasks ke baare mein kya document karta hai?**
**B: Wo Codex task-execution harness use karte hain.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Codex** | OpenAI ka **coding agent** |
| **Work Cloud** | **Codex task-execution harness**, **core execution aur isolation share**, par **tools/permissions/controls identical nahi** |
| **Evidence ka farq** | **Claude harness = observed**; **Codex harness = OpenAI documented** |
| **Codex cloud** | **Container** mein harness, **"work continues even if the tab disappears"** |
| **Codex local** | **OS sandbox** (Seatbelt / bubblewrap / Windows sandbox) |
| **Work sandbox** | **VM-based**, **dobara use ho sakta hai**, fresh zaroori nahi |
| **ChatGPT scheduled task** | **Standalone = har run nayi chat**; chat ke andar wala = **usi chat mein**; Gmail/Slack/GitHub/plugin events se bhi trigger |
| **Work + computer** | **"Online, connected computer"** par approved tools, **offline ho to nahi** |
| **ChatGPT inspection** | Linux, Python 3.13.5, `/mnt/data` files **tool calls ke beech** bachti hain, **App Server aur model-serving process nazar nahi aaye** |
| **Unknown** | **Regular chat Codex harness par?** Conversation harness aur inference **kahan?** Environments **kab banate/mitate**? |
| **4 alag kaam** | **Inference, agent loop, tools chalana, durable state** |

## One-Line Takeaway
> **Claude aur ChatGPT (Codex, Work) ke stacks ki shakal ek hai (app aur backend, harness sandbox mein, model), farq saboot ka hai: Claude ka harness observed hai aur Codex ka OpenAI ne document kiya (Work ke cloud tasks bhi usi Codex harness par), jab ke regular ChatGPT chat kahan chalti hai ye unknown hai, aur dono mein inference, agent loop, tools aur durable state alag kaam hain jo alag boundaries ke peeche rakhe ja sakte hain.**

Agla page **Are Claude and ChatGPT now AI Worker platforms?** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.