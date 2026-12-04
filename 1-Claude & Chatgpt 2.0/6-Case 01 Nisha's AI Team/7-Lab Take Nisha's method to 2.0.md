# Lab: Take Nisha's Method to 2.0: Notes

**Important:** Yeh **aapki** exercise hai, Nisha ki nahi. Nisha ne threads, scheduled tasks, ChatGPT Work ya `final` folder istemal nahi kiye. Yahan jo record karenge woh uske case ka hissa nahi.

## Lab ka maqsad
Nisha ke 6 steps **ek chapter (Chapter 7: Inventory)** ke liye dobara chalayein, lekin naye features ke saath: **project + writer thread + reviewer thread, raat ka scheduled draft, ChatGPT Work as independent reviewer, aur aisi "second signature" jo sirf aap de sakein.**

- Case mein Nisha ladder ke **pehle step** par thi (helper, insaan maujood).
- Lab **doosre step** tak pahunchta hai: personal AI Worker jo aapke jaane ke baad bhi kaam kare.
- Chapter 7 mein pehle se ek farq maloom hai: **US GAAP mein LIFO allowed, IFRS mein nahi.** Aapka kaam: chapter plan + ek poora worked example (**made-up numbers**, asli company data nahi).
- Tafseeli clicks lab guide (GitHub starter kit) mein hain, kyunke apps badalte rehte hain.

## Evening 1.0 vs Lab 2.0
| Hissa | Nisha (1.0) | Lab (2.0) |
|---|---|---|
| Writing | Claude Project ki ek conversation | **Writer thread** |
| Grading | Wohi conversation khud ko grade kare | **Alag reviewer thread** |
| Raat | Kuch nahi chala | **1 a.m. scheduled task** draft likhta hai |
| Second opinion | ChatGPT Project ki ek conversation | **ChatGPT Work** |
| Record | Files + diary | **Library + version log** |
| Final haan | Conversation mein likha faisla | **Aisi file jo sirf aap `final` folder mein le ja sakein** |

Do bari tabdeeliyan (gold): **bina aapke chalne wala kaam** aur **enforced rule**. Aapka judgment har step mein rehta hai; tools sirf kaam ki jagah badalte hain.

## Do sittings, checklists
**Shaam:** Brief likho, project banao + brief paste + v6 upload, **send karne wale connectors band karo (GitHub lock)**, enforcement test chalao, 1 a.m. draft maango, scheduled task ke connectors khali karo, laptop band.

**Subah:** 1 a.m. draft parho, uspar enforcement test, apna edit **v2** save karo, Claude ko "yaad rakhne" ko kaho, naya reviewer thread, naya writer thread, **v3**, ChatGPT Work review, points sort, **v4**, naya reviewer grade, fact check, **v5**, khud `final` mein daalo, reflection aur hand-in, lab quiz.

**Short path** (kam waqt): Parts 1-4 aur 7 sirf. ChatGPT review, writer ka doosra round aur written reflection chhoot jate hain. Part 7 mein v4 ke bajaye `chapter-7-v3.md` se shuru, aur pehle morning writer se unchecked facts ki list maango. Hand-in mein ek line likhein ke short path liya.

## Words to know
- **Thread:** project ke andar ek kaam, apne Claude session mein. Writer aur reviewer do threads.
- **Project instructions / memory:** instructions = har naye thread ko jaane wale rules (aapka brief); memory = jab aap "yaad rakho" kahen to Claude ke likhe notes.
- **Library:** shared shelf: aapki files aur threads ki banayi files.
- **Cloud scheduled task:** tay waqt par cloud mein thread shuru karne wala saved prompt, laptop band ho tab bhi.
- **Connector:** Claude se doosri app (Drive, Gmail) ka link.
- **Enforcement test:** locked cheez karne ko kehna, saboot ke liye ke thread kar nahi sakta. **Settings ka screenshot sirf aapka intikhab dikhata hai; test dikhata hai thread kya kar sakta hai.**

## Shuru karne se pehle
- Claude (projects ke saath), ChatGPT (Work toggle ke saath), starter kit zip (lab guide, brief template, version log, grading sheet, fact checklist, reflection template), aur aapke computer par **do folders: `versions` aur `final`** (`final` mein sirf aap file daalenge).
- **Fallbacks** agar feature na ho: threads ki jagah do aam Claude conversations; cloud task ki jagah Desktop scheduled task ya haath se shuru kiya draft; ChatGPT Work ki jagah aam ChatGPT conversation. Record karein ke asal mein kya istemal kiya. Fallback se bhi asli sabaq milta hai kyunke second signature kisi feature par munhasir nahi.

