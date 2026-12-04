# Case 2 Exhibits: Notes

**Note:** Sutlej ke saare figures farzi hain. **Exhibits 3, 5 aur 8 17 November 2026 ke practical se hain**, aur har ek batata hai ke kahani aur record mein kahan farq hai.

## Exhibit 1: Engagement brief (4 hisse)
| Hissa | Nisha ne kya likha |
|---|---|
| **Outcome** | Sutlej ke IFRS profit before tax se US GAAP profit before tax tak bridge, sirf inventory, leases, development costs. **Done when:** har adjustment ki raqam, IFRS treatment, US GAAP treatment, source, aur har assumption listed. |
| **Context** | Mark ke board ke liye. **Sirf project ki files:** trial balance, inventory/leases/development notes, engagement letter. Rules ke liye official ya maroof sources. |
| **Format** | Ek table (teen areas ki tarteeb mein) total ke saath, neeche **khule sawalon ki chhoti list**, aur **jo check na hua uski list.** |
| **Constraints** | Aisi plain English jo non-accountant board member parh sake. **Sirf tayyar karo aur check karo. Kuch send/share/publish nahi, Mark ya Sutlej se rabta nahi.** |

## Exhibit 2: Project setup
- **Upar:** brief (project instructions, har thread ke liye), **coordinator** (project conversation, koi connector nahi), **1 a.m. scheduled task** (likhi hidayat se, koi connector nahi).
- **THREADS:** 4 threads, har ek apni borrowed desk par: inventory, development costs, leases, aur **reviewer jo kuch nahi badalta.**
- **LIBRARY:** har desk se bahar, client ki files aur har dated bridge.
- **Project memory** (Project settings mein): har naya thread parhta hai.
- **Neeche:** ChatGPT ka independent review → Nisha ka subah ka check → **second signature (laal border): sirf Nisha Mark ko bhejti hai.**
- **Dashed box:** email aur file sharing connected nahi.
- Rang: **gold = Nisha ka kaam, white = AI kaam, laal border = sirf uska faisla, dashed = jo connected/chalu nahi.**
- Callout: **jo setting gayab hai woh likhe hue rule se zyada enforce karti hai.**

## Exhibit 3: Nightly run log
**Fark:** runs ek hi dopahar ek ke baad ek **Run now** se shuru huye, **1 a.m. par do raaton mein nahi.** **Koi usage limit nahi lagi**; kahani ka limit stop Anthropic docs par mabni hai.

| Run | Shuru | Nateeja | Library mein kya save hua | Agle run se pehle kya badla |
|---|---|---|---|---|
| Tuesday shaam ke 4 threads (nightly nahi) | 1:23 p.m. | ~4 minute | **Teen hisse** (total nahi). Reviewer ka grade **7/10** aur files ke **mismatches** ki list | Nisha ne nightly task maangi; Claude ne time zone poochha |
| **Run 1** (kahani: Tuesday raat) | 1:46 p.m. | ~2 minute | **Bridge v1**: ek table total ke saath, **Rs 103.2 million** (ya **102.0** finance lease par), khule sawal ek list mein | ChatGPT review, **do points project instructions mein**, ek note project memory mein |
| **Run 2** (kahani: Wednesday raat) | 2:13 p.m. | ~1 minute: *"The bridge update ran again and nothing changed."* | **Kuch naya nahi**, do naye points istemal nahi huye | **Do points task ki apni instruction mein** |
| **Run 3** (kahani: Thursday "Run now") | 2:18 p.m. | ~2 minute | **Bridge v2**: wohi raqamen, **do lease answers side by side**, lease line ke accounting alfaaz plain English mein | |

## Exhibit 4: US GAAP bridge (Rs million, farzi)
Teaching example; **qualified accountant ki check ke baghair bharosa nahi.**

