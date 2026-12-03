# Data: Quick Revision Notes

## In Everyday Life
- Car ke **dashboard** par aapko sirf **kuch zaroori numbers** dikhte hain, jaise **speed**.
- **Business dashboard** bhi yahi karta hai: **chand important numbers** dikhata hai, aur har baar kholne par **latest numbers** dikhata hai.

## Naye Words (Data Words)
| Word | Matlab |
|---|---|
| **Dashboard** | Business ke baare mein **charts aur numbers ka ek page** |
| **Data warehouse** | Wo **bada store** jahan company apne **records** rakhti hai (sales, payments) |
| **Query** | Warehouse ko bheja gaya **exact sawal**. Batata hai **kya count karna hai** aur **kin dates** ke liye |

## What It Is
- **Claude Data** company data ke baare mein aapke **sawalon** ko **dashboards aur chhoti reports** mein badalta hai.
- Pehle iska naam **Claude Dashboards** tha.
- **Paid plan chahiye**: Pro, Max, Ultra, Team, Enterprise. **Free plan par nahi.**
- Numbers **do jagah** se aate hain:
  1. Claude se **connected data** (usually **company ka warehouse**, jaise **Snowflake, BigQuery, Databricks**, ya apps jaise **Salesforce**).
  2. Ek **file** jo aap **import** karo.
- **Enterprise plans** par Data **20 Nov 2026** ko **default on** hota hai, agar owner ne pehle se koi setting na chuni ho.

## Build One
1. **Data connect karo:** usually **company ka data warehouse**. Kabhi **IT team** ki madad chahiye hoti hai.
2. **Plain words mein sawal pucho:** Claude **desktop app** mein kisi bhi chat mein, ya **Artifacts tab** mein **Data tile** chuno.

**Company data nahi hai?** **Data tile** chuno aur **Import a file** karo. **Teen file types** chalte hain:
- **CSV**
- **Excel**
- **JSON** (ek text format jo programs data pass karne ke liye use karte hain)

**Misal (Brightline):**
> *Pichhle **6 mahine** ke **suppliers ko payments** ka dashboard banao: **har hafte ka total**, **10 sabse bade suppliers**, aur **kitne bills late** pay hue.*

## How to Trust a Number (Sabse Important Hissa)
- Claude **har chart ke liye ek query** likhta hai.
- **Har chart apni query dikhata hai, aur ye bhi ke data kab last update hua.**
- Query **galat cheez count** kare to **Claude ko kaho** ke badal de.
- **Query kahan dekhein:**
  - Dashboard par **number click** karo, ya
  - Dashboard ke **top right** mein **Sources** button kholo.
  - **Dotted underline** wale numbers **click** ho sakte hain.

**Query khud padhna zaroori nahi.** Claude se kaho: ***"Explain this query in plain words."*** Phir **3 cheezein** check karo:
| # | Sawal |
|---|---|
| 1 | **Kya count ho raha hai?** |
| 2 | **Kin dates ka?** |
| 3 | **Kya chhoda gaya hai?** |

> Misal: **"paid late"** ka koi matlab nahi jab tak query mein na dekho ke **"late" ki definition kya hai**.

### Reconcile (Number ko Match Karna)
- Chart **sahi dikhe** tab bhi **galat** ho sakta hai. Isliye number use karne se pehle **reconcile** karo: usay **kisi aise number se milao jis par aapko pehle se bharosa hai.**
- **Misal:** chart kehta hai Brightline ne ek hafte mein **$12,906.40** diye.
  1. **Source dhoondo:** Claude se pucho ye number **kin records** se aaya.
  2. **Doosre tareeqe se nikalo:** wo records **khud jod** lo, ya apni team ki **payment report** se compare karo.
  3. **Farq samjho:** number **alag** aaye to **pehle wajah dhoondo**, phir koi number use karo.

### Certified Queries (Beta)
- Company ki **data team** kuch queries ko **approved** mark kar sakti hai. Inhe **certified queries** kehte hain.
- Aise chart par chhota **badge** hota hai.
- Agar **koi bhi query badal de**, to wo **certification aur badge kho deti hai.**

## Share It: Kis Ka Data Kaun Dekhega?
- **Naya dashboard sirf aap dekh sakte ho.** **Share** click karne se pehle **do tareeqon mein se ek chuno:**

