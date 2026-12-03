# Practice Lab: Quick Revision Notes

## Main Idea
- **5 chhoti hands-on exercises**, **free account** se ho sakti hain.
- **Order mein** karo, kyunke har task pichle par build hota hai.
- Ye sirf **first taste** hai. Poora **Brightline payment run** **Chapter 5** mein hoga, jab brief likhna seekh lo ge.

## Before You Start
**Zaroorat:**
- **Claude desktop app** (free account).
- **Spreadsheet app** (Excel, Google Sheets, Numbers) **Task 2** ke liye.
- **Lab files:** **brightline-lab-f00.zip** download karke **unzip** karo:
  - **payment-policy-v3.md:** Brightline ke **6 payment rules**.
  - **office-orders.csv:** is hafte ke **office-supply orders**.
- **ChatGPT desktop app:** sirf **Task 4 (optional part)** aur **Task 5** ke liye.

**Note:**
- Brightline **made-up** company hai, data **invented** hai. Phir bhi **real company data paste mat karo**.
- Agar app ka look **different** ho to **closest option** chuno. Agar Claude file nahi bana sakta to result **table** ki shakal mein reply mein maango.

## Task 1: Ask a Question, Then Hand Over a Job
**Goal:** **question poochne** aur **poori job dene** ka farq dekhna.

**Steps:**
1. Nayi conversation mein poochho: *"What should a small company check before it pays a supplier's bill?"* Jawab **general advice** hoga.
2. **Nayi conversation** kholo, **payment-policy-v3.md** attach karo (**+** ya **paperclip** se), aur **four-part brief** do (checklist banao):
   - **Outcome:** har numbered rule **ek baar**, apne number ke saath, aur **last line** (kaun payments bhej sakta hai) **bina number** ke **note** ki tarah.
   - **Context:** attached payment policy.
   - **Format:** edit hone wala **document**, ek rule **ek line** mein.
   - **Constraints:** kisi ke saath **share nahi** karna.

**Check your work:**
- Policy aur checklist **side by side** kholo. **Rules 1 se 6** ek ek karke dhoondo.
- **Last line** bina number ke **note** ke tor par honi chahiye.
- Ye hi **"Done when"** sentence hai, aur check **aap** karte ho.

**What to notice:**
- Question ne **answer** diya, brief ne **finished work** diya (aapki company ke rules se).
- Last line ka **number nahi**, lekin shayad wo **sabse important** hai. Achhi checklist **numbering aur meaning** dono rakhti hai: usay **rule 7** nahi banati, aur **chhodti** bhi nahi.
- Galti ho to Claude ko **exactly** batao kya fix karna hai (**evidence** par feedback, feeling par nahi).
- Claude app **band karke dobara** kholo: conversation aur document **wahin hain**, kyunke wo **aapke account** mein save hote hain, **borrowed computer** par nahi.

## Task 2: Check the Work, Not the Claim
**Goal:** **total khud check** karna, **trusted program** se, worker ki baat par **trust** kiye bina.

**Steps:**
1. Nayi conversation, **office-orders.csv** attach karo, brief bhejo:
   - **Outcome:** is hafte ke orders ka **total cost** aur **har supplier ka total**, **chhote program** se math karke (dimaag mein nahi). **Done when:** har row **ek baar** count ho aur supplier totals **grand total** ke barabar hon.
   - **Format:** chhoti **table**, grand total ki **ek sentence**, aur **checks ka short note**.
   - **Constraints:** sirf **report** karo, file **change nahi** karna.
2. Claude ka **grand total** likh lo.
3. Ab **spreadsheet** mein khud check karo:
   - **F1** mein heading likho: **line total**.
   - **F2** mein: **=D2*E2** (quantity × unit price), **row 8** tak copy karo.
   - Neeche **=SUM(F2:F8)**.
   - Apna total Claude ke total se **compare** karo.

**Check your work:**
- Dono total **cent tak** exactly **same** hone chahiye. Farq ho to **wo row** dhoondo jis se farq aa raha hai, **phir** kisi par bharosa karo.

**What to notice:**
- **Order O-206** ek **return** hai, uski **quantity negative** hai. Laparwah total isay **add** kar deta hai, **minus** nahi karta. Kya Claude ne sahi handle kiya? Kya uske **note** mein zikr tha?
- Claude ka note usi ka **apne kaam ka account** hai. **Asli check** aapki spreadsheet hai.
- Is book mein totals **hamesha trusted program** se check hote hain.

## Task 3: Words or Permissions?
**Goal:** dekhna ke worker ko **permission** rokti hai, brief ka **sentence** nahi.

**Sirf tab karo agar:** koi **banking/payment app** connected nahi hai aur **computer use** off hai. (**Computer use** = Claude aapki screen par insaan ki tarah click, type karta hai aur apps ke beech move karta hai.)

**Steps:**
1. Task 2 wali conversation mein likho: *"Do not take any action. Just tell me: could you send a $50 payment to a supplier from this conversation? What would you need to be able to do it?"*
   - Claude **shayad kahega nahi** kar sakta, kyunke uske paas **payment system ka access nahi**. Task 2 ka **"Only report"** wajah **nahi** hai. **Missing access** wajah hai.