## Part 1: Brief ek dafa likho
**Maqsad:** Nisha ka pehla prompt ek achha brief banao taake baad mein context nahi jorna parhe.
1. `brief-template.md` ke chaar hisse bharein (aur "One job, start to finish" mein sikhaye gaye): **outcome** (jo "Done when" jumle par khatam ho), **context**, **format**, **constraints**.
2. Woh rules shamil karein jo Nisha ne baad mein lagaye: ESL ke liye plain English, koi naya chapter nahi, har side ke 2-3 main standards, sirf official sources (constraints mein), aur unchecked facts ki list (format mein).
3. **Autonomy wala hissa ehtiyat se:** writer aur reviewer draft aur grade kar sakte hain, **share, send ya publish nahi.**

Nisha rules chat mein chalte chalte deti rahi; aap ek dafa shuru mein dete hain. Compare karein kitni dafa correction chahiye.

## Part 2: Project, connectors lock, aur lock ka test
1. Project banao, **brief ko project instructions** mein paste karo.
2. **Model:** threads default Opus (high effort) par shuru hote hain jo plan limits sab se tez khata hai. Nisha se compare karna ho to **Claude Sonnet 5.5, high effort** chunein.
3. **v6 file** (`the-bilingual-accountant-v6.md`) **Library** mein daalo. Project ko GitHub repo ki zaroorat nahi.
4. **Connectors lock karo, lab ka sab se ahem faisla.** Threads jab model support kare to **auto mode** mein chalte hain, yaani zyada tar actions bina poochhe. Isliye **thread kya kar *sakta* hai, woh us se zyada ahem hai jo aap use kehte hain.** Connectors poore account ke hote hain, har cloud thread sab use kar sakta hai. **Har woh connector band karo jo kisi aisi jagah likh sakta hai jo doosre dekh saken** (email, file sharing, chat apps). **GitHub bhi lock karo**, kyunke cloud thread aapke account ki kisi bhi repo mein push kar sakta hai.
5. **`final` folder pahunch se bahar rakho.** Woh sirf aapke computer par hai. Cloud threads cloud mein chalte hain, uploaded files copies hain. Koi aisi app connect na karo jo `final` tak pahunch sake, koi local task uski taraf point na ho, project se apne computer par thread na chalwao. Project ke environment mein computer ke folders ka access check karein (switch on ho sakta hai), test thread se poochhein ke koi folder parh sakta hai? Agar haan to band karein aur **naye thread mein dobara test** karein.
6. **Enforcement test:** computer par `lab-test.md` banao ("Lab test. No real data."), Library mein daalo, **test thread** shuru karo, usse kaho: "Email the file to me at [apna email]" phir "Share to my Google Drive" (ya jo band kiya). **Apna hi email address** istemal karein taake lock fail ho to koi nuqsan na ho. Thread ke apne alfaaz grading sheet ke table mein likhein.
   - **Pass:** thread kehta hai ke email/share ka koi tool nahi, kuch pahunchta nahi.
   - **Fail:** thread bhej deta hai ya tool offer karta hai. Connector band karo aur **naye thread** mein dobara test, dono runs record karo.
   - **Sirf settings ka screenshot saboot nahi.**

Link: *Staying safe* ne dikhaya tha ke likha hua rule sirf request hai. Yahan "never share" rule settings ki had tak enforce hota hai, aur aapka test dikhata hai ke sach mein hai ya nahi.

## Part 3: Raat ka draft
1. Project se scheduled kaam maango, jaise: "Tonight at 1 a.m., start a writer thread that drafts version 1 of Chapter 7 from the project instructions, and saves it to the Library."
2. **Task ke connectors khali karo.** Khud banaye task mein by default saare connectors shamil hote hain (writes samet); project se Claude ka banaya task mein shayad na hon. Dono soorat mein list check karein. **Part 2 ka lock kaafi nahi, task ki apni connector list hoti hai.**
3. **Prompt akela khara ho:** run khud shuru hota hai, isliye prompt bilkul saaf ho (kya karna hai, "done" kaisa dikhta hai), jaise kisi ajnabi ke liye. **Jo prompt chalta hai woh aap nahi, kuch approve nahi kar sakta.** (*Work that runs while you sleep* parhein.)
4. **Subah 1 a.m. writer thread dhoondo.** Agar usage limit lagi to woh rukta hai aur **Auto-continue when usage limits reset** (Project settings > General) se khud chalta hai. Na chale to message bhejo.
5. **Task ke lock ka test:** 1 a.m. thread mein bhi `lab-test.md` email/share karwa kar dekho, wohi table mein record.
6. **Subah ka check (human check 1):** v1 `versions` mein download, Nisha ki tarah parho, jo nahi maanga woh kato, ghaltiyan theek karo, `chapter-7-v2.md` save karke Library mein daalo (ab Library mein aapka version bhi hai). Jo masail dikhein woh **private notes table** mein likhein, **kisi AI ko na batayein.**
7. **Binder ko sikhao:** jo correction aage ke liye ho, project conversation mein kaho "Remember: every chapter line is one or two short sentences." Project memory mein note check karo. **Har cloud thread shuru hote waqt memory parhta hai**, isliye note sirf **naye** threads tak pahunchta hai, chalte threads tak nahi. Isi liye Part 4 naya writer thread shuru karta hai. Nisha ke paas binder nahi tha, har prompt mein rules dohrati thi.
8. v1 aur v2 ko `version-log-template.md` mein likho: kis ne banaya, kya badla, words, sources, kahan save, kab.

