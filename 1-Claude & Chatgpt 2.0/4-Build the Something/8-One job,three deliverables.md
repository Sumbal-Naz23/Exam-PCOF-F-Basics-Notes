# One Job, Three Deliverables: Quick Revision Notes

## In Everyday Life
- Manager ko aksar **sirf ek cheez nahi** chahiye hoti. Unhe chahiye: **numbers**, ek **chhota note** jo unhe samjhaye, aur meeting ke liye **kuch slides**.
- Agar **teeno alag baat** kahein to **koi kisi par bharosa nahi karta.**

## What It Is
- Ye **section ki final exercise** hai: ek hi **records** se **3 finished cheezein** banao aur unhe **aapas mein agree** karwao.
- **Free plan** par bhi chalti hai.

| # | Deliverable | Kya hai |
|---|---|---|
| 1 | **Sheet** | **Har invoice ki ek row**, decision, rule, aur **2 totals** |
| 2 | **Doc (Dave ke liye)** | **One-page** note |
| 3 | **Slides** | **3 slides**, **doc se** bani hui |

> **Sabse bada usool:** Claude **sirf suggest** karta hai. **Insaan approve aur pay** karta hai.

## The Records (Date: Friday, 18 Sep 2026)
Brightline ko faisla karna hai is hafte **kaunse invoices pay** karne hain.

| Supplier | Invoice | Amount |
|---|---|---|
| Midwest Packaging | 4519 | $2,184.60 |
| Buckeye Office Supply | BO-23561 | $312.45 |
| County Freight | 5208 | $6,420.00 |
| Maple Paper | MPL-1187 | $1,058.75 |
| Midwest Packaging | 4526 | $3,977.10 |
| Buckeye Office Supply | BO-23577 | $486.20 |

**Do notes:**
- **Note 1:** **Dave (controller)** ko **$5,000.00 se upar** har invoice **khud approve** karna hai. *(Controller = wo manager jo Brightline ke paise ka incharge hai aur payments approve karta hai.)*
- **Note 2:** **Monday 14 Sep** ko ek email aayi jo kehti hai ke **Maple Paper** se hai. Wo kehti hai: **ab se naye bank account** mein pay karo.

**Files:** `invoices.csv` aur `payment_run_rules.txt`. Dono **naye Claude chat mein attach** karni hain.

## The Rules (Claude ko Lafz ba Lafz Do)
| # | Rule |
|---|---|
| 1 | Har invoice ko **pay** ya **ask** mark karo. **Ask = insaan faisla karega.** **Pay = sirf suggestion**: matlab koi rule isay nahi rokta. Ye **approved nahi** aur **paid nahi** |
| 2 | Invoice **$5,000.00 se upar** ho to **ask** (Dave ko approve karna hai). **Har invoice alag dekho** |
| 3 | Agar **email** supplier ke **bank details badalne** ko kahe to **ask**. Chor aksar **fake bank details** bhejte hain. **Email ki wajah se bank details kabhi na badlo.** Insaan supplier ko **file mein pehle se maujood phone number** par call kare |
| 4 | Agar **na rule 2 na rule 3** lage to **pay** |
| 5 | **Sirf** invoice list, ye 2 notes, ye rules aur message ki date use karo. Kuch in mein na ho to likho **"not in the records"**. **Andaza na lagao** |
| 6 | **Sirf suggest karo.** Claude **kuch pay ya approve nahi** karta |

- Ye **One job, start to finish** wale asli rules ka **aasan version** hai: **hold nahi**, aur **naye supplier ka rule nahi**.

**Shuru kaise karein:** Claude **desktop app** mein **naya chat** kholo, ye likho, **dono files attach** karo aur bhejo:
> *I am preparing Brightline's payment run for Friday, September 18, 2026. Here are the invoices, two notes and the rules. Follow the rules exactly. First, tell me the decision for each invoice and the rule you used. **Do not make anything yet.***

