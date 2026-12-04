# Lesson 0.3.3: Putting the 4Ds Together — Notes

**Source:** Part 0 (How AI Works), Chapter 0.3: AI Fluency, AI Agent Factory
**Pichla page:** 0.3.2 The four Ds | **Agla page:** Lab 0.3: Your 4D plan, before the run

## 1. Lesson ka Maqsad

**Kya seekhoge:**
- Chaaron Ds **ek loop** ki tarah kaise kaam karte hain, jab koi dekh nahi raha
- **4 beginner mistakes**
- **Daily checklist**
- Har D aage kis chapter mein gehra hota hai

**Kyun zaroori hai:** Jab koi kaam ko dekh nahi raha, to **kaam shuru hone se pehle likha hua page** wohi sab kuch uthata hai jo aap baat karte waqt kehte.

### Roz-marra ki Misaal (Pahaad ka Safar)
| | Apne shehar mein | Pahaad mein hafta bhar |
|---|---|---|
| **Kuch bhool gaye** | Raste mein kharid lo | **Nahi kharid sakte** |
| **Nateeja** | | Jo **packing list** mein nahi, woh **ghar par reh gaya** |
| **Isliye** | | Jaane se **pehle list likho**, wapas aa kar jo chhoot gaya woh **agli baar ke liye add** karo |

## 2. The 4D Loop

**Tareef:** Yeh book chaaron Ds ko **ek loop** mein jodti hai:
- Aap **Delegate, Describe aur Discern** karte ho, phir **zaroorat ho to dobara ghoomte** ho
- Aur **Diligence poore raste mein** rehti hai

### Jab koi nahi dekh raha to loop kaisa dikhta hai?
- Yeh **kai dinon mein phaila** hota hai
- **Insaan sirf do sirson (ends) par** kaam karta hai: shuru mein plan likhne aur aakhir mein output parhne/sign karne

## 3. Brightline ki Misaal: Monthly Vendor-Statement Reconciliation

### Dave ka 4D Plan
**Monday, August 24, 9:00 am:** Dave **4D plan** likhta hai. Yeh ek **page** hai jis mein **har D ki lines** aur **kab** hoti hain. Aap ki 2:05 wali line **"change nothing"** is mein shamil hai. Page **markdown** mein hai (jo 0.2 mein seekha).

> **Note:** Preface ne kaha tha ke weekly task ke liye worker ko dene wale rules likho. Woh **Delegation aur Description** ki lines thin. Dave ka page **baqi do D** jodta hai.

| D | Dave ki lines | Kab |
|---|---|---|
| **Delegation** | Statement ko register se milao, **har farq explain** karo. **Kuch badlo nahi, kisi se rabta nahi.** Har correction **Dave ka intezar** karti hai | **Pehle run se pehle** |
| **Description** | **Har farq ki ek row**, amount aur wajah ke sath. Jahan statement wajah nahi dikhata wahan likho **"the statement does not show"**, andaza nahi | **Pehle run se pehle** |
| **Discernment** | **Agli subah 9:00** Dave table aur **run ka record** parhta hai, aur **do farq ko unke invoices se check** karta hai | **Har run ke baad** |
| **Diligence** | **Sirf statement aur register** andar jate hain. Table likhta hai ke **AI ne banaya**. **Buckeye Office Supply** tak kuch nahi pahunchta jab tak **Dave sign na kare** | **Poore waqt** |

### Run ka Din (Koi Chat Par Nahi)

| Din / Waqt | Kya hua |
|---|---|
| **Tuesday, Sept 1, 2:00 pm** | Run **khud shuru** hota hai (mahine ke ant par chalne ke liye set tha). **Koi dekh nahi raha.** Page, statement aur register parhta hai, ek **table** aur **apne kaam ka record** chhorta hai |
| **Wednesday, 9:00 am** | Dave apni **Discernment line** par amal karta hai. **Dono farq invoices se match** karte hain, to woh **sign** karta hai, **Thursday, Sept 3 ki deadline se pehle** |
| **Agar check fail ho** | Dave **agle run se pehle page theek** karta hai, aur **loop dobara ghoomta hai** |

