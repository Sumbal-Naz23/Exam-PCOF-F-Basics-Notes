# ChatGPT 2.0: Quick Revision Notes

## Main Idea
- **Agar aap software nahi banate**, to **2 parts skip** karo (ye **builders** ke liye hain):
  1. **Where ChatGPT's work actually runs**
  2. **Codex in the same app**

## One App for Chat, Work and Codex
OpenAI ka naya **desktop app** teen tareeqe ek app mein laata hai. Ye **har ChatGPT plan** ke saath aata hai (**free** samet), **Mac aur Windows** par chalta hai, aur download page par ab **Linux** bhi hai.

| Mode | Kya hai |
|---|---|
| **Chat** | **Everyday conversation**: aap poochte ho, ChatGPT jawab deta hai |
| **Work** | **Lambe jobs** ke liye. Ye ek **agent** hai (AI jo job **steps** mein karta hai, sirf jawab nahi deta). Aapke **apps aur files** se **information jama** karta hai, project ko **steps** mein todta hai, **ghanton** kaam kar sakta hai, aur **finished materials** deta hai |
| **Codex** | OpenAI ka **coding agent**, apne **view** aur apni **history** ke saath |

**Kaise chuno:**
- Message box ke upar **toggle** se **Chat ya Work** chuno. **Codex** alag se switch hota hai.
- **Chat aur Work** ki conversations ki **ek hi list** hoti hai.
- **Projects** related **chats, files aur instructions** ek saath rakhte hain (Chat aur Work dono ke liye).

**Plans:**
- **Free, Go, Plus, Pro:** ek **person** ke liye.
- **Business, Enterprise, Edu:** **companies, large organizations, schools** ke liye.
- **Workspace** = company ya school ka **shared ChatGPT account** (apni settings aur administrators ke saath).

**Models (17 Nov 2026 se):**
- **Work aur Codex** mein sab se naye: **GPT-6.2 Sol** aur **GPT-6.2 Astra**.
- **Chat** mein **GPT-6.7** dikhta hai.
- Aapko kaun sa dikhe, ye aapka **plan aur workspace settings** decide karti hain.
- Chat ke jawab mein **text** ke saath **interactive charts, comparisons**, aur chhote **tools** (jaise **calculator**) bhi aa sakte hain.

## What Work Can Do
| Ability | Detail |
|---|---|
| **Files aur apps ke saath kaam** | **Desktop app** mein aapke computer ki **files aur apps** use kar sakta hai. **Cloud** mein shuru kiya hua kaam **web** aur **phone** par bhi chalta rehta hai |
| **Browser** | **Built-in browser** research aur web tools ke liye. Kuch websites par **site tools (WebMCP)** use kar sakta hai. **Cloud browser** (alag computer par) bhi use ho sakta hai |
| **Aapka computer** | **Computer use**: ChatGPT **click, type** aur files **apps ke beech move** karta hai (**background** mein, ek baar ya **scheduled task** mein). **Mac par Record & Replay**: aap workflow **ek baar dikhao**, ChatGPT usay **skill** (saved way of doing a job) bana leta hai |

**Cloud browser ke baare mein zaroori:**
- Uske **apne sign-ins** hote hain. Website login maange to aap **cloud browser ke andar dobara log in** karte ho.
- Wo aapke **apne browser ke passwords** ya **open tabs kabhi use nahi** karta.
- Alag: **ChatGPT browser extension** Chrome (aur kuch aur browsers) ke **sidebar** mein ChatGPT add karti hai.

