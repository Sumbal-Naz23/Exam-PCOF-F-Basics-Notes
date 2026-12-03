# The Architecture (Overview): Quick Revision Notes

## Is Section Ki Jagah
- Ye **Claude and ChatGPT 2.0** ka **5th section** hai: **technical edition**.
- **Optional** hai. Evidence aur engineering ke liye padho, ya jab **business ke liye AI Workers** banao to wapas aao.
- **Tour of the Apps** ki feature lists yahan **dohrai nahi** gayi.

> **Poore section ka ek point:** **AI ek udhaar ke computer par kaam karta hai jo saaf (clear) ho jata hai.** Isliye jo cheez **ahem** hai (record, aur payment ki **"yes"**) wo **us computer ke bahar**, **aapke control wale systems** mein honi chahiye.

- **Behind the Screen** ne ye **seedhe lafzon** mein sikhaya tha. Ye section **saboot** deta hai:
  1. **Asli Claude session** mein **kya dekha gaya**,
  2. **har vendor kya document** karta hai,
  3. **dono ne same design kyun chuna**,
  4. **business ko kya add karna padta hai.**

## Evidence Labels (Har Claim Par Square Brackets Mein)
Label batata hai ke **hum us baat ko kaise jaante hain.**

| Label | Matlab |
|---|---|
| **Observed** | Examine kiye gaye **Claude session mein seedha dekha**: command output, chalte programs, environment, behavior |
| **Reported by ChatGPT** | ChatGPT ne **apne tools mein commands chalakar** (hamari request par) jo results bataye. **Kisi aur ne raw output review nahi kiya** |
| **Tool-documented** | Session ke andar tools ki **descriptions** mein likha hai, lekin **action mein dekha nahi** |
| **Vendor-documented** | **Anthropic ya OpenAI ki public documentation** mein likha hai (footnote mein source) |
| **Inferred** | **Hamara nateeja** observations aur documents se. **Vendor ye khud nahi kehta** |
| **Unknown** | Session ke andar se **nazar nahi aata**, aur **document bhi nahi** |

- Products **bar bar badalte** hain aur features **plan ke hisaab se** alag hote hain. Har fact ki **check hone ki date** footnote mein hai. App alag dikhe to **vendor ka help page** maano. **Architecture phir bhi sahi rehta hai.**

## What the Architecture Is
- **Session** = **ek chalti hui conversation ya task.**
- Desktop app ya web par Claude session **default taur par cloud** mein chalta hai. Kuch **aapke apne computer** par chalte hain (product aur plan par depend). Detail: **Appendix: runtime details**.

### Cloud Session ke 4 Layers (Is Order Mein)
| # | Layer | Kya hai |
|---|---|---|
| 1 | **UI** | Wo **app ya web page** jisme aap type karte ho |
| 2 | **Backend** | App ke peeche **Anthropic ke servers** |
| 3 | **Harness** | **Organizer** (Behind the Screen se): wo program jo **model ko call karta, tools chalata aur notes rakhta** hai |
| 4 | **Model** | **Anthropic ke inference servers** par chalta hai (wo computers jo model chalate hain) |

- Chapter 4 mein **poore AI Worker** ki bari tasveer aayegi. Is section ke liye zaroori nahi.

## What Was Seen vs Documented
- **Firsthand observations:** **ek cloud Claude session** jise Panaversity team ne **8 aur 9 Nov 2026** ko inspect kiya. Method **appendix** mein hai. Ye **har plan, account ya app par** sach na ho.
- **ChatGPT** ne bhi **apne code environment** ki inspection report ki, lekin **uska harness ya inference nahi dikhaya.** **OpenAI wali taraf baaki sab OpenAI ki documentation par** tika hai.
- **Har cloud session ko apni chhoti VM** milti hai (software mein simulate ki hui poori computer), jo **session khatam hone par hata di jati hai.** Anthropic: *"Each session gets its own environment, which is removed when the session ends."* (verified 20 Nov 2026)
- **[Observed]** Examine kiye gaye session mein **harness = Claude Code**.
- **[Inferred]** **Model VM ke andar nahi chalta.**

