# Claude 2.0: The Code Tab and Running Work: Quick Revision Notes

## Main Idea
- **Code tab** = Claude desktop app ka wo hissa jahan **Claude Code** files aur folders par kaam karta hai.
- **Session** = Claude ke saath ek **conversation**, jis ki apni **history** aur apna **folder** hota hai.
- Jab session Anthropic ke computers par chale to wo **cloud session** hai.
- **Agar aap software nahi banate**, to sirf 3 parts padho:
  1. **Keeping the work running when you step away**
  2. **Projects**
  3. **Briefing Claude 2.0**
- Baaki parts **"For builders"** ke hain (jab zaroorat ho tab dekho).

## The Code Tab's New Layout (For Builders)
Code tab mein **3 columns** hain:
1. **Left:** **Sidebar** (aapke sessions ki list).
2. **Middle:** **Conversation**.
3. **Right:** **Session rail** (conversation ke saath cards ka column, show/hide kar sakte ho).

**Session rail ke cards:**
| Card | Kya dikhata hai |
|---|---|
| **Environment** | Session kahan chal raha hai (**computer, cloud, remote machine**), kaunsa **folder**, aur **Remote Control** ka switch |
| **Context** | Session ka **context** kitna bhara hai |
| **Changes** | Session ne **kya change** kiya. Har change khol kar **comment** kar sakte ho |
| **Fourth card** | **Background** mein kya chal raha hai (Anthropic ki documentation mein naam nahi) |

- **Context** = wo sab kuch jo Claude **ek saath yaad** rakhta hai: aapke messages, plus **connectors, skills, agents** (helpers jinhe Claude kaam de sakta hai) aur **memory files**.
- Context card se pata chalta hai kaun sa connector ya memory file aapke kaam ki **jagah ghair** raha hai.
- Context **full** ho to Claude **compact** karta hai: purani detail ko **short summary** se replace karta hai. Khud karna ho to type karo **/compact**.
- Poore breakdown ke liye **/context**.

**Panes** (conversation ke saath extra windows): **terminal** (commands type karne ki window), **changes** list, **browser** (jo Claude bana raha hai uska preview), **files**, aur **plan/background tasks**.

**Non-technical users ke liye 2 settings:**
- **Computer par** chalte session mein **files pane** mein file khud **edit** kar sakte ho. **Cloud session** mein files **view-only** hain, isliye Claude se change maango.
- **Ctrl+O** conversation ke **3 views** badalta hai:
  - **Normal:** har step ki **short summary**.
  - **Thinking:** Claude ki **thinking** bhi dikhti hai.
  - **Verbose:** **har step** dikhta hai.
  - Technical detail se bachne ke liye **Normal** mein raho.

## Asking Without Interrupting (For Builders)
| Feature | Kya karta hai |
|---|---|
| **Side chat** | Main conversation badle bina **sawal** poocho. **/btw** ya keyboard shortcut se. Wo main conversation **padh** sakta hai, lekin wahan kuch **wapas add nahi** hota. App ise **save nahi** karta, to **app band** karne par **gayab** |
| **Fork** | Conversation ko ek chune hue point se **naye session** mein copy karta hai, taake **original badle bina** alag direction try karo |
| **Rewind** | **/rewind** session ko **pehle point** par le jata hai (**undo** ki tarah) |
| **Split view** | **Do sessions side by side**. Sidebar mein session par **right-click** > **Open in**, ya **Option-click** (Windows par **Alt-click**) |

## Keeping the Work Running When You Step Away
- **Remote Control:** aapke computer ke session ko **Claude mobile app** aur **claude.ai** se jodta hai. Phone se session **read** kar sakte ho, **questions** ke jawab de sakte ho, aur **requests approve** kar sakte ho. Session phir bhi **aapke computer** par chalta hai.
  - Ek session ke liye **Environment card** ka switch. Har naye session ke liye **Settings > Connect new sessions to Remote Control**.
