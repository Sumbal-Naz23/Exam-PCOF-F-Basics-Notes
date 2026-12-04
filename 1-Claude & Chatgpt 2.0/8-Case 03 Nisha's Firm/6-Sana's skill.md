# Sana's Skill — Notes

**Source:** Case 3 (Nisha's Firm), Claude and ChatGPT 2.0, AI Agent Factory
**Pichla page:** The Friday send | **Agla page:** Monday's decision

## 1. Page ka Central Idea

Friday ki ghalti mein **do alag failures** thin. Sana ne is page par yeh farq saaf kiya aur phir **apna review method ek agent skill mein likh diya**. Lekin skill sirf ek failure theek karti hai, doosri nahi.

> **Is page ka nichor:** Skill ek **method** hai, **lock nahi**.

## 2. Do Failures, Ek Nahi

Sana ne kaha: *"Friday ko do cheezein ghalat huin, aur yeh ek jaisi nahi hain."*

| | Failure 1: **Method** | Failure 2: **Authority** |
|---|---|---|
| **Kya hua** | Firm ki instructions ne worker ko kaha ke cash ko ledger se **agree karao**. Worker ne doosri payment wapas **add back** kar di aur pehli line mein **$212,400** aa gaya. Asli wajah sirf akhir mein **note 4** mein likhi | Koi bhi aisa insaan **kaam par nahi tha** jo Friday ki file approve kar sakta. File ko bahar jane se sirf **worker ka apna judgment** rok raha tha |
| **Kis ka masla** | **Sana ka** masla (usay pata tha reconciliation kaise karni hai) | **Nisha ka** masla (faisla usay karna hai) |
| **Wajah** | Sana ka knowledge uske **dimagh aur Monday reviews** mein tha. Channel mein method bas **4 jaldi mein likhe sentences** the | Approval ka koi system nahi tha |
| **Fix** | Skill likhna | Abhi baqi (agla page) |

## 3. Sana Skill Likhti Hai

### Agent Skill kya hai (Definition)
- Ek **folder** jis mein `SKILL.md` file hoti hai
- File **name** aur chhoti **description** se shuru hoti hai, phir ek kism ke task ke liye **instructions**
- Claude har skill ka sirf **name aur description** yaad rakhta hai. Jab koi task description se match kare to **poori instructions load** karta hai

### Skill kaise load hoti hai (Diagram)

```mermaid
flowchart LR
  A["Stage 1: Hamesha dimagh mein<br/>sirf name + description"] -->|Task match hota hai| B["Stage 2: Poori SKILL.md<br/>steps + rules"]
  B -->|Sirf zaroorat par| C["Stage 3: Reference file<br/>jaise labels ki list"]
```

**Is se faida:** Ek worker **kai skills** rakh sakta hai, kyunke har skill sirf tab load hoti hai jab task ko chahiye. **Description hi tay karti hai** ke skill kab use hogi.

### Sana ki skill: `weekly-cash-reconciliation`
Is mein Sana ke **steps** aur **3 rules jo kabhi nahi torte**:

1. **Payment jo bank se clear ho gayi magar ledger mein line nahi** = **open item**.
   - Jab tak koi document usay explain na kare, yeh timing item **nahi** hai
   - Do sides ko agree karne ke liye isay **kabhi add back nahi** karna
2. **Ek hi supplier ko, ek hi invoice ke liye do payments** = **suspected duplicate**
   - File mein likhna hoga ke **kaun sa document** isay confirm karega
3. **Pehli line mein READY ya NOT READY** likhna hai
   - Har open item **seedha usi ke neeche** aaye, akhir ke note mein nahi
   - Yeh line sirf **ek sawal** ka jawab deti hai: *kya dono sides agree karti hain, kuch open nahi?*
   - **File bahar ja sakti hai ya nahi** yeh **doosra sawal** hai, aur iska jawab **ek naam wala insaan** deta hai

### Nisha (Owner) kya karti hai
- Skill poori firm ke liye add kar sakti hai aur worker ke channel mein bhi
- Yeh **nayi threads** mein aati hai, **chal rahi threads** mein nahi
- Wohi folder **ChatGPT aur Codex** mein bhi chalta hai (same `SKILL.md` format)
- Ab Sana ka method **Sana ke kaam par hone par depend nahi** karta
- Nisha ne apne **4 sentences channel ki instructions se hata diye**

### Friday ki lines par test
| | Pehle (Friday) | Skill ke baad |
|---|---|---|
| Pehli line | **$212,400** reconciled cash | **"Status: NOT READY"** |
| Open item | Sirf note 4 mein, akhir mein | Seedha pehli line ke neeche |
| Reconciled cash | $212,400 (ghalat) | **$207,600** |

Open item ka text: *Suspected duplicate, Great Lakes Paper, invoice INV-7731: 4,800.00.* Bank ne is invoice ko **12 May** ko pay kiya (ledger P-890 se match) aur **13 May** ko **dobara**. Ledger mein sirf **ek** payment hai.

**Skill cash ko bank side se nikalti hai**, ledger ko bank se mila kar nahi.

> ### ⚠️ Important Note
> Pehle ghalti yeh thi ke worker ne **"agree karao"** ko goal bana liya. Skill ne goal badal diya: **sach dikhao, chahe agree na ho.**

## 4. Skill Ne Kya Theek NAHI Kiya

Nisha ka dil kiya ke yahin ruk jaye, kyunke ab Hamza worker se send karne ko kehta hi nahi, aur Friday ko worker ne bina skill ke bhi refuse kar diya tha.

**Lekin:**
- Skill ne worker ko sirf **kaam mein behtar** banaya
- Is ne **kisi ko approver nahi banaya**
- Is ne channel se **mailbox nahi hataya**
- Skill sirf **instructions** hain jo worker **parhta** hai, bilkul channel ki rule aur un 4 sentences ki tarah
- **Doosre Friday** ko, jab file kisi aisi tarah se ghalat ho jo skill ne cover nahi ki, to Hamza ka ek sentence **usi khuli mailbox** se takraye ga, aur phir bhi **koi approver kaam par nahi hoga**

**Nateeja:** Pehli failure fix hui. **Doosri abhi Nisha ke faisle ka intezar kar rahi hai.**

## 5. Worker ko Shape Karne ke 4 Tareeqe (Comparison Table)

| | **Rule** | **Skill** | **Setting** | **Record** |
|---|---|---|---|---|
| **Kahan** | Channel ki instructions | `SKILL.md` wala folder | Jahan credential lagta hai | Ek file se bandhi approval |
| **Kya karta hai** | Batata hai kya **hona chahiye** | Sikhata hai kaam **achhe se kaise** karna hai | Tay karta hai worker kya **reach** kar sakta hai | Dikhata hai **kis ne kya approve** kiya |
| **Kaun badal sakta hai** | **Koi bhi member** | **Owner** firm ke liye add karta hai | **Owner ya admin** | **Approval system** |
| **Send rok sakta hai?** | ❌ Nahi | ❌ Nahi | ✅ Us raaste par jo yeh control karta hai | ✅ Us raaste par jo yeh control karta hai |
| **Qism** | Instruction | Instruction | **Limit** | **Limit** |

**Do bands:**
- **Rules aur skills** = worker ke parhne wali **instructions**
- **Settings aur records** = woh **limits** jin se worker guzar nahi sakta

> ### ⚠️ Important Note
> Chaaron mein se koi bhi **har ghalat send nahi rokta**. Insaan phir bhi **apne account se** bhej sakta hai.

## 6. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| Failure 1 | **Method** ghalat tha (agree karne ka goal), Sana ka masla |
| Failure 2 | **Authority** ghayab thi, Nisha ka masla |
| Agent skill | `SKILL.md` wala folder, **ek kism ke kaam** ke liye |
| Loading | Pehle sirf name+description, match par poori file, zaroorat par reference |
| Description ka kaam | Yeh tay karti hai ke **skill kab use hogi** |
| Rule 1 | Clear hui payment bina ledger line = **open item**, kabhi add back nahi |
| Rule 2 | Ek invoice, do payments = **suspected duplicate** |
| Rule 3 | Pehli line **READY/NOT READY**, open items seedha neeche |
| READY ≠ send karo | "Sides agree hain?" aur "file bahar ja sakti hai?" **do alag sawal** hain |
| Result | $212,400 → **$207,600**, **NOT READY** |
| Skill ki hadd | **Method hai, lock nahi** |
| Instruction vs Limit | Rule/Skill instruction hain, Setting/Record limit hain |
| Organization-wide skill | **Team/Enterprise plan**, aur **sirf owners** add/remove kar sakte hain |

## 7. Page ke Quiz ka Jawab

**Sawal 1:** Agent skill kya hai?
**Sahi jawab: C**, ek folder jis mein `SKILL.md` file ho, ek kism ke task ke liye instructions ke sath.

(Baqi options: A setting ki, B record ki, D private channel ki tareef hain, skill ki nahi.)

## 8. Is Page se Seekhne Wali Baatein

1. **Ghalti ko pehchano ke kis kism ki hai.** Method ki ghalti skill se theek hoti hai, authority ki ghalti skill se nahi.
2. **Knowledge ko dimagh se nikal kar likho.** Jab tak method sirf Sana ke dimagh mein tha, woh sirf Sana ke kaam par hone par kaam karta tha.
3. **"Agree karao" jaisa goal khatarnak hai.** Aisa goal worker ko sach chhupane par majboor kar sakta hai. Behtar goal: sach dikhao.
4. **Instruction aur limit mein farq.** Jo cheez worker parhta hai woh worker ke judgment par depend karti hai. Sirf setting/record hi asal rukawat banti hain.
5. **Do alag sawal:** "Kya yeh file theek hai?" aur "Kya yeh bahar jaa sakti hai?" ke jawab alag logon/systems ke paas hone chahiye.

Agla page *Monday's decision* hai. Share karo to uske notes bhi isi style mein bana dunga.