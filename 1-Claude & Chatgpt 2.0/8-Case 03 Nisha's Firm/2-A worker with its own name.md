# A Worker with Its Own Name: Notes

## Slack 6 lines mein
- **Channel:** ek topic ka kamra, naam `#` se shuru.
- **Private channel:** sirf invited log dekh aur ja sakte hain.
- **Message:** channel mein likha gaya jo sab parh sakte hain.
- **Thread:** ek message ke neeche replies ka silsila, ek baat cheet ek jagah.
- **@ + naam:** us insaan ko bulata hai. **`@Claude` worker ko bulata hai.**
- **One-to-one message:** do logon ki private chat, channel se bahar.

## Channel mein worker
- **Claude Tag** Claude ko team ke Slack channels mein laata hai. **Public beta** (customers ke liye khula, abhi test ho raha), sirf **Team aur Enterprise plans** par.
- **Nisha** firm ki Claude organization ki **Owner** (top admin) hai. Ek shaam setup kiya: Claude ko **private channel `#northgate-work`** mein daala. **3 insani members:** Nisha, Sana, Hamza.
- Ab teeno mein se koi bhi `@Claude` likh kar kaam de sakta hai. Jawab **us message ke neeche thread** mein aata hai jahan **teeno har qadam parh sakte hain.**

## Uske apne accounts
**Yeh woh tabdeeli thi jo Nisha Mark ke bridge wali Thursday raat se chahti thi.**
- Purane project mein connector se jo bhi hota woh **Nisha ke naam se** dikhta. **Slack channel mein Claude apne service accounts** (program ke liye bane accounts, insaan ke nahi) **se kaam karta hai**, us insaan ke naam se nahi jis ne kaha.
- **Anthropic ki salah:** har tool mein worker ko **dedicated account** do, kisi ka personal login nahi.
- **Nisha ne worker ke liye mailbox `reports@`** banaya (firm ke apne address par). Ab worker ki email `reports@` se aayegi, **Nisha se nahi.** **Dana worker ki mail aur Nisha ki mail mein farq kar sakegi.**

**Do cheezein phir bhi personal rahin:**
1. **One-to-one messages:** Claude ke saath DM **member ke apne account** par chalta hai. Hamza DM mein likhe to kaam **Hamza ke naam** se dikhega.
2. **Member ke apne connectors:** channel mein Claude kisi member ke Claude account ka connector istemal kar sakta hai, lekin **sirf us member ke apne kaam ke liye, us ki ijazat ke baad**, aur kaam **member ke naam** par record hota hai.

**Is liye Slack mein do qisam ka access:** worker aur channel ka **shared** access, aur har insaan ka **apna.**
**Firm ka samjhauta:** client ka kaam **channel mein** rahe, aur **koi personal email account connect na kare.** **Yeh ek rule tha, setting nahi.**

**Figure: "Whose name is on the work?"**
| Jagah | Kaun maang sakta hai | Kaam par kis ka naam |
|---|---|---|
| **Channel, channel ke shared credentials** | **Channel ka har member** | **Worker ka naam (reports)** |
| **Channel, aap ka apna connector** | **Sirf aap**, apne kaam ke liye, ijazat ke baad | **Aap ka naam** |
| **One-to-one message** | **Sirf aap**, apne connectors ke saath | **Aap ka naam** |

## Channel mein kya hai
- **Claude Tag mein access jagah (place) ka hota hai, insaan ka nahi.** Admin tay karta hai har connector kahan lagoo ho: **poore Slack se le kar ek channel tak.**
- Nisha ne `#northgate-work` par **teen cheezein, aur kahin nahi:**
  1. Northgate ke bank export ki **read-only key**
  2. Ledger aur har hafte ki file ke liye **ek shared drive folder**
  3. **`reports@` mailbox, jo kisi ko bhi bhej sakta hai**