- **Keep computer awake:** app ke kaam ke dauran computer ko **khud sone** se rokta hai. **Laptop ka lid band** karne se phir bhi **sleep** ho jata hai.
- **Cloud sessions:** Anthropic ke computers par chalte hain, isliye **laptop band** hone par bhi **continue** hote hain. Lekin cloud session aapke computer ki **files nahi dekh** sakta. Wo sirf wahi use karta hai jo aap do (jaise **GitHub repository** ya **uploaded files**).
- **Scheduled tasks:** set time par **session shuru** karte hain.
  - **Local task (Desktop task):** aapke computer par chalta hai, isliye **app open** aur computer **awake** hona chahiye.
  - **Cloud task:** **computer ke bina** chalta hai. Doosre program ki **request** par ya **GitHub** par kuch hone par (jaise naya **pull request**) bhi start ho sakta hai.

### /goal
- **/goal** command Claude ko tab tak kaam karwata hai jab tak aapki set ki hui **condition** poori na ho. Aap **finish line** batate ho.
- Misal (Brightline): *"Invoices folder ke **saare 15 invoices** par **pay, hold ya ask** decision ho, aur **run total checking program se match** kare."*
- **Turn** = kaam ka ek stretch jo Claude ke **stop** karne par khatam hota hai.
- Har turn ke baad ek **alag chhota model** (**evaluator**) conversation padhta hai aur judge karta hai ke condition poori hui ya nahi. Nahi hui to Claude **dusra turn** shuru karta hai (aap se poochhe bina).
- **Goal 3 surton mein khatam** hota hai: condition **meet** ho, checker use **impossible** judge kare, ya turn ek **error** par fail ho jis ko aap fix karo (jaise **credit balance khatam**).
- Khud clear karne ke liye: **/goal clear**.

**2 cautions:**
1. Aisi finish line likho jo **Claude ka output dikha sake**, *"make it great"* jaisi nahi.
2. Evaluator sirf **conversation padhta hai**. Wo **files nahi kholta**, kuch **dobara run nahi** karta. Isliye ye **second opinion** hai, **independent check nahi**. **Goal meet hona = evidence** ke kaam **khatam** hai, **agle action ki permission nahi**.

## Where the Work Actually Runs (For Builders)
- **Idle sessions:** cloud session kaafi der **idle** rahe to Anthropic uski **virtual machine wapas** le leta hai. Dobara kholne par Claude **fresh** machine shuru karta hai. **Conversation wapas aati hai**, lekin jo kaam **background** mein chal raha tha wo **wapas nahi** aata. Claude batata hai **kya ruka**, taake aap dobara chala sako.
- **What it can reach:** by default cloud session sirf **allowed list** ki websites tak jata hai (**GitHub** aur **software packages** ki jagahein). Saara **internet traffic** Anthropic ke **security proxy** (machine aur internet ke beech filter) se guzarta hai.
  - Cloud environment set karne wala list **widen** kar sakta hai, **har website allow** kar sakta hai, ya **bahar ki websites block** kar sakta hai. Phir bhi **GitHub, connectors** aur **Anthropic ki service** tak access rehta hai.
  - Aapki **GitHub keys machine ke bahar** rehti hain. Request nikalte waqt **Anthropic ke servers** unhe add karte hain.

## Three Ways to Run Several Things at Once (For Builders)
| Aap kya chahte ho | Use karo | Har naye session ko shuru mein kya pata hota hai | Laptop band par chale? |
|---|---|---|---|
| Ek bari job ko **parallel parts** mein todna | **Nested sessions** | Jo **main session** batata hai | **Sirf cloud** mein ho to |
| **Pehle se chalte** sessions ko track karna | **Coordinating session** | Aapke doosre sessions (jaise wo padhta hai) | **Nahi** |
| **Ongoing related work** ka stream | **Project** | **Project instructions**, plus cloud mein **memory** | **Haan**, by default |

