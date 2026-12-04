# A Firm of Three: Notes

## Chhe mahine baad
Mark Ellis ke bridge ke **6 mahine baad** Nisha ab akeli nahi. Firm ke paas:
- **3 clients** jo har mahine paise dete hain
- **2 staff**
- Karachi mein ek **bookshop ke upar chhota office**

**Usne hire kyun kiya:** manage karne ka shauq nahi tha, **kaam us se tez aa raha tha jitna ek insaan check kar sake.** AI Worker raat bhar file tayyar kar sakta hai, lekin:
- **client call mein baith nahi sakta**
- **woh doosri check nahi ban sakta** jo ab Nisha firm se nikalne wali har cheez par chahti hai.

## Log
| Naam | Kaun | Khasiyat |
|---|---|---|
| **Hamza** | 4 mahine pehle join kiya, accounting exams ke baad **pehli job** | Mohtaat aur tez, **client ko intezaar karwana pasand nahi** |
| **Sana** | **15 saal audit ka tajurba**, **Monday se Thursday** kaam, firm ka kaam **review** karti hai | Har number par poochti hai: ***"How do we know?"*** |
| **Nisha** | Firm ki malik, **har engagement letter par sign** | Jab company of one thi to **har file khud bhejti thi** |

## Client aur hafta-war kaam
- **Northgate Supply** (farzi): Cleveland, Ohio mein restaurants ko kitchen aur cleaning supplies bechta hai. **Mark** ke zariye aaya (Mark uske malik ko jaanta hai).
- **Dana Ruiz:** Northgate ki **controller** (accounts ki zimmedar), 2 logon ki finance team.
- Northgate bank se **credit line** (zaroorat par nikalne wala qarz) leta hai, aur bank ko **har Friday ek page ki cash report** chahiye.
- Dana Nisha ki firm ko **$1,500/mahina** deti hai ek kaam ke liye: **weekly cash reconciliation.**

## Cash reconciliation kya hai?
**Ek hi paise ke do records ka muqabla:**
- **Bank ka record:** bank ke mutabiq kya aaya aur gaya.
- **Ledger:** Northgate ki apni books jahan staff har receipt aur payment likhte hain.

Dono shayad hi kisi din match karte hain.

**Aksar farq = timing items (khud theek ho jate hain):**
- Northgate Tuesday ko check likhta hai, supplier agle hafte cash karta hai.
- Customer ka check Thursday ko deposit, Friday ko clear.

**Kuch farq timing nahi (khud theek nahi hote, kisi ko dhoondna parta hai):**
- Bank ne **fee** li jo kisi ne record nahi ki.
- Clerk ne **1,450 ki jagah 1,540** type kiya.
- Ek payment **do baar** gayi.

**Figure ka misal:** bank balance **$900**, ledger **$1,000**, farq **$100**. Do mumkin jawab:
- **Timing item:** customer ka $100 ka check ledger mein hai, bank ne abhi add nahi kiya, chand din mein theek.
- **Open item (laal box):** bank mein ek payment hai jo ledger mein nahi, kisi ko pata lagana hoga woh kya thi.

**Band/callout:** *reconciled cash sirf in labels jitna hi bharosemand hai.* **Jo payment bank se nikal chuki lekin ledger mein koi line nahi, woh timing item nahi.**

**Kaam:** har farq samjhana, batana ke kis qisam ka hai, aur Dana ko ek aisa figure dena jis par woh bharosa kare: **reconciled cash balance.**
**Deadline:** har **Friday 9 a.m. Cleveland**, jo us mahine **6 p.m. Karachi** tha. Dana usi subah figure bank ki report mein daalti hai.

## Project saath kyun nahi aa saka
Case 2 mein Nisha ne worker **project** ki soorat mein banaya tha (coordinator, threads, Library, nightly run). Uske liye acha raha, **firm ke liye nahi:**
- **Project ek user ke account ka hota hai**; Anthropic ke docs saaf hain: *"A project belongs to one user. You can't share a project or its threads with another user"* aur *"Projects aren't offered on Team or Enterprise plans yet."*
- Aur **Slack channel ko project par point nahi kiya ja sakta.**
- Isliye Hamza aur Sana **worker ko kaam nahi de sakte the, na dekh sakte the usne kya kiya**, jab tak Nisha khud na kare.
- **Password dene ka khayal:** phir har action **Nisha ke naam se** hota aur koi nahi bata sakta ke kis ne kya maanga.

## Do raaste
| Raasta | Matlab |
|---|---|
| **Personal worker rakho** | Sab kuch Nisha se guzarta hai. **Woh firm ka sab se sust step ban jati hai.** |
| **Team worker par jao** | Hamza aur Sana **khud kaam de sakte hain.** **Project, uski Library aur memory peeche reh jate hain.** |

**Nisha ne doosra chuna.** Firm **Team plan** par gayi, aur worker **Slack** mein chala gaya, jahan teeno pehle se din bhar baat karte hain.

## Yaad rakhne ke nukte
1. **Kaam badha, check ki zaroorat badhi**: hire karne ki wajah management nahi, **checking capacity**.
2. **AI Worker ki hadd:** woh client call mein nahi baith sakta aur **doosri insaani check nahi ban sakta.**
3. **Reconciliation ka asal sabaq:** farq do qisam ke (**timing** jo khud theek hon, aur **open items** jinhein dhoondhna parta hai), aur **ghalat label ka matlab ghalat figure.**
4. **Project = ek user ka**, share nahi hota, Team plans par abhi nahi, Slack se jura nahi.
5. **Password share karna hal nahi**: phir har action Nisha ke naam se aur **kisi ko pata nahi ke kis ne kya maanga.**
6. **Team worker ka qeemat:** project, Library aur memory peeche reh gaye.
7. Case 2 ka "identity" sawal yahan se aage barhta hai: **worker ko apna naam chahiye.**

## Quiz ka jawab
*Hamza aur Sana Case 2 ke AI Worker ko kaam kyun nahi de sakte the?* **A:** Project Nisha ke account ka tha aur share nahi ho sakta tha.

Agla page **"A worker with its own name"** hai. Chahein to uske notes bhi bana dun.