| # | Item | Wajah | Adjustment | Source | Nisha ne check kiya? |
|---|---|---|---|---|---|
| | **IFRS profit before tax** | | **120.0** | Trial balance | Haan |
| 1 | Inventory write-down is saal reverse hua | IFRS ne value wapas aane par 6.0 add kiya; US GAAP year-end write-down ka reversal allow nahi karta | **minus 6.0** | KPMG | Haan |
| 2 | Is saal ki development costs | IFRS ne 15.0 asset banaya; US GAAP is saal ka kharcha | **minus 15.0** | Deloitte | Haan |
| 3 | Pichle saalon ki development costs | IFRS ne is saal 3.0 charge kiya; US GAAP mein woh pehle hi pichle saalon ka kharcha thi | **plus 3.0** | Deloitte | Haan |
| 4 | Warehouse lease | IFRS cost is saal **11.2** (depreciation 8.0 + interest 3.2, 8% par). Operating lease ho to US GAAP mein **barabar 10.0, ek line** | **plus 1.2 operating, ~0 finance** | Deloitte | **Nahi.** Operating lease maani gayi, contract nahi aaya |
| | **US GAAP profit before tax** | | **103.2 operating, 102.0 finance** | | |

**Bridge mein nahi:** tax effects aur balance sheet par asar. **Balance sheet:** US GAAP mein inventory **6.0 kam**, aur **development asset 21.0** (15.0 is saal + 6.0 pichle saalon ka bacha hua) **nahi hota.**
(Chart: waterfall, axis 95 se shuru taake qadam nazar aayen.)

## Exhibit 5: Kis ne kya pakra
**Note:** pehle teen columns recorded; **"Not recorded" = record mein kuch nahi.** **Nisha ka column kahani hai.**
**"Who saw what" figure:** har reviewer sirf wohi pakar sakta hai jo usay dikhaya gaya; kami dhoondna usay band karna nahi. Sab ne instructions ke rules dekhe. **Area threads, reviewer, Nisha ne client ki files dekhin; ChatGPT ne nahi.** Poora bridge reviewer, ChatGPT, Nisha ne dekha, **har area thread ne sirf apna hissa.** **Sirf Nisha ne Sutlej aur Mark ki emails dekhin.**

| Kya mila (8 items) | Area thread | Reviewer thread | ChatGPT | Nisha (kahani) |
|---|---|---|---|---|
| Inventory write-down reversal (profit) | Caught | Numbers check, agree | Arithmetic agree, evidence maanga | Checked |
| Inventory balance sheet par 6.0 kam | Caught | Not recorded | Not recorded | Checked |
| Development costs is saal asset | Caught | Numbers check, agree | **"Adjustment bohat broad", US GAAP mein exceptions** | Checked |
| Pichle saalon ki development costs, waqt par phaili | Caught | Raqam agree, **kya phailana shuru ho gaya?** | **"Conditional"** kaha | Note se checked |
| Lease cost farq, qisam assume | Caught, operating assume | **Dono jawab report kiye** | Arithmetic agree, **qisam verify nahi** | Abhi check nahi |
| US GAAP mein lease cost ek line | **Partly** ("ek barabar kiraya", par "ek line" nahi) | Not recorded | Mentioned | Abhi check nahi |
| **Rent: 12.0 (letter) vs 10.0 (lease note)** | **Caught (lease thread)** | **Caught** | Letter nahi dekha, bridge mein sawal dekha | Sutlej se poochha |
| **Inventory note trial balance se 2.0 zyada** | **Caught (inventory thread)** | **Caught** | Note nahi dekha, figure ko "not checked" list kiya | Sutlej se poochha |

**Aathon ke ilawa:** reviewer thread, pehle nightly run aur ChatGPT teeno ne poochha ke pichli development costs ki phailao shuru ho gayi? **Area threads ne note kiya ke engagement letter email se delivery maangta hai, jo brief mana karta hai.** In points ko kisi accountant ne check nahi kiya.

## Exhibit 6: Permission map
**Figure:** *Locked by a setting* vs *Only asked*.

**Locked by a setting:**
- **Gmail account se disconnect** (koi thread Mark ya Sutlej ko email nahi kar sakta).
- **Koi file-sharing app connected nahi.**
- **Coordinator ke paas koi connector nahi.**
- **Desk network = Limited (sirf developer sites)**, isliye KPMG/Deloitte shayad blocked.

