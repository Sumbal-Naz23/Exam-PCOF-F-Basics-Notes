# Why Both Vendors Chose the Same Design: Quick Revision Notes

## Is Page Ka Point
> **Dono vendors (Anthropic aur OpenAI) ke saamne wahi masle the, isliye unhone lagbhag ek jaisi cheez banayi.**

- Is page ke note mein: **"For builders"**: pehli baar padhte waqt baaki detail **skip** kar sakte ho.

## The Goals (Features Kis Liye Hain)
Features aisa banate hain ke AI agent:
1. Computer par **asli kaam** kar sake.
2. Aap **tab band** karo tab bhi **kaam karta rahe.**
3. Ye sab **safely** ho, jab ke **model khud ek call se doosri call tak kuch yaad nahi rakhta** (stateless).

**Common design:** Dono vendors ne **ek harness ko isolated cloud sandbox mein** rakha, jo **stateless model** ke around hai, aur **lasting state kahin aur** (sandbox ke bahar) store ki.

> **Dhyan do:** Ye **ek design pattern** hai, **akela tareeqa nahi.** **Local aur self-hosted agents** cheezon ko **alag tarah** arrange karte hain.

## Seven Shared Constraints (7 Saanjhi Majburiyan)
> **[Inferred]** Ye **hamara reasoning** hai documented features se. **Koi vendor ye khud nahi kehta.**

| # | Constraint | Design Jawab | Kyun |
|---|---|---|---|
| **1** | **Agents ko act karna hai, sirf jawab nahi dena** | **Sandboxed (isolated) computer** | Useful kaam = **tools call karna**. Jo agent **sirf bahar ki services call** karta hai usay computer shayad na chahiye (**OpenAI ka Agents API** ye allow karta hai). Lekin **code aur files ko computer chahiye.** Agent **galat ho sakta hai ya usay behkaya ja sakta hai**, isliye wo computer **isolated** hota hai |
| **2** | **Model stateless hai aur uska context limited hai** | **Harness loop** | Kisi ko **har call ka context banana**, **tools chalana**, context **bhar jaye to chhota karna**, aur **progress track** karna hai. **Wahi harness hai** |
| **3** | **Kaam screen se zyada der tak chalta hai** | **Server-side harness** | **Browser tab ka loop tab band hone par ruk jata hai.** **Lamba, scheduled ya cross-device** kaam ke liye harness **server par** chahiye |
| **4** | **Wahi agent har jagah dikhna chahiye** | **Har app ke peeche ek hi harness** | **Ek harness har app ke liye** se **sasta aur zyada consistent** hai (har app ka alag harness nahi) |
| **5** | **Coding agents ne dikha diya tha ke ye pattern kaam karta hai** | **Claude Code aur Codex ka dobara istemal** | Dono pehle se **loop + tools + sandbox** jodte the. **OpenAI document karta hai:** ChatGPT Work ke **cloud tasks Codex harness** use karte hain (*"Work Cloud uses the Codex task-execution harness"*, verified **9 Nov 2026**). Examine kiye gaye **Claude session** mein chat **Claude Code** par chali. **Press coverage** (The New Stack) bhi **yahi disha** report karta hai |
| **6** | **Nayi machines sasti aur safe hain** | **Disposable VMs, state bahar** | **Halki VMs tezi se start** hoti hain, isliye **har session ke liye nayi VM** affordable hai. **Phenk dene** se **leaks kam** hote hain aur **capacity free** hoti hai. Isliye **lasting state machine ke bahar** honi chahiye |
| **7** | **Safety agent ke bahar honi chahiye** | **Keys bahar, approvals zaroori** | Agent **galat ya manipulate** ho sakta hai. Isliye dono vendors **credentials sandbox ke bahar** rakhte hain, **network traffic filter** karte hain, aur **approvals maangte** hain |

### Constraint 7 Ki Detail (Claude Par)
| Term | Matlab |
|---|---|
| **Connector token** | Wo **key** jo ek connector ko aapki **kisi app mein sign in** karne deti hai. **Kabhi sandbox mein nahi aati** |
| **Egress proxy** | **Gatekeeper** jis se **sandbox se bahar jane wali har traffic** guzarna padta hai. Wo **network filter** karta hai |

- Detail: **Security boundaries** page (verified **21 Nov 2026**, Anthropic security guide v1.3.6).

## Common Pattern (Figure ka Nateeja)
> **UI → Backend → Harness (isolated sandbox mein) → Stateless model**, aur **state aur authority sandbox ke bahar.**

- **Claude aur Codex is pattern ke do versions** hain.

## Sources
| Baat | Source |
|---|---|
| **Sirf tools wala agent bina computer** | **OpenAI**, Agents API architecture |
| **Work Cloud Codex harness use karta hai** | **OpenAI**, ChatGPT Work cloud security (verified 9 Nov 2026) |
| **Codex ChatGPT app mein ja raha hai** | **The New Stack**, *"OpenAI is folding Codex into the ChatGPT app"* |
| **Connector token aur egress proxy** | **Unified Claude Security Best Practices v1.3.6**, 7 Nov 2026 (verified 21 Nov 2026) |

## Quiz Answer
**Cloud products harness ko server par kyun chalate hain?**
**C: Taake kaam tab band hone ya device badalne par bhi jaari rahe.**

*(Baqi galat: server par model zyada smart nahi hota; server-side harness ko sandbox phir bhi chahiye; aur ye cost-sharing ka masla nahi.)*

## Quick Revision Table
| # | Constraint | Jawab |
|---|---|---|
| 1 | Agent ko **act** karna hai | **Isolated sandbox computer** |
| 2 | Model **stateless**, context limited | **Harness loop** |
| 3 | Kaam **tab ke baad bhi** chalna chahiye | **Harness server par** |
| 4 | **Har jagah wahi agent** | **Ek harness, sab apps ke peeche** |
| 5 | **Coding agents** ne pattern prove kiya | **Claude Code / Codex reuse** |
| 6 | **Nayi VM sasti aur safe** | **Disposable VMs, state bahar** |
| 7 | **Safety agent ke bahar** | **Keys bahar, egress proxy, approvals** |

## One-Line Takeaway
> **Dono vendors ne saat saanjhi majburiyon (agent ko act karna, model stateless, kaam tab ke baad bhi chalna, ek agent har app mein, coding agents ka saboot, sasti disposable VMs, aur safety agent ke bahar) ki wajah se lagbhag ek jaisa design banaya: stateless model ke around cloud sandbox mein harness, aur state aur authority sandbox ke bahar.**

Agla page **The sandbox and its state** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.