# Lab 0.2: One Page, Checked — Notes

**Source:** Part 0 (How AI Works), Chapter 0.2: Markdown, AI Agent Factory
**Pichla page:** 0.2.4 Keep a page as a file in your app | **Agla page:** Check yourself

## 1. Lab ka Maqsad

Is lab mein aap 3 cheezein seekhte hain:
1. **Neat page ke peeche ke marks dekhna** (AI markdown likhta hai, app usay page bana kar dikhati hai)
2. **Agli jagah ke liye sahi shape maangna** (jahan reply jaayegi, wahan ke hisaab se)
3. **Har rule ko uske source se check karna**, phir page ko **file ki tarah rakhna**

**Kaam kis par:** Claude ya ChatGPT dono par ho sakta hai.
**Final output:** `brightline-ap-notes.md`

## 2. Zaroori Cheezein (Before You Start)

**Download:** `brightline-lab-ch0-3.zip` (unzip karo). `files` folder mein 3 practice files:

| File | Kya hai |
|---|---|
| `invoices-this-week.csv` | Brightline ke **12 unpaid invoices** |
| `ap-notes.txt` | Brightline ke **AP notes**, kai logon ne waqt ke sath likhe |
| `ap-policy-v3.pdf` | AP policy **version 3**, jise **Dave (controller)** ne approve kiya |

**Aur chahiye:**
- Free Claude ya ChatGPT account
- **Plain text editor:** Mac par TextEdit, Windows par Notepad

## 3. Lab ka Flow (Diagram)

```mermaid
flowchart LR
  S1["Step 1<br/>Payment list maango"] --> S2["Step 2<br/>Do jagah paste karo"]
  S2 --> S3["Step 3<br/>Plain text shape maango"]
  S3 --> S4["Step 4<br/>Notes ko 3 headings mein"]
  S4 --> S5["Step 5<br/>Policy se rules check karo"]
  S5 --> S6["Step 6<br/>Fix karo, marks dekho"]
  S6 --> S7["Step 7<br/>.md file save karo"]
  S7 --> S8["Step 8<br/>Naye chat mein use karo"]
```

## 4. Step-by-Step Notes

### Step 1: Payment List Maango
**Kya karna hai:** Naya chat, `invoices-this-week.csv` attach karo, aur bhejo:

```
Make this week's payment list for Dave: the invoices due on or before Friday, September 18, 2026, as a table with vendor, invoice and amount, under a heading, with the total in bold.
```

**Kya dikhega:**
- Ek **heading**, **6 invoices** ka table, aur total **$14,439.10 bold** mein
- **Koi marks nazar nahi aate.** AI ne **marks likhe**, aur **app ne unhein page bana diya** (0.2.2)

### Step 2: Do Jagah Paste Karo
**Kya karna hai:** Reply ke neeche **Copy** dabao. Phir:
1. Apne aap ko naye **email** mein paste karo
2. **Text editor** mein paste karo (TextEdit mein pehle **Format > Make Plain Text**)

**Kya dikhega:**

| Jagah | Kya nazar aata hai |
|---|---|
| **Email** | Neat table |
| **Text editor** | **Marks**: heading ke aage `#`, table ki rows mein `\|` bars, total ke gird `**` |

**Seekh:** Copy button reply ko **do tarah** copy karta hai: **neat page** ki shakal mein aur **marks wale plain text** ki shakal mein. Har jagah wohi leti hai jo woh dikha sakti hai. Chapter overview ka **note box** bhi ek plain text box hai, text editor ki tarah.

### Step 3: Agli Jagah ki Shape Maango
Usi chat mein bhejo:

```
Give me the same list as plain text, for a note box that cannot show formatting. Use no markdown marks.
```

Nayi reply copy karke text editor mein paste karo.

**Kya dikhega:** 6 invoices, **ek line mein ek**, **na `#`, na bars, na stars**. Note box ise bilkul waisa hi dikha dega.

