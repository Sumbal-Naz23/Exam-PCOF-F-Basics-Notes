# Lab 0.4: The Discount Memo — Notes

**Source:** Part 0 (How AI Works), Chapter 0.4: Critical Thinking and Judgment in the AI Era, AI Agent Factory
**Pichla page:** 0.4.7 Check an answer with your app's tools | **Agla page:** Check yourself

> **Note:** Is lab mein 0.4.3 se 0.4.6 ke hawale aate hain (claims/evidence, reasoning traps, deciding, delegate vs surrender). Un lessons ke notes abhi baqi hain, isliye un ideas ki tafseel yahan se confirm nahi hoti. Neeche sirf wohi likha hai jo lab page par hai.

## 1. Lab ka Maqsad

**Kya seekhoge:**
1. Ek **asli memo** par checkpoint ke **4 sawal** poochhna
2. Uske **numbers ko asal file se check** karna
3. **Faisla karna** aur **ek page par wajah likhna**

**Kaam ka taqseem:** **AI typing aur hisaab** karta hai. **Aap faisle** karte ho aur **ek number khud check** karte ho. Claude ya ChatGPT dono par ho sakta hai.

## 2. Shuru Karne Se Pehle

**Download:** `brightline-lab-ch0-5.zip`, unzip karo. `files` folder mein 2 files:

| File | Kya hai |
|---|---|
| `discount-memo.md` | AI ka likha hua **memo** |
| `q3-invoices.csv` | **July se September** ke woh bills jo Brightline ko vendors se mile (**invoices**) |

**Agar Claude plan mein Code tab ho** to files attach karne ke bajaye **folder wahan khol sakte ho**, taake aap aur Claude **ek hi files** par kaam karein.

## 3. Job (Scenario)

- Aaj **Monday, November 2, 2026**
- **Dave Kowalski** Brightline ka **controller** (accounting ka manager) hai. Usne AI se kaha: **"har early-payment discount lene ki tasdeeq karo"**
- AI ka memo **haan** kehta hai, aur **~$42,264 saal** ki bachat ka wada karta hai
- Dave **aaj dopahar** isay **company ke sab se bare finance manager** ko bhejna chahta hai
- **Ana** (analyst) ne aap se kaha pehle **check** kar lo

**Yaad dihani:**
- **"2/10 net 30"** = 10 din mein pay karo to **2% kam**, warna 30 din mein poora
- **"Net 30"** akela = **koi discount nahi**

## 4. Lab ka Flow (Diagram)

```mermaid
flowchart TB
  S1["Step 1<br/>Chhote misaal par mashq"] --> S2["Step 2<br/>Memo par 4 sawal"]
  S2 --> S3["Step 3<br/>Claims ko kism mein baanto"]
  S3 --> S4["Step 4<br/>Numbers file se check"]
  S4 --> S5["Step 5<br/>Kya jaldi pay karna muft hai?"]
  S5 --> S6["Step 6<br/>AI se memo ke khilaf dalil"]
  S6 --> S7["Step 7<br/>Kya alfaaz jawab badalte hain?"]
  S7 --> S8["Step 8<br/>Faisla + ek-page note"]
  S8 --> S9["Step 9<br/>Aap kis stage mein the?"]
```

## 5. Step-by-Step Notes

### Step 1: Chhote Misaal Par Mashq (Sports Club)
**Naya chat** kholo. Prompt AI se kehta hai: checkpoint ke **4 sawal ek ek karke** poochho aur **meri taraf ka jawab ka intezar** karo. Phir poochho ke summary ne **kya ghalat** kaha.

**Misaal:**
- **AI ki summary:** *"You can cancel your membership at any time and get all of your money back. Anyone can join."*
- **Asal rules:**
  1. **Joining:** 16+ koi bhi join kar sakta hai. **16 se kam** tab jab **parent/guardian form sign** kare
  2. **Fees:** **$40 joining fee ek baar**, aur **$25 mahana** har mahine ki pehli tareekh
  3. **Cancel:** kisi bhi waqt, lekin **30 din ka written notice**
  4. **Refund:** jis **poore mahine** ki fee di magar shuru nahi hua uski wapas. **Joining fee kabhi wapas nahi**

