# Side by Side: Quick Revision Notes

## Main Idea
- Ye page **Claude, ChatGPT** aur **open-source (OpenCode)** ko **feature by feature compare** karta hai.
- **OpenCode** ko **Part III** mein Claude Code aur Codex ke saath cover kiya jata hai.
- **"Not documented"** = feature product ki **documentation mein nahi mila**, ye **nahi** ke wo **impossible** hai.

## Feature Map (Teeno Compare)
| Aap kya chahte ho | **Claude** | **ChatGPT** | **OpenCode** |
|---|---|---|---|
| **Delegated job shuru karna** | Kisi bhi conversation mein **ask** karo, Claude khud decide karta hai kab request **task** bane | Message box ke upar **Work toggle** chuno | **Coding agent** se kaho |
| **Technical work, software** | **Code tab** (Claude Code), programming ke ilawa bhi useful | **Codex**, software ya jahan **technical detail** chahiye | **OpenCode**: terminal, desktop app ya editor mein |
| **Model chunna** | **Claude models** | **OpenAI models** | **75+ providers**, aapke **apne computer** par chalne wale models samet |
| **Finished work** | **Docs, Slides, Sheets, Design, Data, Whiteboard, Motion** artifacts, plus files | **Documents, spreadsheets, presentations, web apps, Slides, Sites** | **Files aur code** |
| **Team ke saath kaam** | **Docs/Slides** artifacts **share**, team **Claude ke saath edit** karti hai | **Space** mein pages aur Slides share, **comment** se ChatGPT se edit maango | Apne tools se (jaise **GitHub**) |
| **Apps aur methods** | **Connectors, skills, plugins** | **Plugins** (**"@"** se), **skills**, **site tools** | **MCP servers** aur **skills** |
| **Cloud work kahan chalta hai** | Har session ki apni **VM**, idle par **pause**, wapas lene ke baad **fresh** se replace | **VM-backed sandboxes** jo tasks mein **reuse** ho sakte hain, **saved state** ke saath | Aapke **apne computer** par, jab tak khud kahin aur **host** na karo |
| **Parallel work** | **Nested sessions**, **coordinating session**, **Projects** (cloud threads) | **Parallel chats, projects, worktrees, Codex Cloud** | Ek project mein **kai agents** parallel |
| **App ko khud badalna** | **Mods** | **Not documented** | **Open source code** jo aap badal sakte ho |
| **Kitni azadi se kaam karta hai** | Poori conversation ke liye **Auto/Manual**, Code tab mein **aur modes** | **Ask for approval, Approve for me (auto-review), Full access, Custom** | **Configurable permissions** |

## 5 Aur Features (Sirf Anthropic aur OpenAI Document Karte Hain)
| Feature | **Claude** | **ChatGPT** |
|---|---|---|
| **Shareable live tools** | **Artifacts** jo aapke **connected apps** padhte hain aur **Claude ko call** kar sakte hain | **Sites** jo apna **data badalne** par update hoti hain |
| **Browser aur aapka computer** | **Built-in browser, Claude in Chrome, computer use** | **Built-in browser, cloud browser, ChatGPT in Chrome, computer use, Record & Replay** |
| **Door rehte hue kaam** | **Cloud tasks/sessions, Remote Control, keep-awake** | **Cloud Work, Codex Cloud, Codex Remote** |
| **Finish line tak kaam** | **/goal**, har turn ek **alag model** se judge hota hai | **Codex goal mode**, **token budget** se bounded |
| **Scheduled aur triggered work** | **Scheduled tasks**, aur **cloud tasks** jo **GitHub event** ya **doosre program ki request** par shuru hon | **Scheduled tasks**, **Gmail, Slack, GitHub** aur **plugin events** par triggers |

- **Cloud work kahan chalta hai** wali row **Behind the Screen** mein **aasan words** mein, aur **The Architecture** mein **evidence** ke saath samjhayi gayi hai.

## What They Now Share
- Dono apps **MCP** ke zariye **outside tools** se connect hoti hain.
- Isliye **Part III** mein aap jo **connector** banate ho wo **dono apps** (aur **OpenCode**) ke liye kaam kar sakta hai.

## Where They Differ
- **Claude:** request **ek conversation** mein jati hai, jahan Claude **quick answer** aur **task** (files, browser, apps, screen) mein se **decide** karta hai. **Permission setting (Auto/Manual)** poori conversation par lagti hai.
- **ChatGPT:** aap **Chat** (answer ke liye) ya **Work** (files, browser, apps, screen ke liye) **khud chuno**, aur **Codex** hands-on tasks ke liye alag workspace hai. **Permission mode** hai: **Ask for approval, Approve for me, Full access, Custom**.
- Task chunne se **unlimited authority nahi** milti. **Permission settings** control karti hain worker kya kar sakta hai.

**Sabse important farq:**
- **Permission kaise set hoti hai** (table ki **aakhri row**) AI Worker ke liye sab se zaroori hai.
- Delegate karne se pehle **mode ka naam nahi**, ye padho ke wo **actually kya allow** karta hai.
- **Kaam kaun shuru karta hai** (pehli row) **narrow** ho raha hai (*reported*), isliye **app isi par mat chuno**.
  - **2 Nov 2026** ko OpenAI ne bataya ke wo **Chat aur Work tabs ko merge** karega (pehle **chhote group** ke liye), jab ke **Codex alag** rahega. Phir ChatGPT bhi Claude ki tarah **ek conversation** se kaam shuru karega.

## Where Open Source Fits
- **OpenCode** ek **coding agent** hai, **everyday delegated work** ke liye **desktop app** nahi.
- **Strength = choice:** **kai providers** ke models chalata hai, **aapke apne computer** ke models samet. Ye tab matter karta hai jab **cost, data location** ya **vendor independence** pehle ho.
- **Non-developer** ke liye shuru karne ki **aasan jagah** abhi bhi **dono vendor apps** hain.

## What the Comparison Cannot Tell You
- Kisi vendor ki documentation ye **nahi batati**: kaun sa app **behtar reason** karta hai, **spreadsheet mein kam errors** karta hai, **zyada web tasks** poore karta hai, ya aapka **data zyada safe** rakhta hai.
- **Aasan interface** friction kam kar sakta hai, lekin **sahi result** ya **sound permission boundary** ki jagah **nahi** le sakta.
- **Sirf ek hi fair comparison hai:** **same job, same inputs, same "Done when" sentence, same limits**, **kai baar** chalao, aur results ko **har run ki chhodi hui files** se check karo, **worker ke apne kaam ke account** se **kabhi nahi**.

## Quiz Answer
**OpenCode ki main strength: ye kai companies ke models use kar sakta hai, apne computer par bhi.** (Option **D**)

## One-Line Takeaway
> **Dono apps lagbhag barabar kaam karti hain. Asli farq permissions ka hai, aur apps ko fairly compare karne ka sirf ek tareeqa hai: same job do aur results khud check karo.**