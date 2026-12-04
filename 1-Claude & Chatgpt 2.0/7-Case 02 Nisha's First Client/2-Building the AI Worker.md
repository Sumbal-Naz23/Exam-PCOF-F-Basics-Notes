# Building the AI Worker: Notes

## Tuesday shaam: setup
- Nisha saat baje ghar aayi aur apne AI Worker ke liye **2 ghante** rakhe.
- **Case 1 se farq:** wahan ek conversation, koi threads nahi. Ab project mein ek **coordinator** hai jo **threads** shuru karta hai. Har thread Anthropic ke cloud mein apni **"borrowed desk"** par kaam karta hai, jo clear ho sakti hai.
- Project banane ka raasta: **claude.ai/code > Projects > New project** (ya Claude desktop app ke Code tab mein).

## Setup ke 5 steps

**1. Brief = project instructions**
- Poora 4-hisson ka brief paste kiya, kyunke project instructions **har naye thread tak bilkul waise hi** pahunchti hain.
- Raasta: **⋯ > Settings > Memory > Project instructions.** (Limit: 16,000 characters.)

**2. Files lasting jagah par (Library)**
- **Library** (Overview pane ka tab) mein upload: Sutlej ka **trial balance** (har account aur uska balance), **teen notes**, aur Mark ka **engagement letter** (kaam, fee, deadline).
- Library har desk se **bahar** hai, desk clear ho to bhi files rehti hain. Sirf **poora project delete** karne par jati hain (threads aur memory ke saath).
- **Library business record nahi hai.** Drafts aur seekhne ke liye theek hai. Business AI Worker ke liye governed records chahiye jahan har item ka owner aur change history ho.

**3. Pehla draft: har area ke liye ek thread**
- Nisha ne threads khud shuru nahi kiye. Coordinator se kaha: *"Start one thread for each area: inventory, development costs and leases. Each prepares its part of the bridge."*
- Claude ne **3 threads** shuru kiye (har ek message ke neeche card ki soorat mein), aur chand minutes mein har ek ne apna hissa Library mein save kiya.

**4. Reviewer thread**
- Usi message mein **chauthe thread** ko kaha: teenon hisse parhe aur **10 mein se grade** kare, **kuch badle nahi.** Teen hisse save hone par shuru hua. Shaam tak Nisha ke paas teen hisse aur ek grade.

**5. Raat ka run**
- Maqsad: har subah **ek dated bridge** jo pichle din ka sab kuch samet kare, uski yaaddasht par munhasir hue baghair.
- **1 a.m.** par worker Library ki files se ek bridge banaye, tareekh ke saath save kare, aur **kya badla** list kare.
- Coordinator se kaha (nayi screen nahi). Project mein scheduled kaam maangne par Claude ek **scheduled task** banata hai, jo **apne ek alag thread** mein kaam karta hai (upar ke 4 threads mein nahi). Claude ne ek sawal poochha: **1 a.m. kis time zone mein?** Phir task project ki scheduled tasks list mein aya (**⋯ > Scheduled tasks**).

## Ek ajnabi ke liye brief
- **Task = saved nightly job; run = ek dafa kaam hona.**
- Project ke bahar har run **naya conversation** hota hai jo kuch yaad nahi rakhta. Project ke andar run ek thread jaari rakh sakta hai, lekin woh thread **Nisha ki Tuesday wali coordinator conversation nahi**, isliye us ko wo baatein pata nahi. Aur **1 a.m. par koi sawal ka jawab dene ke liye jaga nahi hoga.** Isliye instruction **akela khara** hona chahiye.
- **Nisha ke alfaaz:** *"Using the project instructions and only the files in the Library, update the bridge. Save it to the Library as bridge with tonight's date. At the top, list what changed since the last version, and every assumption you made. Do not send, share or publish anything."*
- Claude ne uske alfaaz rakhe lekin **lamba instruction** likha: kaun si files parhni, naye file ka naam, kis purane version se compare karna. **Nisha ne har line parhi**, kyunke 1 a.m. par yehi text chalega, uski yaadasht nahi.

## Worker kya chhoo sakta tha
Nisha ne Case 1 mein jo nahi kiya tha: **list banayi ke worker kya chhoo sakta hai aur kya nahi.** Threads Library ki files parh aur nayi save kar sakte hain, aur web par rules dekh sakte hain, lekin sirf allowed sites par. Do aur cheezein check ki: **email** aur **internet.**