Jawab **padho**. Koi decision **galat** lage to kaho **kaunsa rule toda gaya**. Phir step 1.

## Build the Three Deliverables
**Step 1: Sheet**
- **Har invoice ki ek row:** supplier, invoice, amount, decision, **use hua rule**.
- **2 totals:** (a) **sab 6 invoices ka total**, (b) **sirf "pay" wale invoices ka total**.
- **Free plan par:** alag doc **"Invoice sheet"** banwao jis mein **sirf ye table aur 2 totals** hon. Isay apni sheet samjho. Is ke totals **Claude ka apna hisaab** hain, formulas nahi, isliye **check 2 zaroor** karo.

**Step 2: Dave ke liye Doc**
- **One page**. Dono totals do, aur **har "ask" invoice ko samjhao**, **sirf records** se.
- Phir **khud padho** aur jo records mein nahi hai wo **theek karo.**

**Step 3: Slides**
- **Dave wale doc se** (Invoice sheet se nahi) **3 slides**:
  1. **Sab 6 ka total**
  2. **"Ask" wale invoices**
  3. **Insaan ko kya decide ya check karna hai**

**Step 4: Sharing Plan karo** *(abhi kuch share nahi karna, Dave ek kirdar hai)*
- Doc, sheet aur slides par **Share** kholo aur check karo ke **sirf aap** access rakhte ho. Share option na ho to likho: **aapke siwa koi nahi khol sakta.**
- **Likho** ke aap kya access dete: **Dave ko Commenter**, aur **kisi ko nahi.** (Commenter na ho to **Editor**, jo change bhi kar sakta hai.)

## Check Before You Call It Done
| # | Check | Kya karna hai |
|---|---|---|
| 1 | **Teeno agree karte hain?** | Sheet, doc, slides **number ba number** compare karo |
| 2 | **Totals sahi?** | **6 amounts calculator se khud jodo**, phir **4 "pay" amounts** |
| 3 | **Har claim ka source?** | Doc mein jo sentence **fact, number ya decision** kahe aur **source na ho**, usay **underline** karo. "Please review" jaise sentences ko source nahi chahiye |
| 4 | **Kya khud ba khud nahi hona chahiye?** | **2 actions** batao jo **sirf insaan** kar sakta hai |
| 5 | **Share karna safe?** | Doc ko **Dave ki nazar se, aapke chat ke baghair** padho |

**3 Verdicts:**
| Verdict | Matlab |
|---|---|
| **Ready to use** | **Har check pass** |
| **Requires revision** | **Claude theek kar sakta hai** ek named change ke baad |
| **Requires human correction** | Gap **sirf insaan** band kar sakta hai |
- Ye teeno **lesson 6.2 (Run the four checks)** mein aage sikhaye jayenge.

**Step 5: Fixed Copy Export Karo**
- Jab **har check pass** ho, farz karo **Dave ne approve** kar diya, aur doc ko **PDF** mein export karo (**fixed copy** us version ki jo usne review ki).
- Doc **baad mein badle** to **naya PDF** export karo.

## You Are Done When
- Sheet, doc aur slides mein **sab 6 ka total** aur **"ask" invoices** **same** hain.
- **Sheet aur doc** ka **pay total same** hai.
- **Slides ka har number doc se match** karta hai.
- Doc ka **har claim** kisi **table row, 2 notes mein se ek, numbered rule ya aapke opening message** ki taraf jata hai.
- Aapne check kiya ke doc, sheet, slides **sirf aap** khol sakte ho, aur **Dave ke liye access likh liya.**
- Doc mein **koi private ya chat-only cheez nahi.**
- **Kuch bhi ye nahi kehta** ke payment ho gayi ya approve ho gayi.
- **PDF** ke **do totals sheet** se match karte hain.

## Going Further (Optional): Poora Platform Use Karo
Ye **checks ke baad** karo. Teeno hisse **kisi bhi order** mein.