| | **Normal sharing** (default) | **Live sharing** (beta) |
|---|---|---|
| **Data kaun load karta hai** | **Har viewer ka apna connection** | **Aapka connection** |
| **Jis viewer ke paas access nahi** | Us hisse mein **error** dikhta hai | Usay **aapke results** dikhte hain |
| **Risk** | **Kam**: log wahi dekhte hain jo wo waise bhi dekh sakte the | **Doosre aapka data dekh lete hain**, lekin sirf **is dashboard ke charts** mein |

- **Live sharing** aapka **access udhaar** deta hai, isliye **har chart check karo** phir on karo.
- **Live sharing ki limits:**
  - Log sirf **is dashboard ki apni queries ke jawab** dekhte hain.
  - Queries sirf wo log badal sakte hain jo **dashboard edit** kar sakte hain.
- Phir bhi Anthropic kehta hai: **share karne se pehle dekho dashboard kya dikha raha hai.**

## In ChatGPT: Data Plugin
ChatGPT mein **milta julta tool** hai: **Data plugin**.

**Steps:**
1. **Set up:** **plugin directory** kholo, **Data** dhoondo, **install** karo, phir **zaroori data connect** karo. Office mein **company decide karti hai** ke aap khud kar sakte ho ya **IT** karega.
2. **Ask:** ChatGPT **desktop app** mein **Work** kholo, `@Data` likho aur sawal likho.
   > *@Data Compare sales this quarter with last quarter and explain the biggest changes.*
3. **Dashboard banao:** kaho ke jawab ko **dashboard** bana de. Phir **badal sakte, share kar sakte aur update** kar sakte ho.

- **Plans:** OpenAI ke help page par **plans ki list nahi**. **Paid Plus account** mein ye **plugin directory** mein mila.
- **Admin** install ki **policy** tay karta hai. Plugin agar kisi doosre plugin ki zaroorat ho to **install karne ko kehta hai** (agar workspace allow kare).
- Ye plugin **Codex** (ChatGPT ka **coding tool**) mein bhi chalta hai.

## Does It Stay Up to Date?
- **Haan, khud ba khud.**
- Claude dashboard ka data **tab update** karta hai jab **koi usay kholta hai** aur data ki **update ka waqt ho chuka ho.**
- **Schedule par update nahi** hota.
- Isliye **scheduled task ki zaroorat nahi.** **Scheduled task** unn kaamon ke liye hai jo **tay waqt par hone chahiyen**, chahe **koi kuch na khole.**

## Try It (File Se, Koi Bhi Plan Ke Qareeb)
**budget_actual_q3.csv** download karo (wahi file jo **Sheets** page par use hui).

1. **Import:** **Artifacts tab** > **Data** > **Import a file** > file chuno.
2. **Dashboard maango:**
   > *Is file se dashboard banao. **Har department ka budget aur actual**, **mahine ba mahine** dikhao, aur batao **teeno mahine milake kaunse departments budget se zyada** hain.*
3. **Headline par sawal uthao:** kaunsa department **sabse zyada over** hai? Uske **teeno mahine** dekho. Koi **galat** lagta hai?
4. **Correct karo:** likho: *"IT's actual for August is a typing mistake. It should be 12,360. Correct it and update the dashboard."*

### The Answers
| | **Pehle (galat)** | **Correction ke baad (sahi)** |
|---|---|---|
| **Over budget departments** | **4 of 8** (IT, Logistics, Warehouse, Sales) | **3 of 8** (**Logistics, Warehouse, Sales**) |
| **Q3 budget** | 666,000 | 666,000 |
| **Q3 actual** | **795,390** | **684,150** |
| **Variance** | +129,390 (**+19.4%**) | **+18,150 (+2.7%)** |

- **Wajah:** file mein **IT ka August actual = 123,600** tha, yaani **ek zero zyada**. Sahi **12,360** hai.
- **Sabak:** pehla dashboard **mukammal dikhta hai lekin galat hai.** Claude chat mein **ajeeb figure** bata bhi de, to bhi dashboard **galat totals** dikha sakta hai.
- **Free plan par:** file **chat mein attach** karo, **same numbers ka chart** maango, aur **steps 3 aur 4 wahin** karo.
- **Company data connected ho to:** Claude Data se ek aisa sawal pucho jiska **jawab aapko pehle se pata ho** (jaise **pichhle mahine ki total sales**). **Match karta hai?**