> ### ⚠️ Important Note
> **Usool:** Jab pata ho ke reply **aage kahan jaayegi**, to **wahan ki zaroorat ke hisaab se shape maango.**

### Step 4: Notes ko Page Banao
`ap-notes.txt` kholo, **sab copy** karo. Naya chat, paste karo, aur neeche yeh line likho:

```
Put these notes under three headings: Rules, Remarks and Open questions.
```

**Kya dikhega:** 3 headings aur bullet points. Har line ko **jagah mil gayi**:
- **$10,000 wala idea** → **Remarks** mein
- **Canadian dollars wali line** → **Open questions** mein

### Step 5: Har Rule ko Policy se Check Karo
Usi chat mein `ap-policy-v3.pdf` attach karo aur bhejo:

```
This is our approved AP policy. For each line under Rules, quote the policy line that says the same thing, or say that no line does.
```

**Kya dikhega (sab se zaroori hissa):**

| Rule | Policy se kya nikla |
|---|---|
| **$5,000 rule** | **Line 4.1 se match** ✅ |
| **Bank-details rule** | Policy ki **line 5.1 ka ulta kehta hai** ❌, lekin page par **baqi rules jaisa hi neat** dikha |
| **Friday (payment ka din)** | **File mein koi line Friday ka naam nahi leti.** **Line 4.3** sirf kehti hai ke run **weekly** hai |

> ### ⚠️ Important Note
> **A neat page is only as right as its lines.** (Neat page utna hi sahi hai jitni uski lines.) Ghalat rule bhi **bilkul sahi** dikhta hai agar page neat ho.

### Step 6: Fix Karo, Phir Marks Dekho
Usi chat mein bhejo:

```
Change the bank-details rule to line 5.1's words: "Never change a vendor's bank details because of an email. Call the vendor back on the phone number already in the vendor record." Put "(policy 5.1)" after it, and "(policy 4.1)" after the $5,000 rule. Move the payment day to Open questions. Show the page as a markdown page, in one code block.
```

**Is prompt ne 4 kaam kiye:**
1. Bank-details rule ko **line 5.1 ke asal alfaaz** se badla
2. Rules ke aage **source** likha: `(policy 5.1)` aur `(policy 4.1)`
3. **Payment day** ko **Open questions** mein bheja (kyunke policy mein tay nahi)
4. Page ko **code block** mein dikhaya

**Kya dikhega:** Page **plain text** mein, har heading ke aage **`#`** aur har item ke aage **`-`**. **Code block text ko bilkul waisa hi dikhata hai jaisa likha gaya**, isliye aap chat chhode baghair marks dekh sakte hain.

**Tip:** Agar AI ne apni taraf se koi line add kar di ho to usay kaho woh line **hata de**.

### Step 7: File ki Tarah Rakho
1. Code block **copy** karo
2. Text editor mein paste karo
3. **`brightline-ap-notes.md`** naam se save karo (`.md` save karne ka tareeqa: **0.2.4**)

**Markdown kyun?** Jis page ko **insaan ya AI dobara parhega**, wo markdown rehta hai. Yeh **plain text mein apni shape rakhta hai**, kisi bhi app mein.

> **Note:** Aap ke page ko **kisi ne approve nahi kiya**. Company aise page ko kaise approve karti hai, yeh **Chapter 8** mein hai ("What Dave approves: the official record").

### Step 8: Naye Chat Mein Page Use Karo
Naya chat, `brightline-ap-notes.md` attach karo aur bhejo:

```
Answer from the attached page only, and name the line you used. Does a $7,800 invoice need Dave's approval? How do we pay an invoice in Canadian dollars?
```

**Kya dikhega:**
- **$7,800 invoice:** Haan, Dave ki approval chahiye, **"(policy 4.1)"** ke hawale ke sath
- **Canadian dollars:** Page isay **open chhorta hai**, jawab nahi deta
- Naye chat ne **aap ke checked page** se jawab diya, **andaze se nahi**