- **Nested sessions:** ek job ke **side jobs**, har ek apne **side session** mein. Kabhi Claude ek **card** dikhata hai jo related work suggest karta hai; **Start** button us kaam ko **doosre session** mein chalata hai, aur sidebar mein wo current ke **neeche** list hota hai. (Anthropic sirf ye **cards** document karta hai; walkthroughs mein **zyada** dikhta hai, un par **plan na** karo.)
- **Coordinating session:** ye **button nahi**, **kaam karne ka tareeqa** hai. Har Code session doosre sessions ko **list, read, message, rename, archive** kar sakta hai. Ek session ko **control center** banao aur poocho *"what's waiting on me?"*. Wo aapke **20 sabse recent active sessions** (is computer par) dekhta hai. **Cloud sessions nahi** dekhta.
- **Parallel work plan ki limits zyada tez** use karta hai. **Standing context** (connectors, skills, memory files) **har naye session** mein load hota hai, aur har side-chat sawal **main conversation dobara** padhta hai. **2 sessions** se shuru karo, bharosa hone par aur badhao.

## Projects: One Conversation That Runs the Work
- **Project** = ek chat (**project conversation**) jahan Claude kaam **coordinate** karke **hand out** karta hai. **Code tab**, **claude.ai/code** aur **mobile app** mein milta hai.

**Work kaise chalta hai:**
- Misal: *"Is hafte ke 15 supplier invoices check karo, owner ke liye payment summary draft karo, aur supplier contact list update karo."*
- Claude **3 threads** (alag sessions) shuru karta hai, har job ke liye ek, aur har ek aapke message ke neeche **card** ki shakal mein dikhta hai.
- Har thread ka **apna context** hota hai, kaam ke dauran **plan** dikhata hai, aur khatam hone par **project conversation** ko **report** karta hai.
- **Quick question** ka jawab wahin mil jata hai. **Follow-up** us thread ko jata hai jo us area mein pehle se kaam kar raha ho.
- Thread ke beech mein **unrelated** cheez maango to Claude **naya thread** offer kar sakta hai (*reported*). **Ek thread, ek job** achhi habit hai.

**Thread ko steer karna:**
- Thread ke **card** par click karo: **padho** kya kiya, **seedha likho**, ya **stop** karo.
- **Permission request** apne **thread ke andar** wait karti hai. Project conversation mein "go ahead" kehne se wo thread tak **nahi pohanchta**. Isliye request ka jawab **thread mein** do.

**Project conversation saaf rehti hai:**
- Wo sirf wo dekhti hai jo threads **report** karte hain, **har step nahi**. Wo **recent messages, recent threads** aur project ki **memory** se kaam karti hai, poori history se nahi. Isliye project ke chalne tak **sharp** rehti hai.
- Poocho *"where are we with everything?"* aur wo kisi thread ko khole bina jawab deti hai.

**Context ek baar dalo:**
- **Project instructions:** wo **brief** jis se har naya thread shuru hota hai (**16,000 characters** tak). Batati hain project **kis liye** hai, thread **apna kaam khud kaise check** kare, **kuch missing** ho to kya kare, aur kya **aapki approval** maangta hai. **Project settings > Memory > Project instructions** mein likho.
- **Project memory:** wo **requirements, decisions, pitfalls** jo Claude kaam karte hue **likhta** hai. Ek thread ko **correct** karo to Claude se kaho **yaad rakhe**, phir har **agla cloud thread** usi ke saath shuru hota hai.
- **Library:** har wo file jo aapne **add** ki aur jo threads ne **banayi**. **Overview pane** (project conversation ke saath panel) ka tab hai. **Threads tab** threads ko **state** se sort karta hai: **Waiting on you, Working, Ready for review**.
- **Cloud by default, computer jab zaroorat ho:** cloud threads laptop band hone par bhi **chalte** hain, aur phone se **check/steer** kar sakte ho. Agar job ko sirf **aapke computer** ki files ya tools chahiye: **+ menu** se **Work locally** (desktop app mein **Work in a local folder**) chuno, aur folder **allow** karo. Wo thread **Remote Control** ke zariye **aapke computer** par chalta hai, **sirf jab computer awake** ho. Wo **project instructions** se shuru hota hai lekin **memory** ke bina.

