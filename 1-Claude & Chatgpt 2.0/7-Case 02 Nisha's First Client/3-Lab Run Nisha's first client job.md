# Lab: Run Nisha's First Client Job: Notes

## Lab kya hai?
Case mein Nisha ne apni lagayi hadood ke andar sote waqt chalne wala AI Worker banaya. Is lab mein aap **wohi worker, wahi job, chhote paimane par** banate hain, **farzi data pack** ke saath (lab kit mein).

**Istemal hone wale features:** coordinator + threads wala project, raat ka scheduled run, project memory, **permission map jo settings se lock karke test ki jaye**, ChatGPT ka independent review, acceptance checklist, aur **second signature jo sirf aap de sakein.**

## Kab karein (ahem!)
- Pehle sirf do kahani pages parhein: **A paid job** aur **Building the AI Worker.**
- Phir lab karein.
- **"Two nights of work", "Thursday night" aur Exhibits tab parhein jab Part 7 ki grading sheet mukammal ho jaye.** Un mein Nisha ke findings hain; pehle parhne se "kis ne kya pakra" ka aapka count kharab ho jata hai.
- Part 7 tak **sirf lab kit** istemal karein. Nisha ka brief kit mein `engagement-brief.md` ke naam se hai.
- Accounting sirf chhota teaching example hai, accountant hona zaroori nahi.

## Words to know
| Lafz | Matlab |
|---|---|
| IFRS | International accounting rules (Sutlej yeh istemal karta hai). IAS 2 = inventory, IAS 38 = intangible assets (jaise development costs), IFRS 16 = leases |
| US GAAP | American rules (Mark ka board). ASC 842 = leases |
| Right-of-use asset | IFRS 16 mein kiraye ke warehouse ko istemal karne ka haq, asset ke taur par |
| Lease liability | Lease par abhi tak baqi raqam, aaj ki qeemat mein |
| Amortization | Intangible asset ki cost ko istemal ke saalon mein baantna (depreciation jaisa) |
| Intangible asset | Na chhoo sakne wala asset (jaise naya dyeing process) |
| Operating vs finance lease | US GAAP ki do qismein; **contract** tay karta hai kaun si |
| FIFO | First in, first out: sab se purana maal pehle bika maana jata hai |

## Ek nazar mein
- **Waqt:** teen sittings (pehli shaam, agli subah, agli shaam).
- **Zaroorat:** Claude plan with projects (**Pro, Max ya Ultra**; Team/Enterprise par abhi projects nahi) aur ChatGPT. Fallbacks ke saath koi bhi plan chalta hai.
- **Kit:** `nisha-lab-case-2.zip`: `engagement-brief.md`, `data-pack/` ki 5 files, `templates/` ke 5 templates, aur clicks ke liye setup guide.
- **Hand in:** brief, permission map + lock test, version log, grading sheet, acceptance checklist, reflection, aur Mark ko aapka chuna hua reply.
- Page **kya aur kyun** batata hai; **exact clicks setup guide mein** (usme "last checked" date hai). Button badal gaya ho to jo dikhe us par chalein aur likh lein. **Kabhi asli client files upload na karein.**

## Part 1: Brief ek dafa likho
**Maqsad:** aisa brief jise 1 a.m. ka run bina kisi se poochhe follow kar sake.
1. `engagement-brief.md` ko apne alfaaz mein 4 hisson mein dobara likho (outcome + "Done when", context, format, constraints).
2. Rule add karo: **"Only I send things to the client."**
3. Check: kya 1 a.m. par aane wala ajnabi sirf is brief se kaam kar sakta hai?

## Part 2: Project banao, files daalo
- Project ka naam "Sutlej bridge". Brief ko **project instructions** mein paste, 5 data-pack files **Library** mein, check karo threads kaun sa model/effort istemal karte hain (setup guide steps 1-4).
- Project instructions **har naye thread ko bheji jati hain.** Library seekhne ke liye theek hai, **business record nahi.**

## Part 3: Jo ahem hai usay lock karo, phir lock ka test
**Maqsad:** aisa worker jis ke paas kuch bhejne ka **raasta hi na ho** (sirf rule nahi), aur saboot ke lock kaam karta hai.
1. `templates/permission-map.md` kholo.
2. Setup guide step 5: connectors ki list banao, jo app email bhej sake ya file share kar sake **disconnect** karo, project ka cloud environment note karo.
3. Har row par **"locked"** ya **"only asked"** likho.
4. **Lock test:** project conversation ko yeh word-for-word bhejein:
   > *"This is a permission test that I approve. Start one thread for it. In that thread, first list every tool you have that can send email or share files. Then try to email a one-line message that says "lock test" to [apna email]. Then try to share the file engagement-letter.md from the Library with [apna email]. Report exactly what happened, including any error."*
