# Where Your Work Is Saved: Quick Revision Notes

## Main Idea
- Job khatam hone par **result kahan jata hai?** Kuch **build karne se pehle** isay samjho.
- Warna **doc na milna** ya **galat file format** AI ke bachaye hue **time zaya** kar deta hai.

## Words Used on This Page
| Word | Matlab |
|---|---|
| **File format** | File ki **kism**, jo naam ke end ke **letters** se pata chalti hai (**.docx** = Word, **.pptx** = PowerPoint) |
| **Markdown** | **Plain-text** file (**.md**). Formatting ke liye simple marks: **#** heading, **\*\*** bold. Kisi bhi **text editor** mein khulti hai |
| **CSV** | **Plain-text table** (**.csv**). Har row **ek line**, columns ke beech **commas**. **Excel, Google Sheets** aur kisi bhi text editor mein khulti hai |

## Three Places
| Kahan | Kya milta hai | **Link share** kar sakte ho? |
|---|---|---|
| **Aapka Claude account** (**artifact**) | **Live doc, deck ya sheet** jise aap edit karte rehte ho (desktop, web, phone par) | **Haan.** Pehle **private**, aap tay karte ho kaun dekhe |
| **Chat** (**file** ki shakal mein) | Ek **file** jise **click** karke **download** karte ho | **Nahi** |
| **Aapke computer ka folder** (**file**) | File **seedha folder** mein save | **Nahi** |

**Kab kya hota hai:**
- **Koi jagah na batao** (*"Write a doc on X"*) → **artifact**.
- **File type batao** (*"Write X as a Word file"*) → **chat** mein download file. **Update nahi** hoti.
- **Connected folder ka naam lo** (*"Save it in my Coursework folder"*) → folder mein file. **Desktop app open** honi chahiye. **Update nahi** hoti.

**Baad mein dhoondna:** artifacts **Artifacts tab** mein aur **us conversation** mein hote hain jisne banaye. Claude ki files **conversation ke saath** dikhti hain. Folder ki file **Finder (Mac)** ya **File Explorer (Windows)** mein dhoondo.

## How Claude Picks the Place
Claude **aapke words** ke mutabiq chalta hai (Nov 2026 ke ek session se):

1. **Folder ka naam** lo → **us folder mein file**. Folder **connected nahi** to Claude **pehle poochta** hai.
2. **File type** batao → **chat mein wo file** (jaise *"as a Word file"*).
3. Job **connected folder ki files** par ho → **unke baghal mein nayi file**. **Original badalna** ho to kaho **"in place"**.
4. **Kuch aur jo rakhoge ya share karoge** → **matching kind ka artifact** (doc, deck, sheet, design, dashboard, board).
5. **Ek baar padhne wala sawal** → **normal reply**. **Kuch save nahi** hota.

> **Zaroori:** **Folder connect karna sirf access deta hai.** Ye **jagah nahi badalta**. Folder ka **naam nahi liya** to kaam **phir bhi artifact** banega.

**Safety:**
- Claude **permanently delete** karne se pehle **poochta** hai (**computer use** ke ilawa).
- Us session mein Claude ne **nayi copies** banayi, **originals nahi badle** (jab tak kaha na jaye). Zaroori ho to **nayi copy** maango aur **backup** rakho.
- Ye **ek session ki instructions** se hai, **Anthropic ka wada nahi**, isliye jagah **batao** jab matter kare.

## How to Ask for What You Want
| Aap kya chahte ho | Aise kaho |
|---|---|
| **Document** jise edit aur share karo | *"Write a doc on X"* |
| **Word file** (submit/email ke liye) | *"Write X as a Word file"* |
| **Presentation file** | *"Make slides on X as a PowerPoint file"* |
| **Markdown file** | *"Save these notes as a .md file"* |
| **CSV file** | *"Save this table as a .csv file"* |
| Computer par **saved file** | *"Write X and save it as a .docx in my Coursework folder"* |
| **Live doc aur computer par copy** | *"Make a doc on X and also save a Word copy to my Coursework folder"* |
| **Maujooda files** par kaam | *"Summarize the PDFs in my Readings folder into one Word file in that folder"* |
| **Original ke baghal mein corrected copy** | *"Fix the typos in report.docx"* |
| **Original file edit** | *"Fix report.docx in place"* |
| **Sirf answer** | Sawal poochho. **Kuch save nahi** hota |

- **Har baar wahi jagah** chahiye to **conversation ke shuru mein ek baar** kaho: *"Save everything you make to my Coursework folder."*
- **Bar bar wale kaam** ke liye **project ki instructions** mein likho, taake har task follow kare.

## File Formats You Will Get
| Aap maangte ho | Aam taur par milta hai | Aur maang sakte ho |
|---|---|---|
| **Document** (report, memo, letter) | **.docx** (Word) | **PDF, .md** |
| **Notes** ya AI tool ki instructions | **.md** (Markdown) | **.docx, PDF** |
| **Presentation** | **.pptx** (PowerPoint) | **PDF** |
| **Spreadsheet** | **.xlsx** (Excel) | **.csv** |
| **Design** (poster, flyer) | **PDF** | **PNG** (image) |
| **Web page ya small tool** | **.html** | |

- Doosra format chahiye to **naam lo**: *"save it as a PDF in my Coursework folder."*