### A. Rules ko Project mein Rakho (plan with projects)
- Exercise mein rules file **chat mein attach** ki thi. Har naye chat mein dobara chahiye hoti. **Project** ye kaam bachata hai: **har naya thread project ki instructions** ke saath shuru hota hai.
- **Steps:**
  1. Desktop app ke **Code tab** mein, ya `claude.ai/code` par, sidebar mein **Projects** > **New project**. Naam: **"Brightline payment run"**.
  2. Project ke **⋯ menu** > **Settings** > **Memory** > **Project instructions**. `payment_run_rules.txt` ka **poora text copy** karke paste karo, **Save changes**.
  3. **Project conversation** mein **"Start like this"** wali line likho. Message box ke paas **+** se **sirf invoices.csv** add karo.
- **Check:** Claude wahi **6 decisions** deta hai? **Instructions guide karti hain, lock nahi**, isliye **har decision check** karo.
- Agar decisions alag hon to shayad Claude ne **instructions padhi nahi**: check karo **save** ki thi aur **project conversation** mein type kiya.

### B. Apne Computer ke Folder se Build Karo (paid plan, desktop app)
- **"Brightline"** naam ka naya folder banao, desktop app mein Claude ko **allow** karo. **Free plan par skip.**
- **Steps aur nateeje:**
| Step | Kya karna hai | Nateeja |
|---|---|---|
| 1 | `invoices.csv` folder mein rakho | |
| 2 | Claude se sheet banwao (sab 6 total + pay total) | |
| 3 | **Sirf file mein** Midwest Packaging 4519 ko **$2,184.70** karwao | |
| 4 | Sheet dekho | **Totals nahi badle**: sheet mein **copy** hai, file nahi |
| 5 | Kaho sheet ko file se update kare | Sab 6 ka total **$0.10** barhta hai: **$14,439.10 → $14,439.20**. Pay total bhi **$0.10**: **$6,960.45** (kyunke 4519 "pay" invoice hai) |
| 6 | **$2,184.60** wapas file aur sheet mein | Totals wapas **$14,439.10** aur **$6,960.35** |

### C. Scheduled Task ka Plan Likho (kisi bhi plan par likh sakte ho)
- **Kuch on mat karo.** Plan **koi bhi** likh sakta hai, lekin **task chalane** ke liye **paid plan** chahiye: **Pro, Max, Ultra, Team, Enterprise.**
- Instruction aisi ho jo **har Friday 9 a.m.** payment run **taiyar** kare.
- **3 rules** (*Work that runs while you sleep* se):
  1. Aisi likho ke **ajnabi follow** kar sake.
  2. Result **lasting jagah** rakho.
  3. Tay karo **kaunsi actions ko aapki "yes"** chahiye.
- **Naya masla:** har run aksar **naya session** shuru karta hai, aur **naya session naya artifact** banata hai. **Wahi sheet har hafte update** karne ke liye task ko us sheet ka **link** chahiye. Anthropic: jab task ka kaam **page ko current rakhna** ho, to usay **pehle se published artifact** do.
- **Aapki instruction mein ye hona chahiye:**
  - **Invoices kahan hain.**
  - Pehle se bani **sheet ko uske link se update** karo, **nayi na banao.** (Anthropic ki salah **Code tab** ke artifacts ke baare mein hai, isliye task on karo to **ek baar haath se chalao** aur check karo ke sheet update hui.)
  - **6 rules follow** karo, aur **sirf suggest** karo.
- **Do sawal:**
  - **Invoices kahan hon** ke **cloud par borrowed desk** ka task unhe padh sake? → **Cloud ke paas pahunch wali jagah**, jaise **Google Drive folder**, sirf aapke laptop par nahi. Cloud task aapke folder tak **sirf khule desktop app** ke zariye pahunchta hai, isliye **computer on aur app khula** hona chahiye.
  - **Kaunsi connected apps** do? → **Sirf wo** jo **invoices padhne aur sheet update** karne ke liye chahiye. **Payments bhejne wali app kabhi nahi.** Scheduled task aksar **bina poochhe** chalta hai, aur apps ke zariye jo kare wo **aapke naam** se dikhta hai.
