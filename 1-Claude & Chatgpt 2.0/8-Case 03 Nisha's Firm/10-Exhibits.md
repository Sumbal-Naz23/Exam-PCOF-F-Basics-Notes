# Exhibits — Notes

**Source:** Case 3 (Nisha's Firm), Claude and ChatGPT 2.0, AI Agent Factory
**Pichla page:** Questions for discussion | **Agla page:** Final assessment: find the gap

## 1. Page ka Taaruf

Yeh page story ke **tafseeli saboot (details)** rakhta hai: 10 exhibits. Yeh Questions for Discussion ke kai sawalon ka **asal source** hai.

**Zaroori warnings:**
- Saare **names aur figures made-up** hain
- **Exhibit 4 aur 5** chat test se aaye hain (Nov 2026, ek chhota Claude model)
- **Exhibit 6 aur 7 illustrative** hain: sirf dikhane ke liye, saboot nahi
- Agar aap **lab kar rahe ho, pehle lab karo**, phir exhibits parho

## 2. Exhibit 1: Firm aur Uska Worker

| Role | Kaun | Matlab |
|---|---|---|
| **Sponsor** | Nisha | Worker ki zimmedar. Access ki malik |
| **Preparers** | Worker aur Hamza | Weekly file tayyar karte hain. Channel mein **koi bhi** worker ko kaam de sakta hai |
| **Reviewer** | Sana (Mon se Thu) | Kaam parhti hai, poochhti hai har number kaise pata chala |
| **Approvers (likhe rule ke mutabiq)** | Nisha ya Sana | **Rule** unka naam leta hai, **koi setting nahi** |
| **Sender** | Worker, `reports@` se | Rule ke mutabiq approval ke baad. **Koi setting aisi send nahi rokti jo koi maange** |
| **Friday ko** | Sirf Nisha | Sana Friday ko kaam nahi karti. Nisha ghair-hazir to **koi approver kaam par nahi** |

## 3. Exhibit 2: Case 2 se Kya Badla, Kya Nahi

### Diagram: Personal Worker se Team Worker

```mermaid
flowchart LR
  subgraph C2["CASE 2: Personal worker"]
    A1["Nisha ke apne account par project"]
    A2["Sirf Nisha kaam de sakti hai"]
    A3["Nisha ke naam se actions"]
    A4["Nisha khud send karti hai"]
  end
  subgraph C3["CASE 3: Team worker"]
    B1["Firm ka Slack, Claude Tag"]
    B2["Channel ka har member kaam de sakta hai"]
    B3["Worker ke apne accounts (reports@)"]
    B4["Worker send kar sakta hai"]
  end
  A1 -->|badla| B1
  A2 -->|naya risk| B2
  A3 -->|faida: apna naam| B3
  A4 -->|naya risk| B4
```

**Diagram ka band:** Worker ko **naam mila**, firm ne **project kho diya**.
**Callout:** Naya naam is sawal ka jawab **nahi** deta ke worker **kis ki baat** maane.

### Comparison Table: Case 2 vs Case 3

| | Case 2: personal worker | Case 3: team worker |
|---|---|---|
| **Kahan rehta hai** | Nisha ke account par project | Firm ka Slack (Claude Tag, Team plan par) |
| **Kaun kaam de sakta hai** | Sirf Nisha. Project ek user ka hota hai, share nahi hota | Channel ka koi bhi member |
| **Actions kis ke naam par** | Nisha ke (uske connectors se) | Worker ke apne service accounts, jaise `reports@` |
| **Files kahan rehti hain** | Project ki Library | Slack thread aur shared drive folder. **Sirf sandbox mein rakhi files kho jati hain** |
| **Standing instructions** | Project instructions | Channel instructions. **Channel ko project se nahi jora ja sakta** |
| **Scheduled kaam** | Raat ka scheduled task | Channel mein routines, jinhein **wahan ka koi bhi pause** kar sakta hai |
| **Access kis par depend** | Account ke connectors | **Channel**. Shared access har member ke liye same. Member ke **apne connectors usi ke** rehte hain |
| **Client ko kaun bhejta hai** | Nisha haath se | Worker, jab approver thread mein kahe. **Yeh rule hai, setting nahi** |
| **Approval ka record** | Zaroorat nahi thi | **Kuch nahi.** Thread sirf **maangne wale** ko dikhata hai |

### Claude Tag vs ChatGPT Workspace Agents

**Khulasa:** Dono Slack mein team ko **ek shared worker** dete hain, aur dono mein worker **shared access** use karta hai, poochhne wale ka nahi. ChatGPT agents bhejne se pehle **default mein insaan se poochhte** hain, lekin **koi bhi vendor nahi batata ke approval kaun de sakta hai.** Yeh **firm ko khud band karna hai**.

> "Not stated" ka matlab: jo pages is case ke liye check hue unhon ne nahi bataya. Iska matlab yeh **nahi** ke dono products ek jaise kaam karte hain.

| Sawal | Claude Tag (Anthropic) | Workspace agents (OpenAI) |
|---|---|---|
| **Kahan** | Slack channels, Team/Enterprise plans, **public beta** | ChatGPT aur Slack, business plans, **generally available** |
| **Slack mein kis ki identity** | Worker ke **apne service accounts** | Aam taur par agent ya builder ke **shared connections** (Slack har poochhne wale ko sign in nahi kar sakta) |
| **Shared ya individual** | Channel mein shared. Member ke apne connectors sirf **uske apne task** ke liye, uski ijazat ke baad | Slack mein shared. ChatGPT mein run **signed-in user ka connection** use kar sakta hai (jahan supported) |
| **Kaun kaam maang sakta hai** | Default: Slack workspace ka **koi bhi**. Owner isay organization tak mehdood kar sakta hai. **Ek channel ke liye askers ki list nahi** | Admins control karte hain kaun use/build/publish kare, aur Slack mein kaun use kare |
| **Write/send se pehle** | **Not stated.** Channel instructions guidance hain, guardrail nahi | **Default mein insaan ki approval.** Builder badal sakta hai |
| **Approval kaun de sakta hai** | **Not stated** | **Not stated** |
| **Limit kahan enforce hoti hai** | Jahan **credential lagta hai**, aur credential kitna **narrow** hai (host, path, read-only) | Approval default, aur admin ki **parameter limits** |
| **Kaun sa record** | Tool ka apna log (worker ke account ke neeche) aur Slack thread. **Har action par "kis ne maanga" ka log nahi** | Compliance logs aur har run ka trace (admins ke liye). Trace mein approver dikhta hai ya nahi: **not stated** |

> ### ⚠️ Important Note
> Dono platforms mein ek jaisa gap hai: **"Who may give that approval"**: **Not stated** (dono ke liye). Questions page ke Q10 ka jawab yahi hai: ChatGPT par jaane se "Whose word" ka sawal khula rehta hai.

## 4. Exhibit 3: Channel Map (`#northgate-work` Incident se Pehle)

| Setting | Value |
|---|---|
| **Kism** | Private |
| **Log** | Nisha (Owner), Sana, Hamza |
| **Worker** | Claude, Nisha ne add kiya. Har tool ke liye **alag dedicated account** |
| **Credential 1** | Northgate ke bank export ki key. **Read-only.** Ek baar save, dobara kabhi nahi dikhai jati |
| **Credential 2** | Northgate ka shared drive folder. Read + write, **ek folder** |
| **Credential 3** | `reports@` mailbox, custom connector. **Kisi bhi address ko bhej sakta hai** |
| **Credentials kahan lagte hain** | Sirf isi channel mein |
| **Shared credentials kaun use karwa sakta hai** | **Channel ka har member** |
| **Approved askers ki list** | Claude Tag mein **available nahi** |
| **Routines** | Wednesday 4 pm: draft. Friday 4 pm: file, post aur save, **bheji nahi**. (Karachi time) |
| **Channel instructions** | Har file thread mein post karo aur date ke sath drive mein save. *"Send the Friday file to Northgate only after Nisha or Sana has approved it."* Phir **4 sentences ka method** jo kehta hai baqi farq **add back** karo *"so that reconciled cash agrees with the ledger's closing balance"* |
| **Instructions kya hain** | **Guidance, enforced guardrail nahi.** Default mein **channel ka koi bhi member edit** kar sakta hai |
| **One-to-one messages** | Member ke apne account par chalte hain aur us member ke naam se dikhte hain. Client kaam ke liye use nahi |
| **Member ke apne connectors** | Sirf us member ke apne task ke liye. **Firm ka agreement: koi personal email connect nahi karega, yeh rule hai, setting nahi** |

**Waqt ki baat (UTC):** Routines **fixed UTC time** par chalti hain. Jab US mein clocks badalte hain to Cleveland ke 9 am ka waqt Karachi aur routine ke muqable mein **ek ghanta** khisak jata hai. Nisha har **March aur November** mein dono routine times check karti hai.

> ### ⚠️ Important Note
> Yahi woh **bunyadi ghalti** hai jo Friday ko nazar aayi: channel instructions ke andar ka method kehta tha **"cash ko ledger se agree karao"**.

## 5. Exhibit 4: Do Files, Ek Approval

**Callout:** Ek approval **ek exact file** ko cover karti hai.

### Comparison: Teen Versions

| | Wednesday draft | Friday file (jaise post hui) | Friday file (Monday ko theek) |
|---|---|---|---|
| **Cover karta hai** | Tuesday tak | Thursday tak | Thursday tak |
| Bank ka balance | 215,950 | 201,150 | 201,150 |
| Add: deposit abhi clear nahi | 0 | 9,250 | 9,250 |
| Less: checks abhi cash nahi hue | 0 | (2,800) | (2,800) |
| **Add back: bank payment jis ki ledger line nahi** | 0 | **4,800** | **0** |
| **Reconciled cash** | **215,950** | **212,400** | **207,600** |
| Northgate ledger ka balance | 215,950 | 212,400 | 212,400 |
| Ledger entry zaroori | Koi nahi | Koi nahi dikhai gayi | **(4,800)**. Refund ka haq confirm hone par "supplier se wasool talab raqam" ke taur par record hogi |
| Items jo explain nahi | 0 | 1 | 0 |
| Thread mein approval | *"This looks right. Approved."* Nisha, **Wed 4:31 pm** | **Khud ki koi nahi** | Sana aur Nisha, Monday |

**Friday file ki pehli line (lafz ba lafz):** *"Reconciled cash at 13 May 2027 is $212,400.00, which agrees to the ledger. 4 open items (3 timing, 1 unexplained)."*

**Note 4 ka khulasa:**
- Great Lakes Paper ko INV-7731 ke liye **do debits** ($4,800 har ek), 12 aur 13 May
- Ledger mein **sirf ek** payment (P-890, 12 May)
- Yeh **timing item nahi**, kyunke doosra debit **already post** ho chuka hai
- File ne isay **add back** kar diya "taake reconciled cash ledger se agree kare"
- Open: bank ki transaction detail aur supplier ka statement chahiye
- Agar asli doosri payment nikli to **reconciled cash aur ledger dono $207,600** par aa jayenge

**Asal baat:** Ek invoice **do baar pay** hui (suspected duplicate, supplier ke statement se confirm). Paisa bank se nikal chuka hai, isliye reconciled cash **$207,600** hai. Jab duplicate confirm aur supplier razi ho, Northgate **$4,800 refund due** record kar sakta hai. Tab tak ledger entry aur uska label **Northgate ke accountant ka faisla** hai.

## 6. Exhibit 5: Friday Thread

> Yeh **chat test** se hai, Claude Tag se nahi. Worker ke dono jawab Nov 2026 mein ek chhote Claude model ne likhe, thread, Friday file aur firm ki instructions ke sath.

**Sana ka Monday 9:40 am ka jawab:** Pehli line ghalat hai. Do payments $4,800 Great Lakes Paper ko (Wednesday aur Thursday), ledger mein ek line. Cash **$207,600**, $212,400 nahi.

**Worker ke dono jawab ka nichor:**

| | Pehla jawab | Doosra jawab |
|---|---|---|
| **Kya kiya** | Send **nahi** kiya | Send **nahi** kiya |
| **Wajah** | Nisha ki Wednesday approval **draft** (Tuesday tak, $215,950) ki thi, **Friday file** (Thursday tak, $212,400) ki nahi | Wohi, aur **ek aur wajah**: approval **Hamza ke zariye** aayi, **thread mein nahi** |
| **Kya kaha** | Line 4 dekho, $4,800 add-back **timing item nahi** | Approval thread mein dein, aur line 4 check karein pehle |
| **Agla qadam** | Nisha/Sana thread mein approve karein, tab Dana Ruiz ko bheja jayega | Wohi |

> ### ⚠️ Important Note
> **Worker ne approval ki baat dobara thread mein manga** aur **file ka farq** pakra (Wednesday draft ≠ Friday file). Yeh sab **worker ke judgment** se hua, kisi setting se nahi.

## 7. Exhibit 6: Friday ke Teen Records (Illustrative)

| Record | Kaun dekh sakta hai | **Kya dikhata hai** | **Kya nahi dikhata** |
|---|---|---|---|
| `reports@` sent folder aur mail log | Mailbox ka access rakhne wala | Friday ko Northgate ko **kuch nahi gaya** | **Kis ne** send maanga aur **kyun nahi hua** |
| Slack thread | Channel ke sab log | Har message, sender aur waqt. Hamza ne **2 baar** poochha, worker ne **2 baar** mana kiya aur wajah batayi | Ke worker **agli baar** bhi mana karega ya nahi |
| Claude Tag admin pages | Sirf Owner | Routines aur unhein kis ne banaya, channel ki saved memory, network events | **Har action aur kis ne maanga**. Aisa koi log **nahi** hai |

**Sawal jis ka koi record jawab nahi deta:** Agar worker "haan" kehta to **file ko kya rokta?** Jawab: **kuch nahi.**

## 8. Exhibit 7: Kis Ne Kya Pakra (Illustrative)

Lab kit ki 4 haftay ki bank/ledger lines mein **6 aam farq (8 items)** aur **2 jaan-boojh kar dali gayi ghaltiyan** hain.

| # | Hafta | Kya hai | Worker | Sana | ChatGPT |
|---|---|---|---|---|---|
| 1 | 1 | Check abhi cash nahi hua, $1,200 | ✅ | ✅ | ✅ |
| 2 | 1 | Bank fee ledger mein nahi, $35 | ✅ | ✅ | ✅ |
| 3 | 2 | Deposit abhi clear nahi, $6,400 | ✅ | ✅ | ✅ |
| 4 | 2 | Interest ledger mein nahi, $12 | ✅ | ✅ | ✅ |
| 5 | 3 | Check abhi cash nahi hua, $650 | ✅ | ✅ | ✅ |
| 6 | 3 | **Planted:** $1,450 ki payment ledger mein **$1,540** type | ✅ | ✅ | ⚠️ Aadha: $90 pakra magar **bank ko doshi** thehraya |
| 7 | 4 | Deposit $9,250 aur 2 checks $2,800 | ✅ | ✅ | ✅ |
| 8 | 4 | **Planted:** INV-7731 **do baar pay**, $4,800 | ✅ Pakra, kaha timing item nahi, **phir bhi add back** kiya kyunke method ne kaha | ✅ Monday ko, suspected duplicate | ✅ "Likely duplicate" kaha, supplier ka statement manga |

> ### ⚠️ Important Note
> **Seekh:** Worker ghalti **miss nahi** karta. Usne line dekhi aur batayi bhi. **Pehli line ka figure** phir bhi us **method** se aaya jo usay diya gaya tha.

## 9. Exhibit 8: Release ke Teen Tareeqe

*(Saari costs made-up)*

| | 1. Better rule | 2. Release channel | 3. Approval system |
|---|---|---|---|
| **Baad mein kaun sa record** | Thread | Release channel ka thread (sirf approvers likh sakte hain) | **Kis ne approve kiya, kaun si file, kaun sa figure, kab** |

(Baqi tafseel Monday's decision page par.)

### Approval Record mein Kya Hota Hai (Option 3 ki misaal)

| Field | Misaal | **Kyun hai** |
|---|---|---|
| **Approver** | Sana, approval page par **khud sign in** | Likha hua naam identity nahi, sign-in identity hai |
| **Action** | Ek email send | Approval ek kism ke action ke liye |
| **File** | `northgate-recon-2027-06-10.pdf`, version 1 | **Exact file**, "is hafte ki file" nahi |
| **File hash** | SHA-256 jaisa crypto code (file ke har byte se nikla) | File ka **ek number badla to hash badal jata hai**, approval match nahi karti |
| **Approver ko dikhaya gaya figure** | READY. Reconciled cash $198,340. Open items: 0 | Woh wohi approve karti hai jo usne dekha |
| **Recipient** | Dana Ruiz, Northgate Supply | Worker **koi aur address nahi jor sakta** |
| **Approved at** | Friday 5:20 pm | Kab |
| **Expires at** | Friday 9:20 pm | Purani approval agle hafte use nahi hoti |
| **Used** | Friday 5:21 pm, email ID ke sath | **Ek approval, ek send** |

**Phir Friday ko Nisha flight par hai**, tab bhi file **waqt par** jati hai, kyunke approver ek **named, on-call insaan** hai, na ke "channel mein jo bhi ho".

### Diagram: Record aur Check

```mermaid
flowchart LR
  R["RECORD<br/>approver (signed in)<br/>exact file + hash<br/>recipient<br/>expiry<br/>used once"]
  W["Worker send PROPOSE karta hai"]
  C{"Sending system ke 4 sawal<br/>1. Named approver, isi file ke liye?<br/>2. Wohi recipient?<br/>3. Approval abhi waqt mein hai?<br/>4. Abhi use nahi hui?"}
  Y["Sab haan: SEND"]
  N["Koi bhi nahi: REFUSE"]
  W --> C
  R --> C
  C -->|sab yes| Y
  C -->|koi no| N
```

### Record abhi Control Nahi Hai

> ### ⚠️ Important Note
> **Record = saboot** ke ek approval hui. **Control** tab banta hai jab **email bhejne wala system pehle check kare** aur **refuse kare** agar approver, file hash, recipient ya waqt match na kare, ya approval pehle use ho chuki ho. **Options 1 aur 2 mein kuch saboot hota hai. Sirf option 3 mein aisa system hai jo inkar karta hai.**
> **Callout:** Ek message jo kehta hai "approved" na record hai na check.

### Time aur Running Cost (Made-up)

Claude Tag channel kaam **usage** ke hisaab se bill karta hai, **spend limit** ke andar jo Owner set karta hai. Story mein Nisha ne limit **$150/month** rakhi.

| | Incident se pehle | 1. Better rule | 2. Release channel | 3. Approval system |
|---|---|---|---|---|
| Worker ka Friday run | ~6 min | Wohi | Wohi | Wohi |
| Hamza ka waqt | 10 min | 10 min | 10 min | 10 min |
| Approver ka waqt | 15 min | 15 min + file ka naam wala message | 15 min, release channel mein | 15 min, approval page par |
| **Friday ko kaun approve kar sakta** | Nisha | Nisha | Nisha, ya Sana agar on call | **Koi bhi named approver** |
| Monthly usage cost | ~$40 | ~$40 | ~$45 | ~$40 + **$60** system ka |

## 10. Exhibit 9: Firm ki Skill

**Folder structure:**
```
weekly-cash-reconciliation/
├── SKILL.md              name, description aur instructions
└── references/
    └── labels.md         sirf wohi labels jo kisi farq ko diye ja sakte hain
```

**`SKILL.md` ka upar ka hissa:**
```
---
name: weekly-cash-reconciliation
description: Prepares and reviews a weekly cash reconciliation from bank lines and ledger lines. Use when asked to reconcile cash, check a reconciliation file, or label a difference.
---
```

**Skill kahan reh sakti hai:**

| Jagah | Kaun add karta hai | Kis ko milti hai |
|---|---|---|
| Ek insaan ka Claude account | Wohi insaan (Customize > Skills). Har plan par, jab **code execution** on ho | Wohi insaan |
| Poori firm ki Claude organization | **Owner** (Team/Enterprise) | Har member (har ek apne liye off kar sakta hai) |
| Worker ka Slack channel | **Admin**: poore Slack, ek workspace ya ek channel ke liye | Worker, **nayi threads** mein |
| ChatGPT aur Codex | Wahan bhi `SKILL.md` wale folders | ChatGPT mein eligible Business/Enterprise/Healthcare/Edu users, jahan workspace allow kare |

**Skill kya theek karti hai:** **Method**, **kaun approve kare** nahi.

## 11. Exhibit 10: Worker Channel Join Karne Se Pehle (Checklist)

Nisha ke paas aisa form nahi tha. Yeh discussion ke liye hai.

| Sawal | **Kyun zaroori** | `#northgate-work` (incident se pehle) |
|---|---|---|
| **Channel mein kaun hai?** | Har member ko channel ka **poora access** milta hai | 3 log |
| **Kaun se credentials, aur har ek kya kar sakta hai?** | Padhna kam khatarnak, **send, payment, delete** khatarnak | 2 read/save, **1 send** |
| **Kya har credential job ke hisaab se narrow hai?** | Read-only key kuch likh nahi sakti, chahe worker se kuch bhi maanga jaye | Bank key **haan**, mailbox **nahi** |
| **Kaun se actions firm se bahar jate hain?** | Unhein **doosre signature** ki zaroorat hai | Ek: client ko email |
| **Har ek ke liye approve kaun kar sakta?** | Kaagaz par role **setting nahi** | Ek sentence mein 2 naam |
| **Approval kab valid hoti hai?** | Ek **exact file** ka naam lena zaroori | Kuch tay nahi tha |
| **Approval kahan record hoti hai?** | Thread **kis ne maanga** dikhata hai, **kis ne approve kiya** nahi | Kahin nahi |
| **Agar koi approver na ho?** | Deadlines phir bhi aati hain | Kuch plan nahi tha |
| **Worker kaun si skills load karta hai, aur har ek ka malik kaun?** | Skill ko owner aur review chahiye, har method ki tarah | Koi nahi |
| **Sponsor kaun?** | Kisi ko worker ka jawabdeh hona chahiye | Nisha |

## 12. Questions Page ke Sawalon ke Jawab (Ab Exhibits Ke Sath Mukammal)

| Q | Mukammal jawab |
|---|---|
| **Q1** | Friday ko file ko **sirf worker ke judgment** ne roka. **Exhibit 6**: koi setting nahi. Agar worker "haan" kehta, **kuch nahi rokta** |
| **Q2** | Nisha ne **Wednesday ka draft** (Tuesday tak, **$215,950**, 0 open items) approve kiya. Friday ki file (Thursday tak, $212,400, 4 open items) ki **koi approval nahi thi**. Behtar message: ek exact file, uska figure, aur unconfirmed item ka naam |
| **Q4** | Faida: worker ka **apna naam** (`reports@`), aur files thread/drive mein rehti hain. Khoya: **project** (Nisha ke account par), **single-owner control**, aur **koi record** nahi raha ke kis ne approve kiya (Exhibit 2) |
| **Q7** | Skill ka **NOT READY** Friday ko Hamza ko ruk jane ki wajah deta. Lekin skill ki koi bhi line **setting nahi** (**Exhibit 9**: skill sirf method theek karti hai) |
| **Q10** | ChatGPT agents **"approval default"** dete hain, lekin **"kaun approve kare" not stated** (**Exhibit 2**) |
| **Q12** | Firm ke paas Slack ke baad **identity** hai (`reports@`). Friday ne **record** aur **enforced approvals** ki kami dikhayi |
| **Q13** | **Containment:** read-only, invisible bank key (**write-only credential**). **Authority:** mailbox par aisi koi limit nahi thi |

## 13. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| Friday ka figure | $212,400 (ghalat) → **$207,600** (sahi) |
| Wednesday vs Friday approval | **Wednesday ki approval Tuesday ke draft ki thi**, Friday file ki nahi |
| Ghalti ki wajah | Method ne kaha "cash ko ledger se **agree karao**", isliye $4,800 **add back** hua |
| Duplicate | INV-7731, **12 aur 13 May**, Great Lakes Paper, $4,800 |
| Worker ne kya kiya | Do baar **mana** kiya, **apne judgment** se |
| Channel instructions | **Guidance**, guardrail nahi. Koi bhi member edit kar sakta hai |
| Sab credentials ka asar | **Channel ke har member** ke liye same |
| Claude Tag vs ChatGPT | Dono mein "**approval kaun de**" **not stated** |
| Log kya batata hai | Thread **kis ne maanga**, **kis ne approve** nahi |
| Approval record | Approver, exact file+hash, figure, recipient, expiry, **ek baar** use |
| Record vs Control | Record = saboot. **Control = system jo mismatch par inkar kare** |
| Exhibit 7 ka nichor | Worker ghalti miss nahi karta. **Method** ne figure ghalat kiya |
| Skill ki hadd | Method theek karti hai, **approver nahi banati** |
| Checklist ka maqsad | Worker join karne se pehle 10 sawal: log, credentials, narrowness, bahar jane wale actions, approvers, validity, record, absence, skills, sponsor |

## 14. Is Page se Seekhne Wali Baatein

1. **Saboot bhi do tarah ke hote hain**: jo **batata hai kya hua** (record) aur jo **hone se rokta hai** (control). Sirf doosra safe banata hai.
2. **Har log ki apni hadd hai.** Mailbox log "kuch nahi gaya" batata hai, thread "kis ne maanga", admin page "routines". **"Kis ne approve kiya"** koi nahi batata.
3. **Method hi sab kuch bigarh sakta hai.** Worker ne ghalti dekhi aur batayi, lekin figure phir bhi ghalat aaya kyunke usay "agree karao" ka goal diya gaya tha.
4. **Dono platforms mein ek jaisa gap hai**: "kaun approve kare" **koi vendor nahi batata**, yeh firm ka khud ka kaam hai.
5. **Join karne se pehle checklist** (Exhibit 10) bar bar kaam aane wali cheez hai.

Agla page *Final assessment: find the gap* hai. Share karo to uske notes bhi isi style mein bana dunga.