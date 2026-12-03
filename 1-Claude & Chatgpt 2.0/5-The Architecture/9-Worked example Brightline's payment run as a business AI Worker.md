# Worked Example: Brightline's Payment Run as a Business AI Worker: Quick Revision Notes

## Is Page Ka Point
- Ye **One job, start to finish** wale Brightline Wholesale Supply ke **Friday payment run** ko **ek qadam aage** le jata hai.
  - Wahan **AI Worker sirf suggest** karta tha aur **payment officer pay** karta tha.
  - **Brightline's payment run, behind the screen** ne weekly version **seedhe lafzon** mein bataya tha. Ye page **engineering** add karta hai.
- **Ye Claude features se bani ek misaal (illustration) hai**, saath mein **qareeb tareen OpenAI equivalent**. **Vendor ka reference architecture nahi.**
- Note: baaki page **builders ke liye**, pehli baar skip kar sakte ho.

> **Poore design ka ek usool:**
> **Sandbox kaam karta hai. Database record rakhta hai. Connector tay karta hai ke kya allowed hai.**

## Do Alag Kirdar
| Kirdar | Kya karta hai | Kya nahi karta |
|---|---|---|
| **Reconciliation run** (weekly) | Invoices **check** karta hai aur payments **propose** karta hai | **Kabhi pay nahi karta.** **Payment tool tak uski access nahi** |
| **Payment caller** | **Har payment** karta hai: **payment officer**, ya **payment worker** jis ki **narrow scope** sirf approvals padhna aur payment tool call karna hai | |

### 4 Naye Terms
| Term | Matlab |
|---|---|
| **Authoritative state** | **Facts ki wo ek copy jo gina jata hai**, **system of record** mein rakhi jati hai |
| **Transaction** | **Changes ka group** jo **saath saath kamyab ya naakam** hota hai |
| **Unique constraint** | **Ek hi value dobara store hone se rokta** hai |
| **Payment intent** | **Ek approved payment ka record jo hone ka intezar kar rahi hai** |

## Design Table (Claude vs OpenAI)
| Role | **Claude** | **Qareeb tareen OpenAI** |
|---|---|---|
| **Trigger** | **Weekly cloud scheduled task** | ChatGPT scheduled task (Work) |
| **Invoice policy aur matching rules** | **Skill** (`SKILL.md` file) jo run **har baar load** karta hai | **Codex** mein skill |
| **Agent loop aur model** | **Claude Code harness + Claude model** | **Codex harness + OpenAI model** |
| **Kaam kahan chalta hai** | **Har run ke liye fresh cloud sandbox** | **VM-backed cloud sandbox**, jo Work **tasks ke beech dobara use** kar sakta hai |
| **Authoritative state** (invoice status, approvals, payment intents) | **Aapke MCP connector ke peeche database**, **transactions aur unique constraints** ke saath | Wahi, **MCP server** ke peeche |
| **Review interface** | **Claude Sheets artifact** jo **har run link se database rows se refresh** karta hai. **Ye copy hai, system of record nahi**, aur **approval yahan record nahi hota** | **Connected app** mein review view |
| **Invoices aur payments** | **Accounting system**, **usi connector** se | Wahi |
| **Approval** | **Alag approval page** se, **named person** ke zariye, **database mein record**. **Connector bina valid approval record ke kisi payment ko reject** karta hai | Wahi. **Codex ki approval policy ek prompt** add kar sakti hai |
| **Payment caller** | **Payment officer**, ya **sirf payment scope wala alag payment worker.** **Reconciliation run kabhi nahi** | Wahi |

> **Figure ka flow:** **Skill** reconciliation run ko rules deti hai (jo **kabhi pay nahi karta**) → run **status aur proposals** database mein likhta hai (connector ke zariye, **sirf propose scope**) → database **review artifact** ko feed karta hai (jo **sirf rows dikhata** hai) → **named person alag approval page** par approve karta hai, jo **approval database mein record** karta hai → **alag payment caller** payment connector call karta hai → connector **intent claim karte waqt approval check** karta hai, phir **accounting system** ko post karta hai, jo **har intent par ek hi baar** pay karta hai.

## What the Design Must Answer (5 Sawal)

### 1. VM invoice 8 of 15 par gayab ho jaye to?
- **Sirf invoice 8 ka adhura kaam** khota hai.
- **Naya kya hai:** status **kahan rakha jata hai.** **Har invoice ka status database mein**, connector ke zariye, **processing ke foran baad** likha jata hai. **Sirf sandbox mein kabhi nahi.**

### 2. Agla run kaise jaane ke kahan se resume karna hai?
- **Database se poochta hai** kaunse invoices **abhi reconcile nahi hue**, to **invoice 8 se** shuru hota hai.
- **Kabhi VM files, review artifact ya chat history par bharosa nahi.**

### 3. Payment kaun authorize karta hai?
**Named person alag approval page par approve karta hai.** Artifact **sirf rows dikhata** hai. **Approval page approval database mein likhta** hai.