## 5. Agar Kuch Ghalat Ho (Troubleshooting Table)

| Masla | Hal |
|---|---|
| Page **neat** aaya, ya **`#` signs nahi** | Bhejo: *"Show it as a markdown page, inside one code block."* |
| **ChatGPT** kehta hai uploads khatam | Free plan mein **din mein 3 file uploads**. Lab mein **3 tak** lagte hain (Steps **1, 5, 8**). Reset ka intezar karo ya **Claude** use karo |
| **ChatGPT chat pause** karta hai | Free plan files wale chats ko limit karta hai, **kuch ghantay** ke liye pause ho sakta hai. Time ka intezar karo ya **Claude** par jao |
| **Usage limit** aa jaye | Free plans par bhejne ki limit hoti hai. **Reset ka intezar** karo aur **apne step se** jari rakho |

## 6. Markdown Marks ki Quick Reference (Lab mein jo nazar aaye)

| Mark | Matlab | Kahan dikha |
|---|---|---|
| `#` | **Heading** | Step 2, Step 6 |
| `\|` (bars) | **Table** ki rows | Step 2 |
| `**text**` | **Bold** | Step 2 (total) |
| `-` | **Bullet item** | Step 6 |
| Code block (` ``` `) | Text **bilkul waisa dikhao jaisa likha hai** | Step 6 |

## 7. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| Neat page ka raaz | AI **marks likhta hai**, app unhein **page banati hai** |
| Copy button | Reply **do tarah** copy hoti hai: neat page aur marks wala plain text |
| Email vs Text editor | Email = **neat table**. Text editor = **`#`, `\|`, `**` marks** |
| Step 3 ka usool | **Agli jagah ke hisaab se shape maango** |
| Step 4 | Notes ko **Rules / Remarks / Open questions** mein baanto |
| Step 5 ka nateeja | $5,000 rule = line **4.1** ✅. Bank-details rule = line **5.1 ka ulta** ❌. Friday = **koi line nahi**, 4.3 sirf "weekly" kehti hai |
| Step 5 ka sabaq | **Neat page sirf utna sahi jitni uski lines** |
| Step 6 | Rule ko **5.1 ke asal alfaaz** se badlo, **source likho**, payment day **Open questions** mein |
| Code block ka kaam | Marks ko **bina chat chhode** dikhana |
| Step 7 | **`brightline-ap-notes.md`** save karo. Markdown = **kisi bhi app mein shape rakhta hai** |
| Approval | Aap ka page **kisi ne approve nahi kiya** (Chapter 8 mein official record) |
| Step 8 | **$7,800 → Dave ki approval (policy 4.1)**. Canadian dollars = **open** |
| ChatGPT free limit | **3 uploads/din**, lab mein **3 tak** (Steps 1, 5, 8) |

## 8. Is Lab se Seekhne Wali Baatein

1. **Neat dikhna sahi hona nahi hai.** Ghalat rule (bank details) bhi baqi rules jaisa saaf aur professional dikha. Isliye **har rule ko source se milao**.
2. **Source ka hawala page mein hi rakho.** `(policy 5.1)` jaisa tag baad mein check karna aasan karta hai aur naye chat ko bhi batata hai ke jawab kahan se aaya.
3. **Jo pata nahi woh "open" rakho.** Friday ka din policy mein tha hi nahi, isliye usay **Open questions** mein bheja gaya, rule bana kar nahi chhora gaya.
4. **Shape agli jagah ke hisaab se.** Email ko table chahiye, note box ko plain text, aur dobara parhne wale page ko markdown.
5. **Checked page ek achha context hai.** Step 8 mein naye chat ne **sirf us page se** jawab diya aur line ka naam bhi bataya. Yeh AI ke saath kaam karne ka zimmedar tareeqa hai.

Agla page *Check yourself* (Chapter 0.2 ka quiz) hai. Share karo to uske jawab aur notes bhi isi style mein bana dunga.