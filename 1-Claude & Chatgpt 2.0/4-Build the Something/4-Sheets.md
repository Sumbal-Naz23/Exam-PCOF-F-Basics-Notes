# Sheets: Quick Revision Notes

## In Everyday Life
- **Kaagaz ki shopping list** ek insaan ke liye theek hai.
- Jab **5 log ek budget share** karein, to unhe **ek table** chahiye jo sab ko **dikhe**, aur jis ke **totals khud add** hon.
- Wo table **spreadsheet** hai.

## Spreadsheet Words
| Word | Matlab |
|---|---|
| **Cell** | Table ka **ek box** |
| **Formula** | Cell ka wo **rule** jo kuch **calculate** karta hai (jaise **total**) |
| **Tab** | Spreadsheet ke andar **ek page**. Ek spreadsheet mein **kai tabs** ho sakte hain |
| **Dropdown** | Wo cell jahan aap **chhoti list** mein se chunte ho (jaise **pay, hold, ask**) |

## What It Is
- **Claude Sheets** Claude ke andar ek **spreadsheet** hai. **Aap, team aur Claude** sab **same cells** badal sakte ho.
- Ye **naya** hai aur **beta** mein hai, isliye abhi sirf **basic features** hain. **Paid plan** chahiye.

## Build One
- Claude desktop app mein kisi bhi chat mein **sheet maango**, ya **Artifacts tab** mein **Sheets tile** chuno.
- Agar numbers pehle se hain to Claude ko do: **paste** karo, ya **Excel/Google Sheets** ki **file** laao.

**Brightline misal** (sirf **pay aur ask**):
> *Attached file ke invoices se ek sheet banao, **har invoice ki ek row**. **Supplier, invoice aur amount** dikhao, aur **decision** (pay ya ask) ke liye **dropdown** add karo. **Total** add karo. **Doosra tab** banao jis mein **"pay" marked invoices ka total** ho.*
- Try karne ke liye **invoices.csv** download karke attach karo.

## Change It Safely
- Claude **tabs, formulas** (jo **tabs ke across** chalein), **dropdowns, checkboxes** aur **charts** add kar sakta hai.
- Aap kisi bhi cell mein **khud type** kar sakte ho, ya **kuch cells select** karke Claude se un ke baare mein **poochh** sakte ho.

**2 features jo kaam ko safe rakhte hain:**
1. **Har change dikhta hai:** Claude cell badalta hai to us cell ke **ird gird outline** aa jati hai.
2. **Wapas ja sakte ho:** **Version history** **purane versions** ki list deti hai, aur aap **restore** kar sakte ho.
   - **Ehtiyat:** purana version **restore** karne se uske **baad ki har change hat** jati hai, **aapki apni fix bhi**.

**Version history ki misal:**
- **Version 1** (aap): 15 invoices, ek row har ek.
- **Version 2** (Claude): totals aur dropdown add.
- **Version 3** (Claude): doosra tab add.
- **Version 4** (aap): supplier ka naam fix.
- **Version 2 restore** karo to **versions 3 aur 4 hat** jate hain (**aapki fix samet**).
- **Restore se pehle** wo achhi edits **note** kar lo jo rakhni hain.

## Share It and Save a Copy
- **Share** click karo.
- **Copy** save karne ke liye **Excel file (.xlsx)** ya **CSV** (simple table file) export karo.
- **Phone** par sirf **padh** sakte ho.

## What It Cannot Do Yet
- **Pivot tables** (rows ko **group** karne wali summary tables) **nahi**.
- **Macros** (chhote programs jo steps karte hain) aur **PDF export** **nahi**.
- **Doosre apps se live data** nahi padh sakta.
- **Bari spreadsheet** jo aap pehle se **Excel ya Google Sheets** mein rakhte ho, uske liye Anthropic **Claude for Excel** ya **Claude for Google Workspace** suggest karta hai (jo Claude ko un apps ke **andar** rakhte hain).
- Ek sheet mein **100,000 cells** tak.

## Check It Before You Share It
1. **Total par click** karo aur uska **formula padho**: kya wo **har row** add karta hai?
2. **Nayi row** add karo: kya **total badalta** hai? Jo formula **purani aakhri row par ruk** jaye wo **aam galti** hai.
3. **Jaan boojh kar galat amount** type karo (jaise **10 guna bada**). Total **bilkul utna hi** badhna chahiye. Na badle to formula **us row ko chhod** raha hai. Phir **sahi amount wapas** daalo.
4. **Ek row haath se** calculator par nikalo.
5. **Bharose ke number** se compare karo. Brightline mein sheet ka total **checking program** (wo program jo invoices **paise tak** add karta hai) se **match** hona chahiye. Try it mein **apna calculator total** use karo.