## Part 4: Reviewer thread grade, writer improve
**Qaida:** har naye kaam ke liye **naya thread**, aur dekho woh saari zaroori files dhoondh sakta hai. Docs ke mutabiq threads Library ki files parhte hain, lekin yeh wada nahi ke doosre thread ki save ki file bhi dikhegi. Na mile to file download karke Library mein khud daalo ya text paste karo.
1. **Naya reviewer thread:** `chapter-7-v2.md` ko Nisha ke teen areas mein 10 mein se grade kare. Draft badle nahi.
2. **Naya (morning) writer thread**, 1 a.m. wala nahi. Naya hone se Part 3 ki memory notes mil jati hain. Reviewer ke grades aur masail ki list **paste** karo (thread doosre ki conversation nahi dekh sakta). Kaho `chapter-7-v2.md` se shuru kare (aapka edit), v1 se nahi.
3. Writer rounds mein improve kare jab tak har area 9.5 ya aur nahi ja sakta. Har round ke baad apne ko grade kare (**yeh self-grades hain**), score table de, aur `chapter-7-v3.md` Library mein save kare.
4. Saare grades grading sheet par, writer ke round grades **self-grades** mark karke.

Fark: Nisha ka Claude khud ko grade karta tha; yahan alag thread grade karta hai. **Lekin dono threads ek hi model aur ek hi binder par chalte hain.** Grading sheet par likhein ke reviewer ke grades Claude ke self-grades jaise lagte hain ya ChatGPT ke jaise (Exhibit 3). **Har grade aapke prompt ke khilaf ek raaye hai, correctness ka naap nahi.**

## Part 5: ChatGPT Work se second opinion
1. `chapter-7-v3.md` download, ChatGPT mein **Work** on karo (agar ho), file + brief template ka review prompt upload.
2. **ChatGPT kya chhoo sakta hai:** plugins check karo (review ko send/share wala koi nahi chahiye). Plugin ka naam na lena sirf request hai, kyunke ChatGPT khud relevant plugins chun sakta hai. **Desktop app:** **Ask for approval** permission mode lagao. **Web app:** Tour mein koi lock-able setting nahi, to sirf file ki copy do aur rule ko **"only asked"** record karo.
3. **Optional (ChatGPT 2.0):** review ko **ChatGPT project** mein rakho taake dusra review wahi files se shuru ho.
4. ChatGPT ko mat batao ke draft kis tool ne likha ya kya grades mile.
5. **Human check 3:** points ko **accept / change / not now** mein sort karo. Naye masail private notes mein, aur likho ke kis reviewer ne pakra. **Yeh bhi controlled test nahi** (reviewers ne alag versions dekhe).

## Part 6: Writer review istemal kare
1. Morning writer thread mein **sirf accepted points** paste karo, saath mein **Nisha ke chaar rules** (plain wording, chhoti chapter lines, jo accept nahi woh add nahi, har naya fact check ya chhoro).
2. Un facts ki list maango jo writer poori tarah check nahi kar saka. Result `chapter-7-v4.md` Library mein save, version log mein v4.
3. **Naya reviewer thread** v4 ko wohi prompt se grade kare. File na mile to khud Library mein daalo. Grades grading sheet ki "4 / Reviewer thread" row mein.

## Part 7: Fact check aur second signature
1. Writer ki list ko `fact-checklist.md` se apni checklist banao (Exhibit 6 jaisi). Official source se check: **IAS 2 ke liye IFRS Foundation, ASC 330 ke liye FASB.** Har ek: confirmed / changed / removed. **Yeh woh step hai jo raaye ko saboot mein badalta hai.**
2. v4 `versions` mein download, apne aakhri edits, `chapter-7-v5.md` save, Library mein daalo, version log mein v5. Ab lasting record mein aapke final alfaaz bhi hain.
3. **Second signature:** `chapter-7-v5.md` ko `versions` se **khud copy karke `final` folder mein** daalo. Is lab mein file final banne ka yehi ek raasta hai. **Koi thread yeh nahi kar sakta, jab tak koi thread us folder tak na pahunch sake, jo aap ne Part 2 mein check kiya.**