## Section Ka Structure
| Hissa | Kya hai |
|---|---|
| **Pehla half** | **Runtime kaise kaam karta hai** (Claude observed example ke taur par) |
| **Doosra half** | (*"Are Claude and ChatGPT now AI Worker platforms?"* se) **Business ko kya add karna padta hai** |
| **3 appendices** | **Reproduction steps**, **business-layer details**, **runtime details** |

**Is section ke pages:** How a request flows • Why both vendors chose the same design • The sandbox and its state • Cloud environments and self-hosted runners • Scheduled tasks • Projects: coordination on top of sessions • Choosing where to run work • Security boundaries • Worked example: Brightline's payment run as a business AI Worker • ChatGPT and Codex • Are Claude and ChatGPT now AI Worker platforms? • From personal worker to business worker • What comes next • Check yourself.

## Words Used in This Section (Technical Meaning)
Model, harness aur sandbox wahi hain jo Behind the Screen mein **consultant, organizer aur borrowed desk** the.

| Word | Matlab |
|---|---|
| **Model** | **Stateless inference service** jo **context** padhti hai aur **text ya tool call** wapas deti hai |
| **Tool call** | Model ki **tool use karne ki request** (jaise command chalana) |
| **Stateless** | Ek call se **doosri call tak kuch yaad nahi** rakhta |
| **Inference** | Model ko **jawab banane ke liye chalana** |
| **Context** | **Wo sab kuch jo model ek call mein padhta hai** |
| **Harness** | Model ke around **agent loop**: **context banata, tools chalata, progress track** karta hai. **Claude Code aur Codex harnesses** hain. Sandbox ke **andar ya alag** chal sakta hai |
| **Sandbox** | **Isolated jagah jahan tool calls chalte hain** (borrowed desk). **Cloud VM, container**, ya aapke computer par **limited space** ho sakta hai |
| **Container** | **VM se halki isolated space.** Jis computer par chalti hai uska **operating system share** karti hai |
| **Cloud session** | Chat ya task jis ka kaam **Anthropic ke computers** par chalta hai, aapke par nahi |
| **Snapshot** | VM ki disk ki **ek lamhe ki saved copy.** Nayi VM isse shuru ho sakti hai |
| **Runtime** | **Harness + wo sandbox jis mein wo kaam karta hai.** |
| **Worker identity** | Wo **account ya app identity** jis ke tahat worker kaam karta hai. Ye **sponsor ya approve karne wale logon se alag** hai |
| **Business layer** | Runtime ke around organization jo add karti hai: **identity, durable records, enforced authority, audit** |

**Runtimes (products):**
| Vendor | Runtimes |
|---|---|
| **Claude** | **Claude app**; **Claude Tag** (aapki team ke Slack mein Claude); **Managed Agents** (Anthropic **harness chalata** hai, aapki company ke likhe program ke liye); **Agent SDK** (harness **apne computers** par chalane ka kit) |
| **OpenAI** | **ChatGPT Work** aur **Codex** |

## Quiz Answer
**Is section mein label "Inferred" ka matlab?**
**C: Hamara nateeja, jo vendor khud nahi kehta.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Section ka point** | AI **clear hone wale udhaar ke computer** par kaam karta hai → **record aur "yes" bahar, aapke systems mein** |
| **4 layers** | **UI → Backend → Harness → Model** |
| **Model** | **Stateless**, **inference servers** par, **VM ke andar nahi** (Inferred) |
| **Har session** | **Apni VM**, session khatam = **hata di jati hai** |
| **Observed session** | **8 aur 9 Nov 2026**, **harness = Claude Code** |
| **Labels** | Observed, Reported by ChatGPT, Tool-documented, Vendor-documented, **Inferred**, Unknown |
| **Business layer** | **Identity, durable records, enforced authority, audit** |

## One-Line Takeaway
> **Request UI se backend, phir harness se model tak jati hai, aur tool calls ek udhaar ki VM (sandbox) mein chalte hain jo session ke baad mita di jati hai: isliye business ko record, identity, authority aur audit apne control wale systems mein rakhne padte hain.**

Is section ka pehla page **How a request flows** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.