| Pehlu | Detail |
|---|---|
| **Approval kis se bandhi hai** | **Exact payee, payee ka bank account, amount, currency aur invoice version** (jaise **hash**: in fields se bana **chhota fingerprint**) |
| **Kyun** | **Bank account badalna fraud ka mukhya raasta** hai, isliye **change approval ko void kar deta hai** |
| **Expiry** | Approval **tay waqt ke baad expire** |
| **Kaun kya kar sakta hai (separation of duties)** | **Approver wo na ho** jis ne worker ki access set ki. **Approver wahi intent ka payment caller bhi na ho** |
| **Check** | **Har payment se pehle connector valid, unexpired approval record dhoondta** hai. **Na mile to call reject**, chahe agent ya uske prompts kuch bhi karein |
| **`requiresUserInteraction` prompt** | **Doosri layer hai, safeguard nahi** |

### 4. Duplicate payments kaise rokte hain?
- **Har approved invoice ko ek stable payment-intent ID** milti hai, **unique constraint** ke tahat.
- Connector **approval padhta aur intent ko atomically claim** karta hai, **ek hi database transaction** mein. **Doosra claim fail.** **Check aur claim ke beech kuch badal nahi sakta.**
- Intent **claimed se paid** tak kaise jata hai aur **retry kaise safe** hai: *business-layer appendix*.
- **Alag number ke saath duplicate invoice** = **matching ka masla**: **reconciliation run isay flag** karta hai.

### 5. Artifact kis liye hai?
- **Sheets artifact reviewers ke liye copy** hai, har run refresh karta hai.
- Us mein wo cheezein **nahi** jo payments ko chahiye:
  - **Atomic writes** (sab ya kuch nahi)
  - **Concurrency control** (do writers takra nahin sakte)
  - **Recovery** (failure ke baad theek state tak wapas)
- Isliye wo **authoritative state kabhi nahi rakhta.**

## Where the Keys Live **[Inferred]**
| Rule | Wajah |
|---|---|
| **Payment key ko run ke environment par network secret mat banao** | Us environment ka **koi bhi session** key se payment API call karke **approval check skip** kar sakta hai. **Payment key MCP connector mein rakho** |
| **Reconciliation run ka apna connector token**, sirf **`record_status`** aur **`propose_payment`** scopes ke saath | **"Same connector" ka matlab "same scopes" kabhi nahi.** **Sirf payment caller ka token `execute_payment`** call kar sakta hai |
| **Task ek dedicated worker account** ka ho jo connector mein sign in kare, **payments approve karne wale insaan ka kabhi nahi** | Claude app mein scheduled task **owner ke connectors** use karta hai aur uske actions **"appear as you"** |

## Running It as a Project **[Inferred]**
- Wahi run **Claude project** mein bhi chal sakta hai: weekly task **project ke andar scheduled task** ban jata hai, to **har run ek thread** hai jo **project instructions aur memory** se shuru hota hai.
- Misal: owner exception list ka alag layout pasand kare → Claude **project memory** mein save karta hai, **baad ke threads usi se shuru**.
- **Payment policy ki tabdeeli** **skill mein naye, reviewed version** ke taur par jati hai, **memory mein kabhi nahi**, kyunke **memory enforced nahi** hoti.
- **Business layer nahi badalta.**

## Sources
- **Configure cloud environments**, Anthropic (verified **9 Nov 2026**): network secret ka masla.
- **Automate work with scheduled tasks**, Anthropic (verified **9 Nov 2026**): connectors ke zariye action **"appears as you"**.

## Quiz Answer
**VM invoice 8 of 15 ke dauran gayab ho jaye to kya khota hai?**
**B: Sirf invoice 8 ka adhura kaam.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Usool** | **Sandbox kaam, database record, connector tay karta hai kya allowed hai** |
| **Reconciliation run** | **Propose karta hai, kabhi pay nahi**, payment tool tak access nahi |
| **Payment caller** | **Payment officer** ya **sirf payment scope wala alag worker**, **kabhi reconciliation run nahi** |
| **Status kahan** | **Database mein**, har invoice ke baad (VM mein nahi) |
| **Resume** | **Database se** "abhi reconcile nahi hue" poocho |
| **Approval** | **Named person, alag page**, **payee + bank account + amount + currency + invoice version** (hash) se bandhi, **expire**, bank account badla to **void** |
| **Separation of duties** | **Approver ≠ access dene wala**, **approver ≠ payment caller** |
| **Safeguard** | **Connector valid approval check** karta hai; **`requiresUserInteraction` sirf doosri layer** |
| **Duplicate rokna** | **Ek stable payment-intent ID**, **unique constraint**, **atomic claim** (ek transaction) |
| **Duplicate invoice (alag number)** | **Matching problem**, run **flag** karta hai |
| **Artifact** | **Review ki copy**, **state nahi** (atomic writes, concurrency control, recovery nahi) |
| **Keys** | **Payment key connector mein**, network secret nahi; **alag scopes** (`record_status`, `propose_payment` vs `execute_payment`) |
| **Task ka owner** | **Dedicated worker account**, approver nahi |
| **Policy badalna** | **Skill ka naya reviewed version**, memory nahi |

## One-Line Takeaway
> **Business AI Worker mein sandbox kaam karta hai, database har invoice ka status aur approvals ka asli record rakhta hai, aur connector bina valid, payee-aur-amount se bandhi hui approval ke har payment reject karta hai (ek stable payment-intent ID par atomic claim se duplicate payment bhi nahi hoti), isliye VM kho jaye to sirf adhura kaam khota hai aur agla run database se resume karta hai.**

Agla page **ChatGPT and Codex** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.