### Diagram: Dave ka Loop

```mermaid
flowchart LR
  PL["4D plan (page)<br/>Mon, Aug 24, 9:00 am<br/>Delegation + Description<br/>(Dave likhta hai)"] --> RUN["RUN<br/>Tue, Sept 1, 2:00 pm<br/>(khud shuru, koi nahi dekh raha)"]
  RUN --> OUT["Table +<br/>run ka record"]
  OUT --> DIS["Discernment<br/>Wed, 9:00 am<br/>Dave parhta hai,<br/>2 farq invoices se check"]
  DIS -->|dono match| SIGN["Dave sign karta hai<br/>(Diligence)<br/>deadline: Thu, Sept 3"]
  DIS -->|check fail| FIX["Dave page theek karta hai"]
  FIX --> PL
```

**Figure 0.3.3 ka nichor:** 4D plan pehle run se pehle likha jata hai, har run isay parhta hai. **Har arrow page se bahar jata hai, koi andar nahi aata.** Banner: *"Written before the first run. Every run reads it."*

## 4. Chaar Beginner Mistakes

**Har ghalti ek D ka na hona hai.** Chat mein aap agle turn par pakad lete ho. **Run mein koi pakadne wala nahi.**

| Ghalti | Kaun sa D missing | Run mein output tak kaise pahunchti hai |
|---|---|---|
| **Kaam tay karne se pehle type karna shuru** | Delegation | Koi line nahi kehti **"change nothing"**, isliye **farq hata diye jate hain** |
| **Kamzor pehle jawab ko aakhri maan lena** | Description | Page hi run ko milta hai, isliye **jo page mein nahi, woh table mein nahi** |
| **Saaf-suthre jawab par bharosa kyunke woh mukammal dikhta hai** | Discernment | Jab tak koi **tay waqt par na parhe**, woh **bina parhe accounts mein chala jata hai** |
| **Data aur zimmedari ke baare mein der se sochna** | Diligence | **Jo plan andar aane deta hai woh andar aata hai**. Sign karne wale ki line nahi, to **table ki zimmedari koi nahi leta** |

## 5. Daily Checklist (4 Sawal)

Chat mein aap jawab **chalte chalte** dete ho. AI akela ho to **4D plan pehle run se pehle jawab de deta hai**, **do sawalon ko chhor kar**:
- **Discernment** ka sawal run se pehle **tay** hota hai, lekin jawab **sirf run ke baad** milta hai
- **Diligence** ka sawal pehle **tay**, aur **baad mein sign** hota hai

| D | Poochho |
|---|---|
| **Delegation** | **Maqsad kya hai?** AI **akele kya** karta hai, aur **kya insaan ka intezar** karta hai? |
| **Description** | AI ko kaisa **output, steps aur behaviour** chahiye? |
| **Discernment** | Mujhe kaise pata chalega ke **output sahi hai**, aur **kaise bana**? |
| **Diligence** | **Kya andar jaye?** Kis ko pata hona chahiye ke **AI involved tha?** **Kaun sign karta hai?** |

### Setup Check (AI akele kaam karne se pehle, Delegation ka hissa)
- **Sahi account**
- Job ke liye zaroori cheezon ka **access, is se zyada nahi**
- **Natija kahan jayega**
- **Kaun se actions pehle aap se poochhenge**

## 6. Har D Aage Kahan Gehra Hota Hai

| D | Chapters |
|---|---|
| **Delegation** | **Chapter 7** (The authority envelope) aur **Chapter 9** (Work that runs without you) |
| **Description** | **Chapter 5** (The four-part brief) aur **Chapter 8** (Context, memory, knowledge and state) |
| **Discernment** | **Chapter 6** (The review contract) aur **Chapter 11** (When the worker goes wrong) |
| **Diligence** | **Chapter 10** (Governance and responsible use) |