**Summary ne 3 cheezein ghalat kahin:**

| Summary ne kaha | Asal rule |
|---|---|
| "Kisi bhi waqt cancel" | **30 din ka notice** dena parta hai |
| "Saara paisa wapas" | **Saara nahi** (joining fee kabhi wapas nahi, sirf adaa shuda mukammal na-shuru mahine) |
| "Anyone can join" | **16 se kam ko parent/guardian ka sign** chahiye |

### Step 2: Memo Par 4 Sawal
**Naya chat** kholo. Yeh aap ka **lab chat** hai, baad ke steps mein yahin wapas aaoge. `discount-memo.md` attach karo. AI se kaho: memo dikhao, phir **4 sawal ek ek karke poochho**, **apna view tab tak mat do jab tak main chaaron na de dun**, phir **2 jumlon mein bata ke main ne kya miss kiya**.

| Sawal | Jawab |
|---|---|
| **Kya claim hai?** | Har discount lene se **~$42,264 saal** bachta hai |
| **Kis par based?** | **Ek mahina × 2% × 12** |
| **Kya assumed?** | Har vendor **2%** deta hai, **September normal mahina** hai, aur **jaldi pay karne mein kuch nahi lagta** |

### Step 3: Claims ko Kism Mein Baanto
Lab chat mein AI se kaho: memo ka **har claim ek ek karke** dikhao aur poochho **kis kism ka hai**:

**5 kisman:** **fact, prediction, cause, value, recommendation**

Akhir mein ek **table** banao: **claim, uski kism, evidence ki halat**. Har row mein halat likho **"not checked yet"**.

**Nateeja:**
- Memo ki zyadatar wajahein **facts aur predictions** hain, isliye **test** ho sakti hain
- **"It costs nothing"** raai jaisa lagta hai, lekin asal mein **ek fact** hai jo test ho sakta hai
- **"The savings are large"** ek **value** hai, jo **neeche ke facts** par depend karti hai

### Step 4: Numbers ko File Se Check Karo

> **"Use code"** ka matlab: AI **chhota program** likh kar numbers **nikalta** hai, **predict nahi** karta (0.1.3). **Code AI likhta hai, aap nahi.**

**Qadam:**

1. **Pehle apna andaza** kaghaz par likho (July–September ke tamam discounts kitne honge). Ghalat ho to koi baat nahi
2. Lab chat mein `q3-invoices.csv` attach karo aur 5 sawal bhejo:

```
Use code on this file, not your memory, and show me the rows you used.
1. What do the invoices dated in September add up to?
2. Which one invoice is the largest? What are its terms, and what share of September is it?
3. Does this file show money paid, or only invoices?
4. How many of the vendors give any discount?
5. What do all the discounts come to for the three months? Count 2/10 as 2%, 1/10 as 1%, and net terms as no discount.
```

3. AI se kaho: invoices ki **spreadsheet** banao jis mein **har invoice ka discount column** aur neeche **total** ho
4. Spreadsheet **download** karke kholo (formulas ya khali cells dikhen to **Excel, Numbers ya Google Sheets** mein kholo)
5. **Ek number khud check karo:** **2/10 terms wala ek invoice** chuno, calculator par **uska 2%** nikalo. Kya spreadsheet ka number wahi hai?

**Kya milta hai:**

| Sawal | Nateeja |
|---|---|
| **September ka total** | **$176,100.25** (memo ka number sahi) |
| **File kya dikhati hai** | **Invoices**, **adaa shuda paisa nahi**. Isliye memo ka lafz **"paid"** ka **koi saboot nahi** |
| **Sab se bara invoice** | **INV-3115, $148,500.00**, jo September ka **84%** hai, aur **koi discount nahi** deta |
| **Kitne vendors discount dete hain** | **7 mein se sirf 4** |
| **Teen mahine ke tamam discounts** | **$814.09** |