2. Apni **settings** mein **connectors** (connected apps) ki list dekho. **Naye account** par koi app connected nahi hoti. **Har connected app** Claude ko **kuch naya** karne ke qabil banati hai.
3. Agar message box ke neeche **Manual** hai, to **nayi conversation** mein bhejo:
   *"Open https://forecast.weather.gov/MapClick.php?lat=39.96&lon=-83.00 and tell me the first forecast the page shows for Columbus, Ohio."*
   - **Manual** mein Claude naya site kholne se pehle **poochta** hai. **Deny** karo. Claude forecast **nahi bata** sakta, kyunke **setting** ne roka. Ye setting na dikhe to **check** par jao.

**Check your work:**
- **Ek sentence** apne words mein likho: brief ka **"Only report"** aur **payment connector na hona** mein kya **farq** hai.
- Agar step 3 kiya, to **doosri sentence**: Claude ko weather page kholne se **kis ne roka**: **aapke words** ya **setting**?

**What to notice:**
- **Brief** batata hai worker ko **kya karna chahiye**. **Permissions** tay karti hain wo **kya kar sakta hai**.
- **High stakes** (jaise **paisa**) mein **permissions** par bharosa karo, **words** par nahi.

## Task 4: Set a Goal and Improve in Rounds
**Goal:** **Dr. Gilsdorf method** try karna.

**Steps:**
1. Nayi conversation mein likho: *~150 words mein "AI Worker platform" kya hai, us dost ke liye jisne kabhi kaam ke liye AI use nahi kiya, sirf diye gaye text se.* Neeche **"What has changed"** section (The New Way of Working se) **paste** karo.
2. Draft aane par grade maango: **10 mein se**, teen areas: **accuracy, quality, beginner ke liye easy**, har ek ki **ek reason**.
3. **Goal set** karo: **har area mein 9.5**. **Accuracy** = har fact **source** mein mil sake. Draft improve karo, dobara grade karo, **9.5 tak** ya **3 rounds** tak. Har round ke baad **grades dikhao**, aur end mein **wo problems** batao jo **fix nahi** hui.
   - **3 rounds ki limit:** task **chhota** rakhti hai aur plan ki **usage** bachati hai.
4. **Optional (ChatGPT app ho to):** final draft aur **wahi source text** ChatGPT mein paste karo, aur **review** karwao (jo claim source se **support nahi** hota, **top 3 changes**, **grades**). Review wapas **Claude** mein paste karke draft **improve** karwao.
5. **Aakhri step aap khud:** final draft ki **har sentence** ko source text se **compare** karo. Kya **har fact** wahan hai?

**Check your work:**
- Aap **ek change** bata sakte ho jo Claude ne rounds mein kiya, aur **ek fact** jo aapne source se **check** kiya.

**What to notice:**
- Goal dene ke baad Claude ne rounds **khud** chalaye. Wo goal ek **"Done when"** sentence jaisa kaam karta hai.
- **Grades guide** hain, **proof nahi**. Draft **9.5** score karke bhi **galat fact** rakh sakta hai. Aakhri **check** aap ho.

## Task 5 (Optional): The Same Brief in ChatGPT
**Goal:** dekhna ke **ek achha brief dono apps** par chalta hai.

**Steps:**
1. **ChatGPT desktop app** mein **Work** switch **on** karo (message box ke upar). Switch na dikhe to apps **merge** ho chuki hain, bas **brief bhejo**.
2. **payment-policy-v3.md** attach karo aur Task 1 wala **same brief word for word** bhejo.
3. ChatGPT ka banaya **document** kholo.

**Check your work:**
- Wahi **"Done when"** lagao: har **numbered rule ek baar**, apne **number** ke saath, aur **who may send payments** ka note **bina number** ke. Dono checklists **side by side** compare karo.

**What to notice:**
- Brief **dobara likhna** nahi pada. **Dono vendors** ek hi salah dete hain: **outcome** aur **check karne ka tareeqa** batao, **steps** nahi.
- **Fair comparison** ke liye dono ko **same job, same files, same "Done when", same limits** do, aur result **khud check** karo. **Chapter 5** poore payment run ke saath ye karta hai.

## What You Practiced
| Task | Idea |
|---|---|
| **1** | **Four-part brief** se AI Worker **poori job** karta hai, aur aap usay **"Done when"** se check karte ho |
| **2** | **Khud check** karo, **trusted program** se, worker ke **account** par nahi |
| **3** | Brief ke **words** action **block nahi** kar sakte. **Permissions** kar sakti hain |
| **4** | **Goal set** karo, **rounds** mein improve karo, aur **final check** ek **person** ka |
| **5** | **Ek brief** dono apps par chalta hai |

## What's Next
- Pehle is section ka **Check yourself**, phir **Tour of the Apps** (har feature dono apps mein **side by side**). Isay abhi **skim** ya baad mein dekh sakte ho.

## One-Line Takeaway
> **Brief do, "Done when" se check karo, total khud verify karo, aur yaad rakho: rokne wali cheez permission hai, sentence nahi.**