## Going Further: BigQuery Practice (Optional, Paid Plan)
**Isse baad ka koi section is par depend nahi karta.** Google account banana bhaari lage to **skip** karo.

### Kya Practice Hoga aur Kya Chahiye
- Company ke numbers usually **data warehouse** mein hote hain, aur Claude unhe **connector** se padhta hai.
- Google **BigQuery** (apna data warehouse) mein **free practice data** deta hai. Ek set hai **`thelook_ecommerce`**: ek **banawati online clothes shop** (orders, products, customers, website visits). **Asli company nahi**, isliye practice ke liye **safe**.
- Chahiye: **paid Claude plan** aur **Google account**. **Credit card nahi chahiye**: card ke baghair Google project ko free **sandbox** mein chalata hai.
- **Sandbox limit:** **1 TiB** processed query data **har mahine**, free.

| Word | Matlab |
|---|---|
| **Sandbox** | Google ka **free, limited practice space**, jahan **ghalti ka kharcha nahi**. (Claude ka "borrowed desk" sandbox **alag cheez** hai) |
| **Google Cloud project** | Google Cloud mein **naam wala space** jahan aapka kaam rehta hai. **Claude project nahi.** |
| **Project ID** | Wo **naam jo Google project ko deta hai**. Aap type karte ho taake Claude ko **pata ho kaunsa** |
| **API** | Ek **darwaza** jis se **ek program doosre ko use** kare. Yahan: Claude **BigQuery** use kare |

### Do Warnings (Zaroor Yaad Rakho)
1. **Aisa Google account use karo jis mein koi work data na ho.** Connect karne par Google connector ko **poore Google account** ka BigQuery access deta hai, sirf ek project ka nahi. Is liye **naya, khali project** banao.
2. **Agar kabhi Google Cloud ko payment card diya hai**, step 1 ke baad check karo. Google naya project us **billing account** se jod sakta hai, phir project **sandbox mein nahi** rehta.
   - **Fix:** `console.cloud.google.com/billing/projects` kholo. Agar project ki row mein **billing account ka naam** hai, to row ke end mein **teen dots** > **Disable billing**. Ye **sirf us project** ko badalta hai.

### Steps 1 se 3: Google ki Free Practice Space
1. **Project banao:** `console.cloud.google.com/projectcreate` kholo, sign in karo (Google pehle **terms** accept karwa sakta hai). **Naam** likho (jaise `claude-practice`). Naam ke neeche Google **project ID** dikhata hai (jaise `claude-practice-514912`). **Copy karlo**, step 5 mein chahiye. Baaki boxes chhodo, **Create** karo.
2. **BigQuery API on karo:** `console.cloud.google.com/apis/library/bigquery.googleapis.com` kholo. Top bar mein **aapka naya project** hona chahiye (warna naam click karke chuno). **Enable** click karo. Agar button **Manage** kehta hai, to **pehle se on** hai.
3. **Sandbox check karo:** `console.cloud.google.com/bigquery` kholo. **Tour boxes** band karo. Agar Google **billing ya free trial** set up karne ko kahe to wo bhi band karo. Billing ke baghair project **free sandbox** mein chalta hai aur top par **"Sandbox" label** dikhta hai.

### Steps 4 se 8: Dashboard Banao aur Number Check Karo
4. **BigQuery ko Claude se connect karo:** Claude desktop app mein **Customize > Connectors** (ya **Plugins**). **Google Cloud BigQuery** (**"Made by Google"**) dhoondo, **Connect** karo, **wahi Google account** chuno. Google poochega **"Claude for BigQuery"** ko **"view and manage your data in Google BigQuery"** ki ijazat do. **Continue** click karo.
5. **Dashboard maango:** naye chat mein (apna **project ID** daalke):
   > *Use my BigQuery project [your project ID] to query bigquery-public-data.thelook_ecommerce. Build a Data dashboard with four charts: **revenue by month, the top product categories, orders by status, and customers by country.***
   - Claude BigQuery tool use karne se pehle **pooch** sakta hai: **tool kya karta hai padho**, phir allow karo.
   - Dashboard khulne par wo bhi connector use karne ki ijazat maangta hai (ek tool jo **sirf read** karta hai: **"Execute sql readonly"**). **Continue** click karo.