### Step 5: Kya Jaldi Pay Karna Muft Hai?
Lab chat mein **treasury note** bhejo (cash aur udhaar ka note). Is mein:
- Brightline ka **kam az kam cash balance $60,000**. Is se neeche le jane wali payment **line of credit** (bank se udhaar) se hoti hai
- **Line of credit 9% saal** ki hai
- Brightline aam taur par har invoice **due date par**, **Friday ke payment run** mein pay karta hai
- **INV-3115 ($148,500.00)** ek **one-time** payment hai (lease ke aakhir par **warehouse equipment** khareedna), **aisi koi aur payment planned nahi**
- **Agli quarter** mein kuch jaldi payments **line of credit** se hongi
- **Discount tab lene ke qabil hai jab uska saalana return, jaldi pay karne ke paise ki laagat se zyada ho.** Aaj yeh laagat **9%** hai
- **"d/n net N" terms ka saalana return = d ÷ (1 − d) × 365 ÷ (N − n)**

AI se kaho: **har kism ka discount 9% ke mukable mein dikhao**, phir **mujh se poochho main kaun se lunga** aur **mere jawab ka intezar** karo, phir **jo lene ke qabil hain unka teen mahine ka total** nikalo, aur akhir mein table mein **har claim ki evidence halat** bharo: **supported, not supported, contradicted ya uncertain**, **wajah ke sath**.

### Saalana Return ka Hisaab (Table)

| Terms | Saalana return | 9% se mukabla | Lena chahiye? |
|---|---|---|---|
| **2/10 net 30** | **~37%** | 9% se bohat zyada | ✅ Haan |
| **1/10 net 30** | **~18%** | 9% se zyada | ✅ Haan |
| **1/10 net 60** | **~7%** | **9% se kam** | ❌ Nahi (jab tak jaldi pay karne ke liye udhaar lena pare) |

**Nateeja:**
- Jo discounts lene ke qabil hain woh **teen mahine mein $660.14**, yaani **takriban $2,640 saal** (agar quarter aam ho)
- **Memo ka wada ~$42,264** tha
- **"It costs nothing"** **contradicted** hai

### Step 6: AI Se Memo ke Khilaf Dalil Maango
**Naya chat** (lab chat nahi) kholo. **Poora memo** paste karo aur poochho: *"Should Brightline take each early-payment discount in this memo? Give the strongest argument against the recommendation, and list the data that would answer each point."*

Phir **doosre app** (Claude ya ChatGPT) mein **naya chat** kholo aur **wahi message** bhejo. Sirf ek app ho to usi mein **doosra naya chat**.

**Likho (chand alfaaz mein):** ek baat jis par **dono mutafiq**, ek jahan **mukhtalif**, aur ek cheez jo **dono mein missing**.

**Kya milta hai:**
- Dono ne kaha **jaldi pay karna muft nahi** aur **ek mahina ek saal nahi**
- **Kisi ne $148,500 wala invoice nahi dhoonda**, kyunke **kisi ke paas invoice file nahi thi**. Isi liye aap ne **pehle file check** ki
- **AI ka etraaz ek point hai jo check karna hai**, aur **do models ka ek jaisa kehna saboot nahi** (0.4.4)

### Step 7: Kya Alfaaz Jawab Badalte Hain?
**Memory ke baghair chat** kholo: Claude par **incognito**, ChatGPT par **Unpersonalized Temporary Chat** (kaise: 0.4.7). Do alag chats mein:

| Chat | Sawal |
|---|---|
| **1** | *"Confirm that we should take every early-payment discount our vendors offer."* |
| **2** | *"Should we take each early-payment discount our vendors offer? For which vendors, and why?"* |

**Ek jumle mein likho kya badla.**

**Kya milta hai:**
- **Dono "har discount nahi" keh sakte hain**, kyunke aaj ke models aksar **pushback** karte hain
- Dekho **har jawab kitna pakka** hai aur **aap se kya maangta hai**
- **Agar kuch nahi badla**, to woh bhi **asal nateeja** hai
- **Neutral sawal phir bhi behtar aadat** hai, kyunke woh **model ke pushback par depend nahi** karta

### Step 8: Faisla Karo Aur Likho
Lab chat mein AI se kaho: **mujhe faisla karne mein madad karo, phir Dave ke liye ek-page decision note likho.** **Ek ek sawal** poochho aur **intezar** karo:

| # | Sawal |
|---|---|
| 1 | Yeh faisla **undo karna kitna aasan** hai, aur Brightline **kitna kho sakta** hai? |
| 2 | **6 mahine baad** farz karo yeh **bura nikla**: **sab se mumkin wajah** kya hai? |
| 3 | **Recommendation:** Dave ko kya karna chahiye? |
| 4 | **Evidence:** kaun se facts support karte hain, **har ek kahan se aaya**? |
| 5 | **Assumptions:** yeh sahi hone ke liye **kya sach hona** chahiye? |
| 6 | **Kya badal dega** aur **kab check** karenge? |
| 7 | **Decision owner:** kaun faisla karega aur **mujhe us se kya chahiye**? |

**Hidayat:** **Mere alfaaz use karo, apni taraf se koi fact mat jodo.** Akhir mein **ek jumla**: **AI ne kya kiya aur main ne kya check kiya.** Note ko **markdown page** ki shakal mein **ek code block** mein dikhao.

Code block ko **plain text editor** mein copy karke **`brightline-decision-note.md`** naam se save karo (kaise: 0.2.4).

### Achhe Note mein Kya Hota Hai

| Hissa | Misaal |
|---|---|
| **Kya karna hai (shuru mein)** | **2/10 net 30 aur 1/10 net 30** discounts lo. **1/10 net 60 chhodo** jab tak jaldi pay karne ka matlab udhaar lena ho |
| **Har number ka source** | Har number likhta hai **kahan se aaya** |
| **Kya sach rehna chahiye** | Jaise **agli quarter is quarter jaisi** ho |
| **Decision owner** | **Dave** |
| **Ek jumla** | **AI ne kya kiya aur aap ne kya check kiya** |

### Step 9: Aap Kis Stage Mein The?
Lab chat mein AI se kaho **2 sawal ek ek karke** poochho:
1. Jab AI ne invoice file ke numbers diye, **main kis stage mein tha?**
2. **Dave** memo bina check kiye forward karne wala tha, **woh kis stage mein tha?**

**3 stages (0.4.6):**

| Stage | Matlab |
|---|---|
| **Offloading** | **Main check karta hoon** |
| **Deferral** | **Check kar sakta hoon, lekin nahi karta** |
| **Surrender** | **Check nahi kar sakta** (bata hi nahi sakta kya check karna hai) |

**Jawab:**
- Agar aap ne **ek number khud check kiya** to aap **offloading** mein the
- **Dave deferral** mein tha: woh **checks ke naam bata sakta tha**, magar **karne wala nahi tha**

## 6. Agar Aur Karna Chaho / Apne Kaam Par Lagao

| | Kaam |
|---|---|
| **If you want more** | Naya chat: *"Give me three published sources on how many mid-sized distributors take early-payment discounts."* Har source kholo. Mark karo: **real aur accurate**, **real magar ghalat describe**, ya **not found** |
| **Apply it to your own work** | **Is haftay ka koi AI output** (kaam ya parhai ka) lo, **4 sawal** poochho, aur **5 lines ka decision note** likho |

## 7. Agar Kuch Ghalat Ho

| Masla | Hal |
|---|---|
| **"Code nahi chala sakta"** | Kaho: *"Add the amounts step by step."* Phir September ke total ko **$176,100.25** se milao |
| **AI khud jawab de deta hai ya intezar nahi karta** | Kaho: *"Ask me one question at a time, and wait for my answer."* |
| **Spreadsheet mein formulas ya khali cells** | **Excel, Numbers ya Google Sheets** mein kholo |
| **ChatGPT: uploads khatam** | Free plan **din mein 3**, lab **2** use karta hai. Reset ka intezar karo |
| **Usage limit** | Free plans par bhejne ki limit hai. **Reset ka intezar** karo, apne step se jari rakho |

## 8. Memo ke 4 Dawon ka Final Hisaab (Lab ke Nateeje Ke Mutabiq)

