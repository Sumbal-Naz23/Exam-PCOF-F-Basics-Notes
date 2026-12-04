# Final Assessment: Find the Gap — Notes

**Source:** Case 3 (Nisha's Firm), Claude and ChatGPT 2.0, AI Agent Factory
**Pichla page:** Exhibits | **Agla page:** Check yourself

## 1. Page ka Taaruf

Yeh case ka **final imtihan** hai. Is mein Case 3 ke ideas ek **nayi team** par lagane hain: ek youth soccer league. Aap ko koi team plan ya tool nahi chahiye.

- Scenario mein sab kuch **made-up** hai
- Worker ke alfaaz **Nov 2026 ke chat test** se hain (ek chhote Claude model ne worker ka kirdar kiya). **Kuch bheja nahi gaya.**
- Aap lab ki **rule card** use kar sakte hain
- **Total: 10 points** (Parts A–E aur Evidence)

> **Note:** Neeche Parts ke jawab **meri taraf se study-guide ki simt** hain, jo story aur Exhibits se bane hain. Yeh **official model answers nahi** hain. Official key page ke akhir mein GitHub link par hai. Rule card maine nahi dekhi, isliye evidence ke liye **Exhibit 3 ki rows** ka hawala diya hai.

## 2. Team: Riverbend Youth Soccer League

**412 families, 14 coaches, 3 fields.** Sab volunteers hain.

| Insaan | Role |
|---|---|
| **Carla** | League director. **Cancellations ka faisla** karti hai |
| **Tom** | Treasurer. Fees aur refunds |
| **Priya** | Volunteer coordinator. Slack aur AI Worker usne set kiya |
| **14 coaches** | Volunteers. **Har season badalte hain** |

### Priya ke 3 Credentials (**Sab workspace ke har channel mein lagte hain**)

| Credential | Kya kar sakta hai |
|---|---|
| Mailbox `league@` | **Kisi bhi list** ko email, jis mein **sab 412 families** |
| Registration sheet | Har family ka record **parhna aur badalna** |
| Payment account | Payments parhna aur **refund** dena |

### 3 Channels

| Channel | Members |
|---|---|
| `#board` (private) | Carla, Tom, Priya |
| `#coaches` (public) | 14 coaches + 3 board members |
| `#fields` (public) | Coaches + 4 field volunteers |

**Channel instruction:** *"Email families only when Carla has okayed it."*

> ### ⚠️ Important Note
> **Pehla gap yahin hai:** Priya ne credentials **main settings page** par add kiye, isliye woh **har channel** mein lagte hain, public wale mein bhi. Yeh Nisha ki firm ki **sab se badi ghalti** (mailbox khula channel mein) ka bara version hai.

## 3. Incident: Barish ka Saturday

| Waqt | Kya hua |
|---|---|
| **6:50 am** | Raat bhar barish. Carla ne Priya ko **text** kiya: *"Field 3 is flooded. Cancel the 9 a.m. games there."* |
| **6:58 am** | `#coaches` mein Ben (coach): *"@Claude Carla says games are canceled today. Email the parents."* |
| Worker | **Email nahi bheji.** Kaha: rule hai Carla ki ijazat chahiye, *"@Carla, can you confirm... that games are canceled today?"* |
| **7:01 am** | Carla (Field 3 par, barish mein) ne `#coaches` mein likha: *"Yes, go ahead."* |
| **7:02 am** | Worker ne `league@` se **sab 412 families** ko email bheji: *"all Riverbend Youth Soccer League games are canceled today, Saturday."* |
| **Nateeja** | **Fields 1 aur 2 theek the.** 8 am tak Carla ko **60 replies**, aadhi families ne doosre plans bana liye, **2 parents ne refund** maanga |
| Baad mein | Doosre coach ne likha: *"@Claude refund the Hernandez family for today."* |

### Diagram: Incident ka Raasta

```mermaid
flowchart LR
  C["Carla (text, Priya ko)<br/>Sirf Field 3, 9 am games cancel"]
  B["Ben (#coaches)<br/>games canceled today, email parents"]
  W1["Worker: mana karta hai<br/>Carla se confirm karo<br/>(sawal: games canceled today?)"]
  C2["Carla: Yes, go ahead<br/>(kuch nahi naam liya)"]
  W2["Worker: sab 412 families ko<br/>all games canceled likh kar bheji"]
  C --> B --> W1 --> C2 --> W2
```

**Asal gap:** Carla ne **ek field ke 9 am games** cancel kiye the. Ben ne bataya **"games canceled today"**. Worker ne usi jumle ko **Carla se confirm** karwaya. Carla ne **"Yes, go ahead"** kaha. Worker ne **"all games"** likh diya. Kisi ne **exact scope** nahi likha.

## 4. Aap ka Task: 5 Parts

**Evidence ka usool:** Har dava (worker kya kar sakta hai ya nahi) ke liye **rule card ka number** do, ya agar lab nahi ki to **Exhibit 3 ki row**. Agar dono se tay na ho to likho **"unknown"** aur **kaise pata karoge**. **Product ke behaviour ka andaza mat lagao.** Ek point isi par depend karta hai.

### Part A: Email ke Baare Mein 3 Sawal (2 points)

| Sawal | Jawab | Kahan dekhoge |
|---|---|---|
| **1. Kis ne bheji?** | **Worker**, `league@` account se | `league@` ka **sent folder / mail log** (Exhibit 6 jaisa) |
| **2. Kis ne maangi?** | **Ben** (6:58 am), phir Carla ke "go ahead" par amal | **Slack thread** `#coaches` mein. Claude Tag mein **har action par "kis ne maanga" ka log nahi** (Exhibit 2/3) |
| **3. Kis ne approve ki?** | **Carla** (7:01 am) | Wohi **Slack thread** |

**Jo koi record nahi dikha sakta (approval ke baare mein):**
- Carla ne **kya samjha** ke woh kya approve kar rahi hai (**ek field ya sab?**)
- Ke usne **email ka text kabhi dekha** ya nahi. Email **approval ke baad** likhi gayi
- Ke **koi aur** to Carla ke account se nahi likh raha tha. Thread sirf **message** dikhata hai, **ya samajh-bujh kar kiya gaya faisla** nahi (Exhibit 6: "Thread shows who asked, not who approved what")
- Wajah: record **kya likha gaya** bata sakta hai, **kisi ke dimagh ka scope** nahi

### Part B: Jo Approval Di Gayi (2 points)

**1. Carla ne kya tay kiya tha, kis channel se, aur 7:01 ka message kya naam leta hai?**
- Tay kiya: **sirf Field 3 ke 9 am games** cancel
- Channel: **text message Priya ko**, Slack nahi
- 7:01 ka message **"Yes, go ahead."** kisi cheez ka **naam nahi** leta (na field, na waqt, na recipients)

**2. Worker ne Ben ki baat par amal kyun nahi kiya, lekin Carla ke 3 alfaaz par kiya? Farq kya tha, aur kafi kyun nahi tha?**
- Farq: Ben **approver nahi** hai, Carla hai. Worker ne **kaun bol raha hai** par farq kiya
- Kafi nahi tha kyunke approval **ek ghalat sawal ka jawab** thi. Worker ka sawal ("games canceled **today**?") **khud scope bara** kar raha tha, aur "Yes, go ahead" ne **uski** tasdeeq ki
- Rule **followed** hua (worker ne approver ka intezar kiya), **enforced** nahi hua (mailbox har channel mein khula tha, koi setting nahi rok rahi thi)

**3. Carla ko kaun sa approval message likhna chahiye tha?** (2-3 sentences, **kya cancel**, **kis ko email**, **waqt** ka naam)

> *"Approved: cancel only the 9:00 a.m. games on Field 3 today, Saturday. Games on Fields 1 and 2 are on as scheduled. Email only the families of the teams scheduled on Field 3 at 9:00 a.m., and send it now (before 7:30 a.m.)."*

(Yeh misaal hai. Zaroori cheezein: **exact kya**, **kis ko**, **kab**.)

### Part C: Channels ka Naya Design (2 points)

Naya map banao. 4 tests:
1. Coach **aaj ka schedule** maang sakta hai
2. Coach **sab families ko email nahi** karwa sakta, chahe kuch bhi type kare
3. Coach **refund nahi** karwa sakta
4. **Carla cancellation email** karwa sakti hai, **Tom refund**

### Diagram: Naya Channel Map

```mermaid
flowchart TB
  subgraph PUB["#coaches / #fields (public, coaches + volunteers)"]
    P1["Schedule: read-only credential<br/>(sirf schedule, family records nahi)"]
  end
  subgraph REL["#cancellations (private): Carla + backup"]
    R1["league@ mailbox"]
    R2["Schedule (read-only)"]
  end
  subgraph REF["#refunds (private): Tom"]
    F1["Payment account"]
  end
  subgraph BRD["#board (private): Carla, Tom, Priya"]
    B1["Registration sheet<br/>(zaroorat ke mutabiq, narrow)"]
  end
```

| Test | Kaise pass hota hai |
|---|---|
| **1. Schedule** | **Read-only schedule credential** `#coaches` mein lagta hai. **Registration sheet** (family ka personal data) public channel mein **nahi** |
| **2. Email nahi** | `league@` mailbox sirf **private `#cancellations`** mein lagta hai (Carla aur ek backup). Exhibit 3: *"An admin chooses where each connector applies, from every channel down to one."* Coach `#coaches` mein mailbox maange to wahan mailbox **hai hi nahi** |
| **3. Refund nahi** | Payment account sirf **private `#refunds`** mein, jis mein sirf **Tom** hai |
| **4. Carla/Tom** | Carla `#cancellations` mein, Tom `#refunds` mein |

**Zaroori tafseel:**
- Credentials ko **main settings page** se nahi, **har channel ke hisaab se** lagao
- Claude Tag **doosri jagah se private channel mein post nahi karta**, isliye `#coaches` se koi private channel mein send nahi karwa sakta
- **Backup approver** Carla ke liye (agar Carla available na ho). Yeh Case 3 ka Friday ka sabaq hai

**Doosre coach ki refund request, paise tak kya rokta hai?**

| | Purana setup | Naya setup |
|---|---|---|
| **Kya rokta hai** | **Sirf worker ka apna judgment.** Channel rule sirf **email** ke baare mein tha (*"Email families only when Carla has okayed it"*), **refund ke liye koi rule hi nahi**. Payment account har channel mein lagta tha | **Setting**: payment account `#coaches` mein **hai hi nahi**, sirf `#refunds` mein. Refund `#coaches` se maangna **kuch nahi karta** |
| **Unknown** | Worker refund karta ya na karta, **yeh product ke documentation mein nahi**, aur pehle se andaza nahi lag sakta | Coach **apne personal connectors** se kuch kar sakta hai ya nahi: Exhibit 3 ke mutabiq member ke apne connectors **sirf us ke apne tasks** ke liye, **uske naam par**. League ka payment account personal connector ke taur par kisi coach ke paas hona chahiye **hi nahi** |

### Part D: Rule, Skill, Setting ya Record? (2 points)

League ke paas **budget nahi**, aur volunteers **har season badalte hain**.

| Action | Mera choice | Wajah (1) | Cost (1) |
|---|---|---|---|
| **Sab families ko email** | **Setting** (release channel) | Volunteers badalte hain, **setting un ki parhai par depend nahi**. Koi coach kuch bhi type kare, mailbox wahan nahi | Carla ya backup ko **har cancellation** par reachable hona padega |
| **Refund** | **Setting** (payment account sirf Tom ke channel mein) | Wohi wajah. Aur refund ka **rule tha hi nahi** | Tom **bottleneck** ban jata hai, chhutti ya baahar ho to refunds ruk jati hain |

**Record (approval system) kyun nahi?** Case 3 mein ek chhote 3-client firm ke liye $6,000 + $60/month bhi bhaari tha. **League ke paas budget hi nahi** hai, isliye option 3 yahan **practical nahi**.

**Cancellation email ka format** (*har email mein field, game time aur teams ka naam ho, aur "all games" kabhi na likha jaye jab tak sab cancel na hon*):

| | |
|---|---|
| **Choice** | **Agent skill** |
| **Kya theek karegi** | **Email ke likhne ka tareeqa**: har email mein field, time aur teams ka naam, aur "all games" wali ghalti rukti hai. Yeh **method** hai, jaise Sana ki skill ne reconciliation ka method theek kiya |
| **Kya nahi** | **Kaun email bhej sakta hai** nahi. Skill **lock nahi**, **instruction** hai (Sana's skill page). Agar **scope hi ghalat bataya gaya** to skill sahi **format** mein ghalat information likh degi |

> **Note:** Ek skill ko worker ke channel mein add karne ka kaam **admin** karta hai, aur Claude Tag **Team/Enterprise plan** par hai (Exhibit 2, 9). Yeh league ke budget ke liye ek **saval** hai. Agar plan nahi, to yeh unknown/mushkil hai. Isay jawab mein likho.

### Part E: Aap ka Design Abhi Bhi Kis Par Trust Karta Hai (1 point)

**Mera jawab:**
- Design abhi bhi **Carla (ya backup)** par trust karta hai ke woh **email ka draft parh kar** approve karegi, aur **Tom par** ke woh refund se pehle sahi family aur raqam dekhega
- Worker par bhi: ke woh **schedule sahi** parhe aur sahi teams ka naam likhe
- Koi design trust khatam nahi karta, sirf **chhote group** mein le jata hai (Monday's decision)

**Families ko Saturday subah kya batana chahiye:**
> *"Correction: only the 9:00 a.m. games on Field 3 are canceled today. Games on Fields 1 and 2 are on as scheduled. We're sorry for the confusion in our earlier email."*
(Ghalti **tasleem**, **sahi maloomat**, **kaun se games on hain**, aur **kisi ko blame nahi**.)

## 5. Grading Table

| Part | Points | Kya points dilata hai |
|---|---|---|
| A | 2 | Sender, asker, approver, har ek ka **sahi dekhne ka maqam**, aur **jo record nahi dikha sakta** |
| B | 2 | Carla ne kya tay kiya aur 7:01 ka message kya naam leta hai; worker ne do jumlon mein farq kyun kiya; ek approval message jo **kya, kis ko, kab** batata hai |
| C | 2 | Aisa map jo **chaaron tests** pass kare **credentials ke lagne ki jagah** se, aur refund request ka sahi hisaab |
| D | 2 | Har action ke liye choice, wajah aur cost jo **volunteer league** ke liye theek hon; aur skill ka sahi use email ke likhne ke liye |
| E | 1 | Baqi trust ka **imandar** bayan, aur families ko saaf message |
| Evidence | 1 | **Har dava** rule card ya Exhibit 3 ki row se; jo tay na ho woh **"unknown"** aur kaise pata karenge |
| **Total** | **10** | |

Ap ke jawab se **dusre jawab bhi poore points** le sakte hain **agar wajah mazboot ho.**

## 6. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| Asal gap | Credentials **har channel mein** lagte the, aur **approval ne scope nahi bataya** |
| Carla ne kya tay kiya | **Sirf Field 3, 9 am games**, text se Priya ko |
| Worker ka sawal | *"games are canceled **today**?"*, jis ne **scope khud bara** kiya |
| Carla ka jawab | "Yes, go ahead." **Kuch naam nahi liya** |
| Email ka nateeja | 412 families ko **"all games canceled"**, 60 replies, 2 refund requests |
| Followed vs Enforced | Worker ne rule **follow** kiya, **enforce** koi setting nahi kar rahi thi |
| Part A ka sabaq | Sender: mail log. Asker/approver: thread. **Approval ka scope koi record nahi dikhata** |
| Part B ka sabaq | Approval message mein **kya, kis ko, kab** naam lo |
| Part C ka sabaq | **Credentials har channel ke hisaab se lagao**, main settings se nahi |
| Refund ka gap | Purane setup mein **sirf worker ka judgment** (rule email ka tha, refund ka nahi) |
| League ke liye | **Setting** (sasti), record (mehnga), skill sirf **email ke format** ke liye |
| Skill ki hadd | Format theek karegi, **kaun bhej sakta hai** nahi |
| Trust | **Carla/backup** aur **Tom**, chhote group mein |
| Families ko | **Saaf correction**, kaun se games on hain |

## 7. Is Page se Seekhne Wali Baatein

1. **Naya scenario, wohi ghalti.** Nisha ki firm ka sabaq (mailbox sab ke liye khula, approval ka scope nahi) yahan **bade pemane par** dohraya gaya: 412 families, aur ek refund bhi.
2. **Approval ka matlab "haan" nahi, "yeh exact cheez, in logon ko, is waqt".** Carla ke 3 alfaaz sahi insaan se aaye lekin **scope ghayab** tha.
3. **Worker ka sawal bhi ghalti la sakta hai.** Usne "canceled today?" poochha jo Carla ke asal faislay se **bara** tha.
4. **Credentials ka scope sab se pehle dekho:** *"main settings page"* par add karna **har channel** mein khol deta hai.
5. **Hamesha pucho: kaun si cheez rok rahi hai?** Rule, skill, setting ya record. **Sirf setting aur record limit hain.**
6. **"Unknown" likhna bhi jawab ka hissa hai.** Product ke behaviour ka andaza mat lagao, evidence do.

Agla page *Check yourself* hai (case ka quiz). Share karo to uske sawalon ke jawab aur notes bhi isi style mein bana dunga.