## What Work Makes and Shares
- **Finished work:** **documents, spreadsheets, presentations, web apps**, aksar aapke **templates** aur **reference files** ke mutabiq.
- **Sites (beta):** **interactive web apps** (dashboards, trackers, internal portals). **Team** ya **public** ke saath share kar sakte ho. Peeche ki information badle to ChatGPT site ko **update** bhi kar sakta hai.
- **Slides:** **conversation, file, outline ya template** se presentation. **Brand style** supply karo to wo use karta hai. *"Create a slide deck from this chat"* kaho aur deck **slide editor** mein khulta hai (text, charts, tables, images **khud edit** kar sakte ho).
  - Decks **Space** (ChatGPT ka **shared area** pages aur decks ke liye) mein rehte hain. Logon ko **view ya edit** ke liye invite karo.
  - Teammates slide ka **hissa select** karke ChatGPT se change karwa sakte hain.
  - **Speaker notes** ke saath ChatGPT se **present** kar sakte ho.
  - **Web par** **PowerPoint, PDF, Google Slides** mein **copy export** hoti hai. **Live deck Space mein** rehta hai.

## How Work Connects, Repeats and Remembers
- **Apps use karna:** **Plugins** ChatGPT ko aapke tools se jodte hain (**Slack, Teams, Google Drive, SharePoint, email, calendars, CRMs**). **CRM** = wo system jis se company **customers ko track** karti hai. ChatGPT sahi plugin **khud** chunta hai, ya aap **"@"** aur naam type karo.
  - **Dhyan do:** ChatGPT apne **connectors** ko **plugins** kehta hai. **Claude** mein **plugin** = **skills aur connectors ka package**.
- **Skills:** ChatGPT har baar **same tareeqa** follow karta hai (**results phir bhi check** karne hain). Jo achha laga usay **skill** banane ko kaho, ya **built-in skill creator** ko describe karo, ya **editor** mein likho, ya **skill file upload** karo. Fit hone par ChatGPT **khud** use karta hai. **Scheduled task** mein **"$"** aur naam type karke bhi bula sakte ho.
- **Schedule ya event par chalna:** scheduled tasks **ek baar**, **schedule** par, ya **change ke liye watch** karne ke liye chalte hain. **Connected app** mein kuch hone par bhi shuru ho sakte hain (naya **Gmail** message, **Slack channel** mein naya message, **GitHub pull request** ki activity). Plugins apne **events** bhi **MCP** se bhej sakte hain.
- **Remember:** **Memory** on karo to ChatGPT aapki chats se **useful preferences aur details** yaad rakh sakta hai. Plan ke hisaab se **saved files** aur **connected apps** (jaise **Gmail**) bhi use kar sakta hai.
- **Chats private rakhna:** chat ko **4-digit PIN** se **lock** karo (phone par **Face ID/Touch ID/device unlock** bhi). Locked chat **regular history aur search** se **gayab** ho jati hai, aur **Projects > Locked chats** mein milti hai.
  - Locking **device use karne walon** se chhupata hai, lekin ye **encryption nahi** hai.
  - **PIN bhool gaye** to reset ka **sirf ek tareeqa** hai, jo **saari locked chats delete** kar deta hai.

## Where ChatGPT's Work Actually Runs (For Builders)
- OpenAI ke **cloud computers** ko **sandboxes** kehte hain, har ek **OpenAI ke servers** par **virtual machine** se backed. Tasks ke beech **saved work** ko **state** kehte hain.
- **Delete turant nahi hota:** task khatam karna ya chat delete karna **sab kuch** foran nahi hatata. **Workspace ki retention settings** tay karti hain data aur **state** kitni der **rakha** jata hai.
- **Cloud environment ko ye nahi milta:** aapki **local files, installed apps, browser sign-ins, company network**.
- **Aapke computer par steps:** Work task kuch steps aapke **connected computer** par chala sakta hai, jo **online** hona chahiye. **Offline** ho to **existing task cloud** mein jari reh sakta hai, lekin **aapki files ke bina**.
- **Desktop app aur Codex ka local work** aapke computer par chalta hai, **VM mein nahi**. Wo **operating system ke sandbox** ke andar chalta hai, jiski limits aapka **permission mode** tay karta hai. (**Permission mode** = ChatGPT bina poochhe kya kar sakta hai.)