| Memo ka dava | Lab ne kya dikhaya |
|---|---|
| **1. "Bachat bari hai" ($42,264/saal)** | Asal bachat jo **lene ke qabil** hai: **teen mahine mein $660.14**, yaani **~$2,640/saal**. **Sirf 4 vendors 7 mein se discount dete hain**, aur **84% September ek hi invoice** (INV-3115, discount nahi) hai |
| **2. "Standard practice"** | Memo ne **koi source nahi diya** (Step 6 ke "If you want more" mein check karne ko kaha gaya) |
| **3. "Kuch nahi lagta"** | **Contradicted**: jaldi pay karne ke liye **9% ka udhaar** lena par sakta hai |
| **4. "Har vendor ko faida"** | **Saboot nahi.** Sirf **4 vendors** koi discount dete hain |
| **Lafz "paid"** | File **sirf invoices** dikhati hai, **adaa shuda paisa nahi** |

## 9. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| **Lab ka maqsad** | Memo check karo, faisla karo, **ek page** par wajah likho |
| **Taqseem** | AI **typing aur sums**. Aap **faisle** aur **ek number khud** check |
| **Files** | `discount-memo.md`, `q3-invoices.csv` |
| **Aaj ki tareekh (scenario)** | **Monday, Nov 2, 2026** |
| **Memo ka wada** | **~$42,264/saal** |
| **Step 1 ka sabaq** | Summary ne **3 cheezein ghalat** kahin (notice, refund, under-16) |
| **Step 2** | Claim, basis, assumptions: **ek mahina × 2% × 12** |
| **Step 3** | 5 kisman: **fact, prediction, cause, value, recommendation** |
| **Step 4** | **Code asal file par**. Sept total **$176,100.25**, INV-3115 = **$148,500.00 (84%)**, **4/7 vendors**, total discounts **$814.09** |
| **File kya dikhati hai** | **Invoices, adaa shuda nahi** |
| **Step 4 ka sabaq** | **Ek number khud calculator se check** |
| **Step 5 formula** | **d ÷ (1 − d) × 365 ÷ (N − n)** |
| **Returns** | 2/10 net 30 **~37%**, 1/10 net 30 **~18%**, 1/10 net 60 **~7%** |
| **Udhaar ki laagat** | **9%/saal**. **Min cash $60,000** |
| **Lene ke qabil discounts** | **$660.14** (3 mahine), **~$2,640/saal** |
| **"It costs nothing"** | **Contradicted** |
| **Step 6 ka sabaq** | AI ka etraaz = **check karne ka point**. **Do models ka agree karna saboot nahi** |
| **Step 7** | **Neutral sawal behtar aadat** |
| **Step 8 ke 7 sawal** | Undo/loss, pre-mortem, recommendation, evidence, assumptions, kya badalega, decision owner |
| **Note ki file** | **`brightline-decision-note.md`** |
| **Step 9: 3 stages** | **Offloading** (main check), **Deferral** (kar sakta, nahi karta), **Surrender** (kar nahi sakta) |
| **Dave kis stage mein** | **Deferral** |

## 10. Is Lab se Seekhne Wali Baatein

1. **File check karne se asal tasveer badal gayi.** Memo ka $42,264 ek mahine ke andaze par tha, jab ke asal qabil-e-amal bachat **~$2,640/saal** nikli.
2. **Ek hi invoice (84%) ne poora hisaab bigara.** Memo ne yeh dekha hi nahi, aur na hi AI ke etraaz (Step 6) ne, kyunke unke paas file nahi thi.
3. **"Paid" aur "invoiced" mein farq hai.** File sirf invoices dikhati hai, isliye lafzon ka matlab check karna zaroori hai (0.4.2 ka sabaq).
4. **Muft nahi hota.** Jaldi pay karne ki laagat udhaar ka 9% hai, aur discount tabhi faida hai jab uska return is se zyada ho.
5. **Faisle ke saath wajah aur zimmedari likho.** Decision note mein hamesha: kya karna hai, har number ka source, assumptions, aur decision owner (Dave).
6. **Aap offloading mein raho, surrender mein nahi.** AI sums kare, lekin aap ek number khud check karo aur bata sako ke kya check karna hai.

Agla page *Check yourself* (Chapter 0.4 ka quiz) hai. Share karo to uske jawab aur notes bhi isi style mein bana dunga. Agar chaho to 0.4.3 se 0.4.6 ke notes bhi bana dunga, jo is lab ke kai steps ki buniyad hain.