- **Yeh teen chabiyan aur sign-ins worker ke "credentials" hain.**
- **Email Claude Tag ke ready-made connectors mein nahi tha.** Nisha ne mailbox ko firm ki email service ke **custom connector** ke taur par add kiya. (Docs: "Any service with an HTTP API can be added.") **Koi email service is tarah chalti hai ya nahi, yeh practical tasdeeq karega.** Credential ko ek host, ek path prefix ya sirf read-only methods tak mehdood karna bhi mumkin.

**Bank ki key:**
- Nisha ne use **sirf ek dafa type kiya.** Uske baad **woh khud bhi use dobara nahi dekh sakti.** Key **reception par rehti hai** ("Setting up the desk"): har request ke saath **raaste mein lagayi jati hai**, **worker khud kabhi nahi rakhta.** (Docs: *"A saved credential is not displayed again. The setup screens are write-only"*; proxy credential inject karta hai taake model aur sandbox ko key na mile.)

**Figure: channel map (incident se pehle):** ek private channel `northgate-work`, 3 log, worker apne accounts ke saath. **Teen credentials:** bank export ki read-only key, shared drive folder, `reports` mailbox (**jo bhej sakta hai**). **Wednesday draft routine aur Friday file routine** usi channel mein. **Band:** access channel ka hai, isliye **har member wahi sab maang sakta hai jo channel rakhta hai.** **Dashed box (likha hua rule):** *"send only after Nisha or Sana has approved."* **Callout: rule alfaaz hai, mailbox setting hai.**

## Desk par kuch nahi tikta
- **Har Slack thread ki apni borrowed desk.** Thread khamosh ho to desk chhod di jaati hai, aur **jo file sirf wahan thi woh gayab.** (Docs: sandbox ke andar ki files persist nahi hotin; rakhne ke liye "branch par push karo ya thread mein post karo.")
- Nisha ne project ki Library se yeh sabaq seekha tha; **yahan Library nahi.**
- Isliye channel ki instructions mein likha: **har file thread mein post karo, aur ek copy shared drive mein tareekh ke saath save karo.** Thread aur drive **desk se bahar** hain, **Monday ko bhi maujood.**

## Yaad rakhne ke nukte
1. **Slack mein Claude apne service accounts se kaam karta hai**, poochne wale ke naam se nahi. Isliye email `reports@` se, Nisha se nahi. Yeh Case 2 ke sawal ("email kis ke naam se?") ka jawab hai.
2. **DM aur member ke apne connectors personal rehte hain**: unka kaam us member ke naam par hota hai. **Do qisam ka access: shared aur personal.**
3. **"Koi personal email connect na kare" sirf rule hai**, setting nahi.
4. **Access jagah (channel) ka hai, insaan ka nahi**: isliye **channel ka har member wahi sab maang sakta hai jo channel rakhta hai**, aur **mailbox jo bhej sakta hai** yeh naye khatre ka beej hai (agle pages mein dikhega).
5. **Bank ki key write-only**: ek dafa type ki, phir koi nahi dekh sakta; worker khud nahi rakhta, raaste mein lagayi jati hai.
6. **Rule vs setting:** "approve ke baad bhejo" likha hua rule hai; **`reports@` mailbox bhej sakta hai** yeh setting hai. **Dono ke beech ka farq hi is case ka bunyadi sabaq hai.**
7. **Desk par kuch nahi tikta**: har file thread mein post aur shared drive mein tareekh ke saath save.
8. **Claude Tag beta mein hai** aur sirf Team/Enterprise par; custom email connector ki tasdeeq practical se hogi.

## Quiz ka jawab
*Firm ke Slack channel mein Claude kis ke naam se kaam karta hai?* **C:** Apne service accounts (jaise `reports@`) ke naam se.

Agla page **"Two routines and one rule"** hai (is ke baad Lab "Who can cause a send?" karna hai). Chahein to uske notes bhi bana dun.