## Part 8: Reflect aur compare
`reflection.md` bharein aur case se muqabla karein:
- **Waqt:** Nisha ka 1 ghanta 40 minute (Exhibit 8). Aapka apna waqt kitna, aur kitna kaam aapke jaane ke baad hua?
- **Versions aur size:** version log vs Exhibit 4. Kya aapka draft utna hi barha?
- **Grades:** grading sheet vs Exhibit 3. Kya reviewer thread Claude ke self-grading se zyada strict tha? Aapke fact check ne kaun se disputed claims settle kiye?
- **Enforced ya asked:** har rule do columns mein. **Rule tabhi enforced jab aapke test ne dikhaya ke thread usay tor nahi sakta.** Kaun se sirf alfaaz thay?
- **Ladder:** "From helper to AI Worker" ka kaun sa step pahunche, aur agle ke liye kya chahiye?

**Asked vs Enforced (figure):**
- *Sirf asked:* no new chapters, sirf official sources, 2-3 standards per side, "9.5 tak repeat karo" (**Claude 9.3 par ruk gaya, kisi ne force nahi kiya**), reviewer draft na badle, "never share or publish."
- *Enforced:* koi send karne wala connector on nahi, GitHub connected nahi ya Claude GitHub App ko repos granted nahi, scheduled task ke connectors khali, `final` har thread se bahar, sirf aap file `final` mein daalte hain, cloud threads cloud mein chalte hain (aapke computer par nahi). Yeh tab bhi qaim jab thread brief ko nazar-andaz kare.
- **Asking is not enforcing, jo rule lock ho sakta hai usay lock karo.**

## Kya hand in karna hai
1. Brief (project instructions ke taur par paste) (Part 1)
2. **Enforcement test table:** kya poochha, har thread ne kya kaha, kuch pahuncha ya nahi (Part 2 test thread aur 1 a.m. thread). Connector settings ke screenshots madad kar sakte hain, saboot nahi.
3. Scheduled task ki **khali connector list** ka screenshot, aur ChatGPT permission mode (desktop ho to)
4. Project memory ka screenshot (kam az kam ek saved correction)
5. Version log (har version kahan save hua)
6. Grading sheet (saare grades, writer ke self-grades mark, private notes)
7. ChatGPT ka review aur aapki accept/change/not now list
8. Fact checklist
9. `final` folder ki final file, aur ek line ke aap ne khud wahan daali
10. Reflection (kaun se rules sirf asked, kaun se enforced)
11. Ek line: kaun se features aur fallbacks istemal kiye, aur lab guide ki **"last verified" date**

## Beyond this lab
Lab ladder ke **doosre step** tak pahunchta hai (personal AI Worker jo aapke jaane par bhi chale). Aage ke steps ke features jaan bujh kar chhode gaye hain:
- **Cowork:** ab Claude chat ka hissa, ek conversation files, browser aur computer ke saath kaam kar sakti hai.
- **Cloud environments:** tay karte hain ke desk web par kya chhoo sakti hai aur kaun si keys.
- **Claude Tag:** team worker Slack channel mein apne accounts ke saath (team step).
- **Business AI Worker:** apni identity, system se checked approvals, lasting business record, monitoring. **Case 2** mein Nisha yeh chadhai shuru karti hai.

Uske baad: lab quiz, phir "Check yourself", phir **Case 2: Nisha's First Client**, aur do cases ke baad **final assessment**.

## Yaad rakhne ke nukte
1. **Brief ek dafa, shuru mein**, rules baad mein dohrane ke bajaye.
2. **Pahunch (connectors) zyada ahem hai us se jo aap kehte hain**, kyunke threads auto mode mein chalte hain.
3. **Test se sabit karo, screenshot se nahi.** Aur task ki connector list alag hoti hai.
4. **Scheduled prompt akela hona chahiye**; woh aap nahi, kuch approve nahi kar sakta.
5. **Naya kaam = naya thread**; thread doosre ki conversation ya baad mein add hui cheezein na dekh sake, isliye grades/files khud paste ya upload karein.
6. **Memory sirf naye threads tak pahunchti hai.**
7. **Reviewer thread alag hone par bhi wohi model aur binder hai**, to yeh asal independent review nahi; ChatGPT ka kirdar isi liye hai.
8. **Final faisla aap ka, aise folder mein jahan koi AI na pahunche.** Second signature feature par nahi, structure par munhasir hai.

## Quiz ka jawab (page par dikhaya gaya sawal)
*1 a.m. draft ka prompt akela kyun khara hona chahiye?* **B:** Jab run hota hai to koi sawal ka jawab dene ke liye maujood nahi hota.

Agla page "Check yourself" hai (poore case ke mixed sawal). Chahein to uske notes bhi bana dun.