6. **Ek query padho:** **Sources** kholo, **revenue chart ki query** click karo, **Query** kholo. Claude se **plain words** mein samjhwao. **3 sawal** (kya count, kin dates, kya chhoda) + **ek aur: kya "revenue" mein canceled ya returned orders shamil hain?**
7. **Ek number reconcile karo:** koi **poora mahina** chuno. Claude se kaho ke **naye sire se likhi query** se doosre tareeqe se nikale, aur **dashboard na badle.** Do numbers **match** karte hain? Nahi to **wajah dhoondo**, phir bharosa karo.
8. **Safai:** dashboard ko numbers load karne ke liye **connector chahiye**, isliye ye **sirf kaam khatam hone par** karo. Connector ke page par **Connected** ke saath **teen dots** > **Disconnect**.

### What You Should See
- **4 charts**, har ek ki **apni query Sources** mein.
- **Revenue chart** apne title ke neeche likhta hai ke wo **kya count** karta hai: **order items ki sale price**, **canceled aur returned orders ke baghair**.
- Dashboard ki headline mein **November 2026** tha, aur chart ke caption ne kaha ke **latest month adhoora (partial)** hai. Ye wo number hai jis par **repeat karne se pehle sawal uthana chahiye.**
- **October 2026** ke liye doosri query ne **wahi revenue** diya: **$387,757.70**.
- Claude ne ye bhi dikhaya ke **left-out (canceled/returned)** groups se lagbhag **$125,000** aur jud jaate.
- Aapke numbers **alag** honge, kyunke Google practice data **update** karta rehta hai.
- Steps 1 se 7 **17 Nov 2026** ko chalaye gaye. Google ki screens **badalti rehti hain**, label thoda alag ho sakta hai.

## Source Se Pakki Baatein
- **Plans:** Claude Data **Pro, Max, Ultra, Team, Enterprise** par hai.
- **Query** ek language mein likhi jati hai jise **SQL** kehte hain.
- Anthropic: Claude data **"jab koi kholta hai aur refresh ka waqt ho"** tab refresh karta hai, **"schedule par refresh nahi karta."**
- Anthropic ka page sirf **connected sources** ka zikr karta hai. App mein **17 Nov 2026** ko Data tile par **Import a file** (CSV, Excel, JSON) bhi tha, aur file se bane dashboard ki queries bhi **Sources** mein theen.
- **ChatGPT Data plugin:** **11 Nov 2026** ko check hua. Workspace **admin installation policy** set karta hai.
- **BigQuery connector** Claude ki directory mein **"Made by Google"** likha hai. Is ke tools **datasets aur tables list** karte hain aur **SQL queries chalate** hain. **Anthropic connector ke tools ko control nahi karta**, isliye **har tool allow karne se pehle padho.**
- Ek account mein sidebar ka naam **Plugins** tha (Connectors ki jagah), aur wahan search se connector mil gaya.
- **Google sandbox:** card ya billing account ke baghair BigQuery use kar sakte ho. Agar **billing account pehle se bana hai**, to bhi **free usage tier** mein **bina kharche** use kar sakte ho. Test mein billing wale account ka naya project **sandbox notice ke baghair** bana, aur **Disable billing** karne ke baad **Sandbox label** aa gaya.

## Quiz Answer
**Claude Data aapko number ki source check karne mein kaise madad karta hai?**
**A: Har chart apni query aur update ka waqt dikhata hai.**

## One-Line Takeaway
> **Dashboard jitna bhi mukammal dikhe, galat ho sakta hai: har chart ki query aur update time dekho (Sources se), "kya count, kin dates, kya chhoda" check karo, number ko kisi bharose ke number se reconcile karo, aur live sharing se pehle yaad rakho ke wo aapka access doosron ko udhaar deti hai.**

Agar chaho to main inhe **Whiteboard** page ke notes ke liye bhi isi style mein bana sakta hoon, bas link bhej do.