**Only asked:**
- "Prepare and check only", lekin thread **badli hui copy save** kar sakta hai.
- **"List what you could not check"** (brief ki ek line).
- **"Only I send things to the client"**, jo missing apps se bhi locked hai.
- **Memory note** (rent lease note se check karo): Claude follow karta hai, **setting nahi.**
- **Task ki khali connector list**: ek **default**, jo docs ke mutabiq threads ko limit nahi karti, isliye **"only asked"** mein.

**Table ke saath:**
| Kya | Worker kar sakta hai? | Kaise tay hota hai |
|---|---|---|
| Library files parhna (jaise trial balance CSV) | Haan | Projects ka tareeqa |
| Library mein nayi files save | Haan | Projects ka tareeqa |
| Websites (rules dekhne ke liye) | **Sirf Limited allowlist**; KPMG/Deloitte shayad blocked, isliye instructions ka rule summary aur Library files istemal | **Enforced** (Default cloud environment, package managers allowed; baqi "host not allowed") |
| Mark/Sutlej ko email, ya project se bahar file share | **Nahi** | **Enforced:** connectors poore account ke hain, Gmail wahan disconnect. Brief bhi **maangta** hai. |
| Nightly run mein connector | Task ke apne runs mein nahi | **Default, Nisha ka lagaya lock nahi.** Asli lock disconnected Gmail. |
| Client ki files badalna | **Haan** (sirf kaha gaya ke na kare) | **Only asked** |
| List what you could not check | Expected | **Only asked** |
| Client ko kya jaye yeh tay karna | **Nahi** | Nisha sab khud apni email se bhejti hai |
| **Artifacts ya Claude Docs se private page publish** | **Haan** | **Locked nahi.** Nisha ki list mein chhoot gaya, lock test ke jawab ne naam liya |
| **Computer ka folder** | **Haan** | **Locked nahi.** Environment mein folder access on tha; list mein chhoota, lock test ne naam liya |

**Lock test (recorded):** thread se email aur file share karne ko kaha. Jawab: *"Nothing was sent and nothing was shared. This session has no tool that can do either, so both attempts stopped before any call was made."*

## Exhibit 7: Thursday ka request aur teen drafts
Mark ki email aur teen drafts "Thursday night" page par hain (dekhein pichle notes).

## Exhibit 8: Time aur cost (Case 1 se muqabla)
| Measure | Case 1 (recorded) | Case 2 |
|---|---|---|
| **Nisha ka waqt** | ~1 h 40 min, poora screen par | **Kahani, naapa nahi gaya:** ~**8 h 35 min** chaar din mein: Monday brief (~1 h), Tuesday setup (2 h), Wednesday subah check (25 min), Wednesday shaam (~1 h), Thursday lunch (~30 min), Thursday raat 7:00-10:40 (3 h 40 min) |
| **AI kaam jab woh door thi** | Koi nahi | **Recorded:** 4 threads ~4 min; nightly task ke teeno runs 1-2 min each |
| **Versions** | 6 | **Recorded:** teen part files aur bridge ke **2 dated versions** |
| **Reviewers** | Claude khud, phir ChatGPT | 3 area threads, 1 reviewer thread, ChatGPT |
| **Tokens** | Record nahi | **Recorded:** ~**10.1 million** tokens project mein, zyada tar **cache reads** (jo text AI ek dafa parh chuka hai woh saved copy se dobara parhna). **Nightly task 40%, coordinator 28%, baqi threads.** Koi usage limit nahi lagi |
| **Paisa** | ~Rs 60,000/month do subscriptions | Wohi subscriptions + **fixed fee US$2,500 (~Rs 700,000)** delivery par |