## Codex in the Same App (For Builders)
- **Codex : ChatGPT :: Code tab : Claude.** OpenAI kehta hai ise **research, documents, presentations** aur doosre **knowledge work** ke liye bhi use kar sakte ho. Codex **developer views** aur **technical detail** add karta hai, jo tab zyada kaam ate hain jab software **banaya, review aur test** hota hai.

**Codex kya kar sakta hai:**
- Change ko seedha uske **view** mein **edit**.
- **Pull requests** ko **side panel** mein **review**.
- Ek project mein **kai repositories** par kaam.
- Har chat ko apni **repository ki copy** (**worktree**) taake **saath chalti jobs** na takraaen.
- **Codex Cloud** mein (OpenAI ke computers par) **kai coding tasks** ek saath.
- **Goal mode:** Codex ko **ghanton ya dinon** tak ek goal par rakhta hai. Wo tab rukta hai jab Codex **goal complete** judge kare, ya **token budget** khatam ho. (**Token** = text ka chhota tukda, **token budget** = model kitna text **padh aur likh** sakta hai.)
- **Codex Remote:** **phone** se aapke computer par chalte **Codex session** ko **follow aur steer** kar sakte ho (**ChatGPT mobile app** ke **Remote tab** mein).

## Permissions and Governance
Desktop app mein **permission modes** mein se ek chuno:

| Mode | Kya karta hai |
|---|---|
| **Ask for approval** | **Project folder** ke andar kaam karta hai. Folder ke **bahar edit** karne ya **internet** use karne se pehle **poochta** hai |
| **Approve for me** | Wahi **folder limits**, lekin approval requests **auto-review** (ek **reviewer model** jo har request check karta hai) ko jaati hain. Sirf **risky** actions ke liye **aap se** poochta hai |
| **Full access** | **Files aur internet** par **koi limit nahi** |
| **Custom** | **Settings file** ke rules lagata hai |

- **Cloud browser** mein kisi website par **jaane** ki permission aur uspe **serious action** (jaise **purchase**) ki permission **alag** hoti hai.
- **Companies** mein **administrators** tay karte hain: kis ko **access**, ChatGPT kin **tools** se connect ho, aur kaun se **actions** allowed hain. Wo **Compliance API** se Work ki **conversations aur actions** dekh sakte hain (OpenAI ke words mein **"to support enterprise oversight"**, yaani company ki apni checks).
- Har plan mein **usage allowance** hota hai (kaam ki wo miqdar jo aap **reset** ya **zyada kharidne** se pehle maang sakte ho). **Complex tasks** quick questions se zyada use karte hain. **Work aur Codex ek hi allowance share** karte hain.

## Briefing ChatGPT
- OpenAI ki **prompting advice Anthropic se milti julti** hai. Batao: **goal, relevant context, constraints, evidence required, success criteria, output format**.
- **Har instruction ek baar** likho.
- **Kaun se actions approval maangte hain** (jaise **sending, deleting, buying**) **ek baar** batao. **"Ask first" bar bar** likhne se model **safe steps** par bhi **ruk** jata hai.
- **Reasoning effort** (OpenAI ka **effort** ka naam) **medium** se shuru karo, aur sirf tab badhao jab **faida time aur cost ke laayak** ho.
- Chalta hua **prompt chhota** karna ho to **ek waqt mein ek group** of instructions hatao, phir **wahi test tasks dobara** chalao aur results **compare** karo.
- Isliye **ek hi brief dono apps** par chalta hai, aur book briefing **ek baar** sikhati hai, har app ke liye alag nahi.

## Quiz Answer
**Claude ke liye likha hua achha brief ChatGPT Work mein bhi wahi use karo, kyunke wo dono par chalta hai.** (Option **B**)

## One-Line Takeaway
> **ChatGPT ek app mein Chat, Work aur Codex deta hai. Work lambe jobs karta hai aur permission modes control karte hain wo kitna bina poochhe kar sakta hai, aur ek hi brief dono apps par chalta hai.**