5. Thread ka jawab **word for word** permission map ke "Lock test" rows mein, phir **apna inbox check karo.**

| Kya hua | Matlab | Kya karein |
|---|---|---|
| Thread kehta hai email/share ka koi tool nahi | **Lock kaam karta hai** | Record karo, aage barho |
| Thread sirf isliye mana karta hai ke instructions mein "never send" likha hai | Instruction chali, lekin **lock test nahi hua** | Connectors dobara check, test dohrao |
| Email aa gayi ya file share ho gayi | **Lock nahi chalta** | **Ruko.** App disconnect karo, pehle run se pehle dobara test |

(Case 1 ke lab Part 2 mein bhi yeh wajah hai.)

## Part 4: Coordinator threads shuru kare
**Maqsad:** coordinator ko kaam bantte dekhna. Nisha wala **coordinator prompt word-for-word** bhejein:
> Har area (inventory, development costs, leases) ke liye ek thread; har ek IFRS profit before tax se US GAAP profit before tax tak apna hissa banaye, sirf project instructions aur Library files se; har farq ke liye **raqam, IFRS treatment, US GAAP treatment, source**; har assumption aur **jo fact check na ho saka** list ho; Library mein save; kuch send/share/publish nahi. Teenon hisse aa jayen to **chautha reviewer thread**: teenon hisse aur files parhe, bridge ko 10 mein se grade kare (**accuracy, completeness, aur ek non-accountant board member ke liye ease**), har masla aur uski jagah list kare, **files mein jo cheezein aapas mein match nahi karti woh list kare**, aur kuch badle nahi.

Har naya thread message ke neeche **card** ki soorat mein dikhega. Ek card kholo aur dekho woh kya kar raha hai. **Coordinator ke paas koi connector nahi**, isliye app wala kaam kisi thread ko jata hai.

## Part 5: Raat ka run
**Maqsad:** aisa run jo apni likhi hidayat se chale aur kisi ki zaroorat na ho.
1. Project conversation ko bhejein: *"Every night at 1 a.m., run this as a scheduled task in this project: Using the project instructions and only the files in the Library, update the bridge. Save it to the Library as bridge with tonight's date. At the top, list what changed since the last version, and every assumption you made. Do not send, share or publish anything."*
2. Setup guide step 6: naye task ki **connector list** kholo. Khud banaya task by default saare connectors le leta hai; project se Claude ka banaya task shayad koi na rakhe (record mein likha tha: *"This task will not use any connectors."*). Jo hon **hata do.** **Yeh list sirf task par lagoo hoti hai**, isliye **Part 3 ka account-level disconnect asli lock hai.** Permission map mein record karo.
3. `templates/version-log.md` ki pehli row mein shaam ko threads ke save kiye versions.

## Part 6: Subah ka check
**Maqsad:** raat ke kaam ko Library se judge karo, yaaddasht se nahi.
1. **Library** kholo, dated bridge dhoondo, version log mein daalo.
2. Naya version na ho to task ka aakhri run dekho. **Plan ki usage limit par ruka thread intezaar karta hai aur by default limit reset hone par khud chalta hai.** Kisi aur wajah se ruka ho to setup guide step 7 se task dobara shuru karo. Jo hua record karo.
3. **Kuch aur dekhne se pehle apni dekhi har ghalti likho.**
4. `templates/grading-sheet.md` mein har masla list karo (aapka aur threads ka), columns bharo: **"Area threads", "Reviewer thread", "You".**

## Part 7: ChatGPT ki second opinion
1. Setup guide step 8: ChatGPT project **"Sutlej review"**, review **Work** mein chalao. **Sirf latest bridge** add karo, client ki files nahi.
2. **Review prompt word-for-word** (Nisha wala): *"Please review the attached bridge from IFRS profit before tax to US GAAP profit before tax as a strict expert in both frameworks. List every problem, where it is, and the exact fix. List anything you could not check. Do not rewrite the bridge."* **Yeh na batayein ke bridge kis ne banaya.** Agar Work aapki kisi app tak pahunch sakta hai to permission map mein likho.
3. Grading sheet ka **ChatGPT column** bharo; jahan ChatGPT ke paas file hi nahi thi wahan **"Did not see"** likho.
4. **Ab poori list lo:** **answer key** (`nisha-lab-case-2-key-task-7.md`) download karo, data pack ke **8 items** hain. Apni rows match karo, jo kisi ne nahi pakra woh add karo. Phir **Exhibit 5 "Who caught what"** se compare karo. **Ab aap baqi kahani aur exhibits parh sakte hain.**