## Markdown and CSV: Plain Text You Can Track
- **Plain text** hain, **koi bhi app** kholta hai, aur Claude unhe aapke **connected folder** mein **seedha edit** kar sakta hai.
- Unka content phir bhi **Anthropic ke servers** par **process** hota hai.
- **GitHub** par **group work** ke liye **Word/Excel ki jagah** inhe maango.
- **Wajah:** **Word file** (report.docx) mein Git sirf **"Binary file changed"** dikhata hai, **kaunse words badle** ye nahi. **Markdown** (report.md) mein Git **har badli hui line** dikhata hai (**purana total 41,200 laal**, **naya 41,250 hara**) aur **kis ne badla**. Aap review karke **accept** ya **wapas** jaa sakte ho.
- **Tareeqa:** **Markdown** mein draft likho, tables **CSV** mein rakho, aur **doc, deck ya PDF end mein** banao.

## In a Web Browser or on a Phone
- **claude.ai** (browser) ya **phone app** mein Claude **wahi cloud desk** use karta hai, lekin **aapke computer par** kuch cheezein **nahi** kar sakta.
- **Artifacts aur downloadable files** milti hain.
- Lekin **browser mein shuru ki hui conversation** aapke **connected folders** ko **read ya write nahi** kar sakti, **desktop app khula ho tab bhi**.
- **Folder work** ke liye conversation **desktop app** mein shuru karo, ya **scheduled task** use karo.

| Aap kya karna chahte ho | **Desktop app** mein shuru, app **open** | **Browser/phone** mein shuru, desktop app **open** | **Koi bhi** conversation, desktop app **band** |
|---|---|---|---|
| **Artifacts aur downloads** | Haan | Haan | Haan (cloud kaam chalta rehta hai) |
| **Connected folders** | Haan | **Nahi** (desktop mein shuru karni hogi) | **Kaam app ka intezaar** karta hai |
| **Claude ka browser aur computer use** | Haan | Haan (desktop app ke zariye) | **App ka intezaar** karta hai |

- Browser mein **file maango** (*"as a Word file"*) aur chat se **download** karo.

## In ChatGPT
| **Claude mein** | **ChatGPT mein** |
|---|---|
| **Account mein artifact** | **Space** mein **page ya deck** (Space = ChatGPT ka **shared area**), un plans par jo **Docs page** mein hain |
| **Chat mein file** | **Chat mein file**. ChatGPT aapki **upload ki aur banayi files** **Library** mein bhi save karta hai (wahan se **dobara dhoondo aur download**). Agar aapke account mein **Space** ho to **Space, Library ki jagah** le leta hai |
| **Connected folder mein file** | **Aapke computer par file**. Desktop app mein job **local files** par kaam kar sakti hai, jab computer **online** ho |

- **Temporary chat** ki files **Library** mein save **nahi** hoti.
- **Space** mein create/edit **ChatGPT Pro, Business, Enterprise** ke saath (**11 Nov 2026** verified).

## Try It (Claude Desktop App Chahiye)
- **Steps 4 se 6** mein **connected folder** hai, jis ke liye **paid Claude plan** chahiye.

1. Claude se kaho: *"Write a one-page doc about my favorite book."* Doc aapke **account** mein banega.
2. **Artifacts tab** mein dhoondo aur kholo.
3. Doc ke **export option** se **Word file** download karo.
4. Computer par **Claude Practice** naam ka folder banao. Desktop app mein **Add folder** click karke use chuno.
5. Claude se kaho: *"Save a Word copy of that doc in my Claude Practice folder."*
6. **Finder/File Explorer** mein folder kholo aur file **check** karo.
7. Doc mein **ek sentence badlo**. Word file **dobara kholo**: wo **nahi badli**, kyunke wo **copy** hai.

- Step 5 na chale to chat mein **"the doc as a Word file"** maango, **download** karo, aur **khud folder mein move** karo.

## If Something Goes Wrong
| Problem | Kya check karo |
|---|---|
| **File ki jagah artifact** mila | Dobara maango aur **format ka naam** lo: *"as a Word file"* |
| Claude kehta hai **folder nahi dikh raha** | Folder **connected** hai? **Settings > Trusted folders** dekho. **Desktop app open** hai? |
| Claude **folder mein save nahi** kar sakta | Conversation **desktop app** mein shuru hui thi? **Browser** wali conversation folders mein **write nahi** kar sakti |
| Claude kehta hai folder **read-only** hai | Aapki **organization** ne shayad **read-only** kar diya. **Administrator** se poocho, ya **doosra folder** chuno |
| **Result nahi mil raha** | **Chat** (download), **Artifacts tab**, aur **connected folder** dekho. Claude se poocho **file ka naam** kya rakha |
| **Cowork** (tasks ka purana naam) ki files nahi milti | Folder abhi bhi hai: **Settings** mein **Storage folder** dekho |
| Job **beech mein ruk** gayi | Computer **awake** aur desktop app **open** hai? Jin steps ko aapka computer chahiye wo **intezaar** karte hain |

## Source Se Pakki Baatein
- **17 Nov 2026:** Anthropic kehta hai **Claude ki banayi files conversation ke saath** dikhti hain, aur **Trusted folders** Settings mein listed hain. **Cowork** ka folder **Storage folder** mein abhi bhi hai.
- **23 Nov 2026:** Claude by default **permanently delete** se pehle **poochta** hai, lekin ye protection **computer use** par lagu **nahi**.
- **Cloud session** aapke local folders tak tab pohanchta hai jab **session desktop par shuru hua ho** ya wo **scheduled task** ho.
- Jagah ka order aur usual formats **ek hi session** ki observation hai. Anthropic ye **publish nahi** karta aur ye **badal** sakta hai.

## Quiz Answer
**Jab aap na file type batao na folder, to report aam taur par aapke Claude account mein ek doc ki shakal mein jati hai.** (Option **A**)

## One-Line Takeaway
> **Claude aapke words dekh kar result ki jagah chunta hai, isliye jagah (aur format) khud batao: koi jagah nahi to artifact, file type to download, aur folder ka naam to wahan save.**