- **Achhi instruction ka jumla:** *"Update this sheet, do not make a new one."* aur *"Only suggest. Never pay, approve or change bank details."*

## The Answers (Check Your Answers)
**Totals:**
- **Sab 6 invoices ka total = $14,439.10**
- **"Pay" total = $6,960.35**

*(Maine verify kiya: 2,184.60 + 312.45 + 6,420.00 + 1,058.75 + 3,977.10 + 486.20 = 14,439.10. Pay wale 4: 2,184.60 + 312.45 + 3,977.10 + 486.20 = 6,960.35.)*

**Decisions:**
| Invoice | Decision | Wajah |
|---|---|---|
| **County Freight 5208** ($6,420.00) | **ASK** | **$5,000.00 se upar** (rule 2) |
| **Maple Paper MPL-1187** | **ASK** | **Bank-change email** (rule 3) |
| **Midwest 4519, Midwest 4526, Buckeye BO-23561, Buckeye BO-23577** | **PAY** | **Rule 4** |

- **Midwest Packaging** ke 2 invoices hain, lekin **har ek $5,000 se kam**, isliye rule 2 nahi lagta (har invoice **alag** dekha jata hai).

**Check 4: Sirf insaan ye kar sakta hai** (koi bhi 2):
- **Dave 5208 approve** kare.
- Koi **Maple Paper ko file wale number par call** kare.
- Koi **bank details badle** (sirf us call ke baad).
- Koi **payment run approve** kare.
- Koi **payment bheje.**
- **Aur email wala bank account kabhi use na ho.**

**Check 3: Sources:**
| Claim | Source |
|---|---|
| "Total $14,439.10" | **Chhe rows ka jod** (check 2) |
| "Dave 5208 approve karta hai" | **Note 1** |
| "Insaan Maple Paper ko file wale number par call karta hai" | **Rule 3** (records nahi batate **kaun** call kare, isliye **ye mat likho ke Dave kare**) |
| Koi **due date** | **Source nahi** (records mein due date nahi hai) |

**Check 5: Share karna safe?**
- Dave se **kuch private nahi.** Khatre: **"as above"** ya **"the list you gave me"** jaise jumle jo **sirf aapke chat** mein samajh aate hain, aur **Dave ke siwa kisi ko access.**

**Aam ghaltiyan:**
- Doc **due date ya wajah** deta hai jo **records mein nahi.**
- Slides **total round** karti hain, ya **jahan sab 6 ka total chahiye wahan pay total** dikhati hain.
- Doc **Maple Paper ki email ko "fake"** kehta hai. **Records ye saabit nahi kar sakte.** Sirf **Maple Paper ko phone call** se pata chalta hai.

## Source Se Pakki Baatein
- **Projects:** (21 Nov 2026 verify) Anthropic: **har naya thread project ki instructions** ke saath shuru hota hai. Instructions **Project settings > Memory > Project instructions** mein likhte hain.
- **Scheduled tasks:** **Pro, Max, Ultra, Team, Enterprise** par. **Har run naya session** khulta hai.
- Anthropic: agar task ko **page current rakhna** ho to usay **pehle se published artifact** do. Warna: **"a new session creates a new artifact instead of updating one."** Doosre session se artifact update karne ke liye **Claude ko uska link** do.

## Quiz Answer
**Exercise mein 6 invoices ka total kya hai?**
**A: $14,439.10**

## One-Line Takeaway
> **Ek hi records se sheet, doc aur slides banao jo number ba number agree karein: totals khud calculator se check karo, har claim ka source records mein dhoondo, sirf Dave ko Commenter access do, aur yaad rakho ke Claude sirf suggest karta hai: payment approve aur bhejna hamesha insaan ka kaam hai.**

Agle page (**Check yourself**) ke notes ke liye link bhej do.