### Kya email bhej sakta tha?
**Nahi.**
- **Connectors** (jaise Gmail) poore **account** ke hote hain. **Har cloud thread sab use kar sakta hai**, coordinator ke paas koi nahi. Isliye is ek project se Gmail ko bahar rakhne ki setting nahi thi, sirf poore account se hata sakti thi.
- Khud banaya scheduled task by default saare connectors le leta hai jab tak hataye na jayein. Lekin **task ki list sirf task ke apne runs** par lagoo hoti hai, khali karne se doosre threads nahi rukte.
- **Gmail ka khatra:** scheduled task connectors ke zariye jo bhi kare **woh aap ke naam se dikhta hai.** 1 a.m. par bheja email Mark ko bilkul **Nisha ka** email lagta.
- **Nateeja:** Nisha ne **Gmail apne account se disconnect kar diya**, **koi bhi app jo email bhej sake ya file share kare connected nahi thi.** Task ke connectors hatane gayi to **Advanced settings** mein list pehle se khali thi ("This task will not use any connectors"), Claude ne task bina connectors ke banaya tha.

### Kaun si websites parh sakta tha?
- **Cloud environment** = woh setup jis se har borrowed desk shuru hoti hai. Yeh tay karta hai desk kaun si **websites** tak pahunch sakti hai aur kaun se tools installed hain. Nisha ke threads **Default** environment mein chalte the.
- Default mein network access **Limited**: sirf ek fixed **allowlist** (aam sites jahan se programmers tools download karte hain, jaise npm, PyPI). Zyada tar baqi sites band. (Purani screens ise **Trusted** kehti thin.)
- **Network setting connectors ko limit nahi karti**, kyunke connectors Anthropic ke servers ke zariye apni apps tak jate hain, desk ke apne network se nahi.
- Nisha ke teen rules KPMG aur Deloitte ki sites se aaye, jo shayad allowlist mein nahi, isliye "host not allowed" error aa sakta tha. **Nisha ne web par bharosa nahi kiya.** Teen rules ka **chhota summary aur sources project instructions mein** daal diya, aur threads ko kaha ke us summary aur Library files se kaam karein.

### Rule, taala aur test
- Uska rule: *"Only I send things to the client."* Project instructions mein likha.
- Case 1 se seekh: "9.5 tak repeat karo" likhne se Claude 9.5 tak nahi pahuncha. **Chat mein rule sirf alfaaz hai. Taala = gayab apps.**
- **Lekin uski list adhoori thi.** Baad ke test ne do khule raaste dhoondhe: **Artifacts aur Claude Docs private pages publish kar sakte hain**, aur project ke environment mein **folder access on tha** (Exhibit 6). Cloud threads uske computer par nahi chalte, lekin us switch ke saath "work locally" kehne par thread computer ke folder tak pahunch sakta tha.
- Nau baje laptop band, **pehla run ek baje.**

## Yaad rakhne ke nukte
1. **Coordinator threads ko kaam bantta hai**, har area ke liye alag thread, aur ek reviewer jo sirf grade kare.
2. **Library desk se bahar hai** (files bachti hain), lekin **business record nahi**, usmein owner aur change history nahi.
3. **Scheduled prompt ajnabi ke liye likho**: run ko Nisha ki conversation yaad nahi, aur koi sawal ka jawab nahi dega. Claude ka lamba version bhi **khud parho**.
4. **Connectors account-wide hain**, project-wise nahi. Task ki list sirf task ko rokti hai.
5. **Aapke connectors ke zariye jo hota hai woh aap ke naam se hota hai.** 1 a.m. ka email Mark ko Nisha ka lagta, **sab se bara khatra.**
6. Network access (websites) aur connectors **do alag cheezein** hain.
7. **Web par bharosa na karo**: zaroori rules summary ke taur par instructions mein rakho.
8. **Rule = alfaaz, lock = missing app**, aur **test ke baghair list adhoori reh sakti hai** (Artifacts, Claude Docs, folder access).

## Quiz ka jawab
*Nisha ko email app project mein nahi chahiye thi. Yeh project ke andar setting kyun nahi thi?* **A:** Connectors uske poore account ke hain aur har cloud thread unhein istemal kar sakta hai.

Agla page **"Lab: run Nisha's first client job"** hai (ya agar seedha kahani parhni ho to **"Two nights of work"**). Chahein to uske notes bana dun.