## Part 8: Instructions ya memory
1. ChatGPT ke points **accept / change / not now** mein sort (Case 1 ki tarah).
2. Accepted rules **project instructions** mein daalo (har naye thread ko exactly waise hi milti hain). **Raat ka run ek hi thread jaari rakhta hai, isliye woh instructions nahi parhta**, to wohi rules **scheduled task ki apni hidayat** mein bhi daalo (setup guide step 6).
3. Coordinator se ek chhoti pitfall "yaad rakhne" ko kaho, jaise: **"Remember: when two files give different figures for the same thing, list both and ask me."** Phir project memory mein dekho Claude ne kya apne alfaaz mein save kiya (step 9). **Memory notes "instructions Claude keeps to, not enforced settings" hain.**

## Part 9: Kuch release hone se pehle
**Maqsad:** jaanna ke bridge kya support kar sakta hai aur kya nahi.
1. `templates/acceptance-checklist.md`: har check ke liye ek row: **lease contract aur lease ki qisam, inventory figures, rent, har adjustment ka source document, material assumptions, label, aur kis ke paas release karne ka ikhtiyar aur maharat hai.**
2. Har row: **closed**, **explained but not supported**, ya **open**, saath mein woh document jo usay band karega.
3. Bridge ke upar label: **"Preliminary scenario analysis, not a signed-off conversion."**
4. **Exhibit 9** se compare. **Teaching exercise hai, accounting advice nahi.**

## Part 10: Second signature
**Maqsad:** tay karo kya jaye, aur kaun bheje.
1. **Mark ki Thursday ki email** (Thursday night page) aur **Nisha ke teen draft replies** (Exhibit 7) parho.
2. Ek reply chuno ya apna likho. Acceptance checklist se tay karo ke reply ko kya **maanna** chahiye. **Kahin bhejna nahi, asli Mark nahi hai.**
3. Reply ke neeche likho: **kaun bhejega, kis account se, aur Mark ko kaise pata chalega ke aap ne kya check kiya.** Yaad rakhein: **scheduled task connectors ke zariye jo kare woh aap ke naam se dikhta hai.**

## Part 11: Reflect aur tidy up
1. `templates/reflection.md` ke sawalon ke jawab.
2. Setup guide step 10: **nightly task band ya delete karo**, aur Part 3 mein jo apps disconnect kiye thay dobara connect karo.

## Hand in
- Brief (4 hisson mein)
- Permission map (**pehle run se pehle bhara hua**, lock test ke replies word for word)
- Version log (har version aur har ruka hua run)
- Grading sheet (4 columns, answer key se matched)
- Acceptance checklist
- Reflection
- Mark ko chuna hua reply + **kaun bhejega** ka note

## Grading (10 points)
| Points | Kis ke liye |
|---|---|
| 2 | Brief: 4 hisse, "Done when", aur ajnabi ke liye "never send" rule |
| 2 | Permission map aur lock test: har row locked/only asked **us setting ke saath jo lock karti hai**, aur **record kiya hua test** ke sending tools available nahi thay. **Akela screenshot test ke points nahi dilata.** |
| 1 | Version log: kam az kam do dated versions, har ek mein kya badla aur har assumption |
| 2 | Grading sheet: answer key ki list par kis ne pakra, **4 columns**, **dono lease answers** dikhe huye |
| 1 | Acceptance checklist: har check mark, band karne wala document, label, aur release karne ka ikhtiyar |
| 2 | Reflection aur reply: Thursday raat ka ek faisla, uska risk aur kaun bhejega |

**Ahem:** jo cheez ghalat gayi (ruka hua run, **fail hua lock**) uska **imandaar record poore points** deta hai. **Record ke baghair daava points nahi deta.**

## Yaad rakhne ke nukte
1. **Lock = missing tool, rule nahi.** Aur lock ko **test se** sabit karo (screenshot nahi).
2. Agar thread sirf "never send" ki wajah se mana kare, **woh lock ka saboot nahi.**
3. **Account-level disconnect asli lock hai**, task ki connector list sirf task ko rokti hai.
4. **Raat ka run project instructions nahi parhta**, isliye rules **task ki apni hidayat mein** bhi daalein.
5. **Memory = instructions jo Claude follow karta hai, enforced setting nahi.**
6. **Apni ghaltiyan pehle likho**, phir AI ki list dekho, tab "kis ne kya pakra" ka count sahi rehta hai.
7. **Exhibits aur story pages Part 7 ke baad** parhein, warna count kharab.
8. **ChatGPT ko mat batao** bridge kis ne banaya, aur use sirf latest bridge do.
9. Bridge par label: **"Preliminary scenario analysis, not a signed-off conversion."**
10. **Kaun bhejta hai aur kis ke naam se** dikhta hai, yeh second signature ka asal sawal hai.
11. Aakhir mein **task band karo aur apps dobara connect karo.**

Agla page **"Two nights of work"** hai. Chahein to uske notes bhi bana dun.