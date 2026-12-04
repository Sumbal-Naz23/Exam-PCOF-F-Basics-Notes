# Monday's Decision — Notes

**Source:** Case 3 (Nisha's Firm), Claude and ChatGPT 2.0, AI Agent Factory
**Pichla page:** Sana's skill | **Agla page:** What this case shows

## 1. Page ka Central Idea

Friday ke baad ab **Nisha ko faisla karna hai**: aaindah files firm se **kaise bahar jayengi**? Teen options hain (rule, release channel, approval system). **Koi bhi option trust ko khatam nahi karta**, har ek usay sirf **chhote group** tak le jata hai aur behtar record chhorta hai.

## 2. Masla: Dana ka Email

Dana ne poocha: *"Who at your firm can release these files when you are away?"* (Aap ki ghair-mojoodgi mein files kaun release kar sakta hai?)

- 11 Fridays tak sach jawab tha: **"Main."**
- 12th Friday ko sach jawab tha: **"Koi nahi."**
- Nisha ko **aaj hi** jawab dena hai.
- Ek **4th client** (Texas ka distributor) bhi agle mahine se wohi weekly service chahta hai.
- Jo bhi jawab ho woh **har Friday sach** hona chahiye: 4 clients ke sath, aur un dinon bhi jab Nisha flight par ho.

## 3. Channel ke Baare Mein Nisha Ne Kya Samjha

- **3 log** poochh sakte hain (Nisha, Sana, Hamza)
- **1 mailbox** bhej sakta hai
- Worker ko usne **apna naam** de diya tha, lekin yeh tay nahi kiya tha ke **worker kis ki baat maanega**

> Anthropic ke docs ke mutabiq: connector ka credential **agent identity ka hota hai** aur un **tamam channels mein sab members ke sath shared** hota hai jahan woh lagta hai. Un channels mein **koi bhi** Claude se credential use karwa sakta hai. Aur *"What Claude can do never changes based on who asked."* (Claude kya kar sakta hai, yeh is par depend nahi karta ke poochha kis ne.)

## 4. Teen Options (Comparison Table)

*(Saari costs made-up hain.)*

| | **1. Better Rule** | **2. Release Channel** | **3. Approval System** |
|---|---|---|---|
| **Kya hai** | Channel ki instructions badlo: *"Send only after Nisha or Sana writes 'approved' and names today's file and its reconciled cash figure. Never send a file with an open item."* | Mailbox `#northgate-work` se hata kar naye private channel **`#northgate-release`** mein lagao, jis mein sirf **Nisha aur Sana** hain | Worker se mailbox **mukammal le lo**. Woh sirf **propose** kar sakta hai. Ek named insaan approval page par **exact file** dekh kar approve karta hai |
| **Kaise enforce hota hai** | **Words** se | **Setting** se | **Record** se |
| **Waqt / Cost** | 1 ghanta, free | Aadha din | Takriban 3 hafte, **$6,000**, phir **$60/month** |
| **Kya abhi bhi trust karta hai** | Ke koi **bina check kiye words type nahi karega** | Ke approvers **file parh kar** type karenge | Ke approver **page par jo dikhta hai woh parhe ga** |
| **Kamzori** | Phir bhi ek **sentence** hai | Har Friday 6 pm tak **do mein se ek insaan** mojood hona chahiye | Mehnga: 4 mahine ki Northgate fee, aur firm ke sirf **3 clients** hain |

### Option 1: Better Rule (tafseel)
- Worker ne Friday ko Nisha ki purani sentence achhe se parhi thi, lekin **kuch majboor nahi karta** ke woh nayi sentence ko bhi aise hi parhe
- **Hamza ya channel ka koi bhi member** ab bhi maang sakta hai
- Channel mein **sab ka access same** hai, isliye sirf **worker ki parhai** request aur send ke beech khadi hai
- **Default mein koi bhi member rule khud edit bhi kar sakta hai**

### Option 2: Release Channel (tafseel)
- Sab ab bhi file **tayyar** kar sakte hain
- **Sirf do log** worker ke mailbox se send **karwa** sakte hain, kyunke mailbox sirf **ek jagah** hai jahan sirf woh dono hain
- Yeh **setting** hai, sentence nahi
- Agar Hamza work channel mein send maange, to wahan **mailbox hai hi nahi**
- Hamza worker se release channel mein post bhi nahi karwa sakta, kyunke *"Claude private channel mein doosri jagah se post nahi karta"*

**Diagram: Channel Pehle aur Baad Mein**

```mermaid
flowchart LR
  subgraph B["PEHLE"]
    W1["#northgate-work<br/>Nisha, Sana, Hamza<br/>bank key + drive folder + mailbox"]
    W1 --> S1["Teeno send karwa sakte hain"]
  end
  subgraph A["BAAD"]
    W2["#northgate-work<br/>Nisha, Sana, Hamza<br/>bank key + drive folder<br/>(mailbox NAHI)"]
    R2["#northgate-release<br/>sirf Nisha, Sana<br/>drive folder + mailbox"]
    W2 -.->|"file tayyar"| R2
    R2 --> S2["Sirf Nisha ya Sana send karwa sakte hain"]
  end
```

> ### ⚠️ Important Note
> Release channel **sirf worker ke mailbox** ko control karta hai, kisi insaan ke **apne email** ko nahi. Agar Hamza file **apne account se** bheje ya worker ko **apna personal email connector** use karne de, to email **Hamza ke naam** se jayegi, `reports@` se nahi. Dana ko farq nazar aa jayega. (Docs: Claude personal connectors sirf **us user ke apne tasks** ke liye use karta hai, uski permissions ke sath, aur uske naam par record hota hai.)

**Option 2 ki keemat:**
1. Har Friday 6 pm tak **do mein se ek approver** mojood hona chahiye. **Sana Friday ko kaam nahi karti.**
2. Phir bhi **jo approver type kare usi par trust** hai. Agar Sana phone se *"approved, send it"* likh de bina file khole, to setting usay guzarne degi.

### Option 3: Small Approval System (tafseel)
- Series ke **worked example** (Brightline ka payment run) ka idea
- Worker **mailbox khota hai**, sirf **propose** kar sakta hai
- Named insaan ek chhota **approval page** kholta hai, wahan **exact file**, uska **figure** aur **open items** dekhta hai, aur approve karta hai
- Approval ek **record** ke taur par save hoti hai: **kis ne, file ka kaun sa exact version, kis ko, kab**
- Approval **expire** hoti hai aur **sirf ek baar** use ho sakti hai
- **Asli control aakhri qadam hai:** system **kisi aisi cheez ko send karne se inkar karta hai jo valid record se match na kare**. Sirf record akela sirf saboot hai.
- Contractor ne **3 hafte aur $6,000** build ke liye, phir **$60/month** quote kiya, jo **Northgate ki 4 mahine ki fee** ke barabar hai. Firm ke sirf **3 clients** hain.

### ChatGPT Workspace Agents (side note)
- Nisha ne ChatGPT ke workspace agents bhi dekhe, jahan write-capable actions par **default mein insaan ki approval** zaroori hai
- Lekin OpenAI ke pages yeh **nahi batate** ke **shared Slack channel mein approval kaun de sakta hai**
- **Tool badalne se yeh sawal hal nahi hota** ke worker **kis ki baat** maane

## 5. Har Option Ne Kya Trust Kiya (Sab Se Aham Hissa)

| Option | Abhi bhi trust karta hai |
|---|---|
| Better rule | Ke koi **words type karne se pehle check karega** |
| Release channel | Ke approvers **file parh kar** type karenge |
| Approval system | Ke approver **page par jo dikhta hai woh parhe ga** |

> ### ⚠️ Important Note
> **Koi bhi option trust ko khatam nahi karta.** Har ek usay **chhote group** mein le jata hai aur **behtar record** chhorta hai.

## 6. Page ka Aakhri Scene

- Monday, **dopahar 3 baje**. Hamza subah 10 baje Nisha ke office aaya tha aur do baar poochne par maafi maangi.
- Nisha ne usay sach bataya: Friday ko uske paas **worker ke siwa kisi se poochne ko tha hi nahi**, aur **yeh Nisha ki apni zimmedari thi**.
- Faisla **aaj shaam tak** karna hai.

## 7. Page ke Quiz ka Jawab

**Sawal 1:** Option 1 (better rule) phir bhi kamzor kyun hai?
**Sahi jawab: A.** Yeh abhi bhi sirf ek **sentence** hai, aur channel ka **koi bhi member isay rewrite** kar sakta hai.

(Quiz mein 5 sawal hain, sirf pehla page par nazar aaya.)

## 8. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| Dana ka sawal | Ghair-mojoodgi mein file kaun release kare? Jawab **har Friday sach** hona chahiye |
| Channel ki haqeeqat | 3 log poochh sakte hain, 1 mailbox bhejta hai, **access sab ka same** |
| Option 1 | **Rule** (words), 1 ghanta, free. Sab member phir bhi maang/edit kar sakte hain |
| Option 2 | **Release channel** (setting), aadha din. Sirf Nisha + Sana. Approver har Friday chahiye |
| Option 3 | **Approval system** (record), $6,000 + $60/month. Worker sirf propose kare |
| Release channel ki hadd | Insaan **apne email** se phir bhi bhej sakta hai, magar naam Hamza ka dikhega |
| Approval record mein | Kis ne, kaun sa exact file version, kis ko, kab. **Expire** aur **ek baar** use |
| Asli control (Option 3) | System **mismatch par send karne se inkar** karta hai |
| Tool badalna | ChatGPT par jana "worker kis ki baat maane" ka jawab nahi deta |
| Nichor | **Trust kam nahi hota, chhote group mein chala jata hai** |

## 9. Is Page se Seekhne Wali Baatein

1. **Faisla design ka hai, insaan ki himmat ka nahi.** Hamza ne Friday ko wohi kiya jo ek insaan karta jab uske paas poochhne ko koi na ho. Nisha ne maana ke yeh uski zimmedari thi.
2. **Cost aur safety ka tawazun.** Sab se mazboot option (approval system) bhi sab se mehnga hai, aur chhoti firm ke liye har cheez ka ek price hai.
3. **Words (rule) sab se sasta aur sab se kamzor**, **setting** darmiyani, **record** sab se mazboot.
4. **Har solution ki ek nayi zimmedari** aati hai (jaise release channel mein Friday ko approver ki mojoodgi).
5. **Faisla sirf Nisha ka hai**, koi tool ya skill iska jawab nahi de sakti.

Agla page *Questions for discussion* hai. Share karo to uske notes bhi isi style mein bana dunga.