## In ChatGPT: Inside Excel and Google Sheets
- ChatGPT **apne andar spreadsheet nahi** rakhta. **ChatGPT for Excel and Google Sheets** aapki **apni spreadsheet** ke **side panel** mein ChatGPT kholta hai.
1. **Add karo:** **Excel** mein **Home > Add-ins** mein ChatGPT dhoondo. **Google Sheets** mein Google ke **add-on store** se install karo.
2. **Use karo:** usse spreadsheet **banane, badalne ya samjhane** ko kaho.
3. **Pehle company se poocho:** kaam par aapki **IT team** ko ise **on** karna pad sakta hai.
- Ye **har ChatGPT plan** par hai, **Free** samet.
- OpenAI ne kaha hai ChatGPT ko **apni Sheets** bhi milengi. Page check hone par wo abhi **"coming soon"** thi.

## Build It From a File on Your Computer
- Desktop app mein Claude aapke computer ka **folder padh** sakta hai (aap **allow** karo). **Paid plan** chahiye.
- Try karne ke liye **invoices.csv** ko **Invoices** naam ke folder mein rakho aur Claude ko wo folder **allow** karo:
  > *Read invoices.csv in my Invoices folder. Make a sheet from it, one row per invoice, with a total.*

> **Sheet ko ek copy samjho** (Slides ke deck ki tarah). Anthropic **nahi batata** ke sheet aapke computer ki file ko **watch** karti hai ya nahi, isliye maan lo **nahi**.

**3 steps (diagram):**
1. **Claude sheet banata hai:** file mein ek invoice **$100.00**, sheet ka total **$600.00**. Dono **match**.
2. **File badalti hai:** file ab **$110.00** kehti hai, lekin sheet mein **purana total $600.00** hi rehta hai (kuch **pass nahi** hota).
3. **Aap Claude se update karwate ho:** sheet ka total ab **$610.00**. Total **bilkul $10.00** barha.
- **Har update ke baad total dobara check** karo.

**ChatGPT mein:** **ChatGPT for Excel/Google Sheets** aapki **apni spreadsheet file** ke andar kaam karta hai, isliye wahan aap **file khud** badalte ho, **copy nahi**.

## Try It
**budget_actual_q3.csv** download karo: **8 Brightline departments** ne **July, August, September** mein kitna **plan** kiya (**budget**) aur kitna **kharch** kiya (**actual**).

1. **Sheet ki tarah kholo:** **Artifacts tab** mein **Sheets** chuno. Khali sheet mein neeche left **+** click karo, **Import CSV** chuno, aur file pick karo. (Khali sheet par **Import from Excel** aur **Import from Google Sheets** bhi milte hain.)
2. **Typing ki galti theek karo:** ek amount **10 guna bada** hai. Dhoondo aur sahi amount type karo.
3. **Summary maango** (chat mein):
   > *Ek tab **Q3 Summary** naam ka add karo. Har department ke liye **teen mahine ka budget, teen mahine ka actual**, aur **farq dollars aur percent** mein dikhao. **Aathon departments ke total** ki row add karo. Aise **formulas** use karo jo **imported tab** padhein.*
4. **Check karo:** **total par click** karke **formula padho**. Phir **Logistics row** calculator se nikalo.

### The Answers
- **Galti:** **IT ka August actual**: **123,600** hona chahiye **12,360**.
- Fix ke baad:

| | **Budget** | **Actual** | **Difference** |
|---|---|---|---|
| **Logistics** | 108,000 | 127,440 | **19,440 over (18.0%)** |
| **All eight departments** | 666,000 | 684,150 | **18,150 over (2.7%)** |

**Free plan par:** file chat mein attach karo aur **wahi summary ek doc mein table** ki shakal mein maango. Uske numbers **Claude ka apna arithmetic** hain, **formulas nahi**, isliye **dono rows calculator se check** karo.

## Source Se Pakki Baatein
- **11 Nov 2026:** ek sheet mein **100,000 cells** tak. Kuch **company plans** mein pehle **owner** ko Sheets **on** karna padta hai. **Existing files** ke liye Anthropic **Claude for Excel** aur **Claude for Google Workspace** batata hai.
- **16-17 Nov 2026:** app ke sheet ke neeche **+ menu** mein **Import from Excel, Import from Google Sheets, Import CSV, Blank sheet** the.
- **OpenAI:** ye tool **Business, Enterprise, Edu, K-12** users ke liye, aur **ChatGPT Free, Go, Pro, Plus** users ke liye bhi **globally** available hai. **Codex**, ChatGPT desktop app mein, same add-in se **Excel mein khuli workbook** par bhi kaam kar sakta hai.
- **OpenAI:** *"Sheets are coming soon."*

## Quiz Answer
**Claude sheet mein dekhne ke liye: har Claude edit ke ird gird outline aati hai.** (Option **A**)

## One-Line Takeaway
> **Claude Sheets mein har change outline se dikhta hai aur version history se wapas ja sakte ho (par restore baad ki sab changes hata deta hai), lekin sheet ek copy hai, isliye total hamesha formula padh kar aur bharose ke number se check karo.**