### Project Shuru Karne Se Pehle 4 Cheezein Check Karo
1. **Model aur effort:** project threads **Opus** par, **high effort** par shuru hote hain (aam **medium** nahi). Ye plan ki limits **sabse tez** use karta hai. **Project settings > General** mein **Thread model** aur **Thread effort** pehle check karo.
2. **Connectors:** cloud threads aapke **claude.ai account** ke connectors use kar sakte hain. **Project conversation khud** connectors use **nahi** kar sakti, isliye jab job ko connector chahiye, wo **thread** ko di jati hai.
3. **Skills aur settings:** cloud threads aapke **computer** ke **skills, plugins, connectors, settings load nahi** karte. Zaroori skills **claude.ai account** mein on karo, aur plugins **Project settings > Plugins** mein add karo.
4. **Who can use it:** project **sirf aapka** hai. Sirf aap kaam bhejte ya threads dekhte ho, aur wo **aapke apne connectors** use karta hai.

**Project kab use karein:**
- Jab **goal ek session se lamba** ho aur **tasks banata rahe** (jaise weekly payment run aur uske follow-up questions).
- **Ek task, ek session** mein ho to **normal session** use karo.
- Agar **har task ko aapka computer chahiye** to **local sessions** use karo.

## Mods: Changing the App Itself (For Builders)
- **Mods** = chhote programs jo Claude Code ka **look aur behavior** badalte hain. Aap **describe** karte ho (jaise *"ek mod banao jo message box ke upar mera weekly usage dikhaye"*), Claude **likhta, install** aur **reload** karta hai.
- Mod **pane**, **band** (message box ke upar patli strip), **notification** add kar sakta hai, **permission request** ka jawab de sakta hai, **tool call** (jab Claude koi tool use karta hai, jaise command chalana ya file edit karna) ko **rewrite ya block** kar sakta hai, aur tool ke result se **secrets chhupa** sakta hai.
- **Mods sandboxed nahi hain:** unhe aapke computer par **Claude Code jitna hi access** hota hai. Isliye sirf wo mods install karo jo **aapne padhe** hon ya **trusted source** se hon.
- **Companies** mein **administrators** decide karte hain kaun se plugin sources allowed hain. **Managed settings** wale computers aur **Team/Enterprise** plans par ek **built-in safety mod** pehle load hota hai aur **sabse risky changes** block karta hai.

## Briefing Claude 2.0
**Anthropic ki Opus 5.5 ke liye 3 guidance:**
1. **Medium effort** (default) se shuru karo, aur apne kaam par doosre levels test karo.
2. **Done** ki **condition shuru mein** batao.
3. **"Carefully think karo"** wali instructions **hata do**. Model khud decide karta hai kitna sochna hai, aur **effort setting** hi main control hai.

**Panaversity ki 3 aur habits:**
1. Agar kaam **ek request** mein fit ho to **poora task ek message** mein do.
2. **Bari deliverable** ko **stages** mein todo, aur **agle stage se pehle** har stage check karo.
3. *"Double-check everything"* jaisi lines **chhod do**, kyunke **specific "done" condition** kahin zyada kaam karti hai.

Ye sab **four parts of a brief** se match karte hain (**One job, start to finish**).

**Brief ke end mein likho:**
> *"Show what you checked and what the checks found, and list anything you could not verify."*
- Is se aap **evidence** review karte ho, **claim** nahi.
- Agar pata na ho aap kya chahte ho, to Claude se kaho ke wo aap ka **interview** le jab tak wo khud **brief likh** sake. Phir us brief se **fresh session** shuru karo.

## Quiz Answer
**Context card dikhata hai: Claude ek waqt mein kitna kuch "yaad" (hold) kar raha hai.** (Option **D**)

## One-Line Takeaway
> **Code tab mein kaam sessions, projects aur /goal se chalta hai, lekin goal meet hona sirf evidence hai, permission nahi, aur final check hamesha aap karte ho.**