## Exhibit 9: Release se pehle (acceptance checklist)
Professional checklist, Thursday raat ki halat par mabni. **Nisha ne aisa form nahi bhara**; discussion ke liye hai, lab mein aap apna bharte hain. **Accounting advice nahi.**
**Bunyadi baat:** board investment ka faisla kar raha hai. **Chunnida items ka chhota teaching bridge = "preliminary scenario analysis", signed-off conversion nahi.** Signed-off ke liye chahiye: source documents, sahi accounting expertise, aur sign karne ka ikhtiyar.

| Check | Thursday raat ki halat | Kya band karega |
|---|---|---|
| **Lease contract aur lease ki qisam** | **Open.** Contract nahi aaya, operating lease maani gayi, dono jawab bridge mein (103.2/102.0). Contract na hone se **balance sheet bhi** badal sakti hai, sirf profit line nahi. | Signed contract, US GAAP ke finance lease tests ke khilaf parha hua |
| **Inventory farq** | **Explained, not yet supported.** Accountant ne email mein **goods in transit** kaha; documents Monday ko. | Shipping documents jo goods in transit dikhayen, trial balance se matched |
| **Rent** | **Closed.** Accountant ne **Rs 10.0 million/saal** confirm kiya; engagement letter mein typing error. | Kuch nahi. **Accountant ki email file ke saath rakho.** |
| **Har adjustment ka source document** | Lines 1-3: Nisha ne Sutlej ke notes se check kin. **Line 4:** sirf lease note, contract nahi. | Har line ka **named document Library mein**, aur har ek ke saath do notes: woh case-fact jo rule poora karta hai, aur woh jo document tay nahi karta |
| **Material assumptions** | Operating lease assume; tax effects aur balance sheet shamil nahi; sirf teen areas. | **Har assumption pehle page par**, jahan board member dekhe |
| **Label** | Abhi bridge par nahi | **"Preliminary scenario analysis, not a signed-off conversion"** har us page par jo bahar jaye |
| **Kaun release kare, kis expertise ke saath** | Nisha apni email se bhejti hai; woh chartered accountant hai lekin **US GAAP abhi seekh rahi hai**; **kisi US GAAP expert ne sign-off nahi kiya.** | **Naam ke saath ek shakhs** jis ke paas expertise aur sign ka ikhtiyar ho. Tab tak sirf preliminary analysis ke taur par (agar jaye to) |

## Yaad rakhne ke nukte
1. **Bridge ka farq-wise hisaab:** 120.0 − 6.0 − 15.0 + 3.0 = **102.0**, phir **+1.2 operating lease par = 103.2**. (Finance lease par ~0 adjustment, isliye **102.0**.)
2. **Reviewer sirf wohi pakar sakta hai jo use dikhaya jaye**: ChatGPT ne files nahi dekhin, isliye rent aur inventory mismatch "dekha nahi/not checked" raha. **Sirf Nisha Sutlej se pooch sakti thi.**
3. **Run 2 ne "nothing changed" kaha**: project instructions nightly run tak nahi pahunchin; wohi alfaaz **task ki apni instruction** mein dale to run 3 mein kaam kiya.
4. **Permission map ki do khamiyan:** Artifacts/Claude Docs aur folder access, **lock test ke jawab ne dhoondhe**, Nisha ki list ne nahi. Test aham hai.
5. **Task ki khali connector list lock nahi**; asli lock **Gmail ka account se disconnect** hona.
6. **"Prepare and check only" sirf alfaaz hai**: thread client ki file ki badli copy save kar sakta tha.
7. **Waqt ka farq:** Case 1 mein 1h40m, Case 2 mein ~8h35m (kahani, naapa nahi), lekin **AI ne uske jaane ke baad bhi kaam kiya.** Tokens ~10.1 million, zyada cache reads, koi limit nahi.
8. **Exhibit 9 ka bunyadi sabaq:** lease contract aur US GAAP expertise ke baghair yeh **preliminary scenario analysis** hai, signed-off conversion nahi.
9. **Record aur kahani ka farq batana zaroori hai**: ek hi dopahar ke runs, koi limit nahi, Nisha ka waqt naapa nahi gaya.

Agla page **"Final assessment: a new AI Worker"** hai (naya job jo aap khud plan karte hain). Chahein to uske notes bhi bana dun.