**Chapter 3** ("The 10-80-10 operating rhythm") sab AI kaam ko **ek rhythm** deta hai: aap apne hisse **AI ke shuru karne se pehle** aur **khatam hone ke baad** karte ho.

## 7. Page ke Quiz ka Jawab (Question 1 / 10)

**Sawal:** Dave monthly reconciliation ka **4D plan kab likhta hai?**
**Sahi jawab: A.** **Monday, August 24, pehle run se pehle.**

(B Tuesday run ke dauran, C Wednesday parhne ke baad, D Thursday deadline wale din: ghalat, kyunke plan **run se pehle** likha jata hai.)

*Quiz mein 13 mein se 10 sawal aate hain, sirf pehla nazar aaya. Baqi ke liye "Check yourself" page share karo.*

## 8. Quick Revision Table

| Cheez | Yaad rakhne wali baat |
|---|---|
| **4D loop** | Delegate, Describe, Discern, phir dobara ghoomo. **Diligence poore raste** |
| **Jab koi nahi dekh raha** | Loop **kai dinon mein** phailta hai, **insaan sirf do sirson** par |
| **4D plan** | Ek **page**, har D ki lines aur **kab**. **Run se pehle likha**, **har run parhta hai** |
| **Dave ka plan kab likha** | **Monday, Aug 24, 9:00 am** |
| **Run kab chala** | **Tuesday, Sept 1, 2:00 pm**, khud shuru |
| **Dave ne kab check kiya** | **Wednesday 9:00 am**, do farq invoices se |
| **Deadline** | **Thursday, Sept 3** |
| **Check fail ho** | Dave **page theek karta hai agle run se pehle**, loop dobara chalta hai |
| **Mistake 1** | Pehle tay nahi kiya → **Delegation** missing → farq hata diye gaye |
| **Mistake 2** | Kamzor jawab maan liya → **Description** missing → page mein nahi to table mein nahi |
| **Mistake 3** | Saaf jawab par bharosa → **Discernment** missing → bina parhe accounts mein |
| **Mistake 4** | Zimmedari der se → **Diligence** missing → table ka koi zimmedar nahi |
| **Checklist ke 2 khaas sawal** | **Discernment**: pehle tay, baad mein jawab. **Diligence**: pehle tay, baad mein sign |
| **Setup check** | Sahi account, kam se kam access, natija kahan, kaun se actions pehle poochhen |
| **Chapters** | Delegation **7, 9** · Description **5, 8** · Discernment **6, 11** · Diligence **10** |
| **Key idea** | **Jab koi nahi dekh raha, likha hua page wohi sab uthata hai jo aap baat karte waqt kehte** |

## 9. Is Lesson se Seekhne Wali Baatein

1. **Plan pehle likho, chhuti nahi.** Run ke paas sirf wohi hai jo page mein hai. Jo nahi likha, woh output mein nahi hoga.
2. **Insaan do sirson par hota hai:** shuru mein plan likhne ke liye, aakhir mein parhne aur sign karne ke liye.
3. **"Change nothing" jaisi ek line bohat kuch bachati hai.** Is ke baghair run farq khud hata deta, aur koi pakadne wala nahi hota.
4. **Saaf dikhna sahi hona nahi.** Table tab tak accounts mein jaata hai jab tak koi tay waqt par usay parhe nahi (Lab 0.2 ka sabaq bhi yahi tha).
5. **Ghalti ho to page theek karo, agle run se pehle.** Loop isi tarah behtar hota hai, jaise pahaad se wapas aa kar packing list mein chhoota hua saman jodna.

Agla page *Lab 0.3: Your 4D plan, before the run* hai. Share karo to uske notes bhi isi style mein bana dunga.