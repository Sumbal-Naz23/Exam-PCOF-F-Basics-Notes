# Setting Up the Desk: Keys, Buildings and Badges: Quick Revision Notes

## Main Idea
- Ab tak **borrowed desk** sab ke liye **same** thi: company ke servers par ek **temporary computer**.
- Ab Claude **companies** ko desk ko **3 tareeqon** se **shape** karne deta hai: **Keys, Building, Badge**.
- Ye sab ek **administrator** set karta hai. Aapko sirf ye pata hona chahiye ke **har ek kis cheez ko protect** karta hai.

> **Rule:** setup tay karta hai desk **kahan tak pohanch** sakti hai. **Approvals** phir bhi tay karte hain wo **kya kar sakti** hai.

## 1. Keys Held at Reception
- **Reception** (connectors) ke paas aapke **connected apps** ki chabiyan pehle se hoti hain.
- Wo ek **doosri kism ki key** bhi rakh sakta hai: ek **service** ke liye jise desk **seedha call** karti hai (**app connector nahi**).
- **Network secret** = kisi doosri service ka **password**, jaise **API key** (wo password jo ek **program** doosre ko call karne ke liye use karta hai).
- Aap isay **ek baar** desk ki settings (**cloud environment**) mein store karte ho.
- **Desk wo key kabhi nahi dekhti.** Anthropic ka **proxy** (**reception**: wo **gate** jisse har request bahar jaate waqt guzarti hai) request desk se **nikalne ke baad** key add karta hai. Yaani *"the key itself stays outside the VM"*.
- **Brightline** ke liye (misal ke tor par): **accounting system ki key** isi tarah rakhi ja sakti hai.

## 2. A Desk in Your Own Building
- Aam taur par borrowed desk **Anthropic ki building** mein hoti hai.
- **Self-hosted environments** mein company wahi desks **apne computers** par, **apne network** ke andar chalati hai.
- Ye **company ke servers** hain, **aapke apne computer wali desk nahi** (jo **Why the borrowed desk gets cleared** mein thi).
- **Files, kaam aur secrets** un machines par rehte hain jinhe **company control** karti hai.
- **Conversation** phir bhi **Anthropic** ko jati hai, aur Anthropic kehta hai wo **"never connects into your network"**.
- Ye **public beta** (test ke liye khula early version) mein hai, **Team aur Enterprise** plans ke liye, aur **by default off** hai.

## 3. A Worker With Its Own Badge
- **Project** ek **person** ka hota hai. **Claude Tag** Claude ko team ke **Slack channels** mein rakhta hai (**Slack** = team chat app), jahan **koi bhi @Claude tag** karke kaam de sakta hai.
- **Channel** mein Claude apne **service accounts** se kaam karta hai, **kisi specific user** ke tor par nahi. **Service account** = **program ke liye bana account**, **staff badge** ki tarah.
- Organization ka **Owner** ya **Claude Tag admin** team ke tools ki **keys** set karta hai, aur wo bhi **reception par** rehti hain (proxy bahar jaate waqt add karta hai).
- **One-to-one message** mein Claude **aap ke naam** se, **aapke apne connectors** ke saath kaam karta hai.
- **Claude Tag** **Team aur Enterprise** plans par **public beta** mein hai.

## Source Se Pakki Baatein
- **Network secret:** Claude **environment ke kisi bhi session** se us API ko **key dekhe bina** call kar sakta hai. Proxy key **VM se request nikalne ke baad** add karta hai.
- **Self-hosted:** sessions **us infrastructure** par chalte hain jo **aapki organization** chalati hai. **Repository checkouts, build artifacts, secrets** aur session ki banayi/badli **files** aapki **provision ki machines** par rehti hain. **Prompts, responses, tool results** (poori conversation) **api.anthropic.com** ko jati hain.
- **Claude Tag:** Slack channel mein **koi bhi Claude ko tag** karke kaam de sakta hai. Channel mein Claude **apne service accounts** se kaam karta hai, aur credentials **sandbox mein nahi** rakhe jate.

## Quiz Answer
**Brightline ki accounting system ki key desk ke bahar rehti hai, aur proxy usay bahar jaate waqt add karta hai.** (Option **B**)

## One-Line Takeaway
> **Keys desk ke bahar (reception par) rehti hain, building tay karti hai files kahan rahengi, badge tay karta hai Claude kis naam se kaam karta hai, aur approvals phir bhi tay karte hain wo kya kar sakta hai.**