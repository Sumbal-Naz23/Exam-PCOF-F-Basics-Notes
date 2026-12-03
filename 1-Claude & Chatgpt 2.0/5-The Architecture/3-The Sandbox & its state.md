# The Sandbox and Its State: Quick Revision Notes

## Is Page Ka Point
- **Cloud session** mein Claude ek **apni desk** par kaam karta hai: **Anthropic ke servers par ek temporary computer (VM).**
- Ye desk **break ke baad clear** ho sakti hai, aur **session khatam hone par zaroor clear** hoti hai.
- **Sabak (Why the borrowed desk gets cleared se):** VM ko **scratch space** samjho (temporary kaam ki jagah) aur **kisi bhi break ke baad nayi VM** ke liye taiyar raho.
- **Jo cheez ahem hai** usay in mein rakho: **delivered file, artifact, Drive**, ya **repository** (files ka folder jo **poori history** ke saath rakha jata hai).
- Note: ye page **builders ke liye** hai, pehli baar baaki detail skip kar sakte ho.

## The Session Cloud Workspace
Ye page **do tareeqon** ko compare karta hai: **conversation mein task (Cowork)** aur **Claude Code session**.

**[Vendor-documented]**
- **Har cloud session ka apna sandbox**, jo **aapke ghar ya company ke network tak nahi pahunch** sakta.
- Har sandbox ek **Firecracker microVM** hai.
- **Host** = wo **asli computer** jo VMs chalata hai. Wo **ek VM se doosri VM ka traffic block** karta hai.
- **Ye separation sirf chalte computer ko cover karti hai.** **Saved session data Anthropic ki shared storage** par hai (wahi systems jahan chat data rehta hai).

**[Observed]** Examine kiye gaye session mein sandbox ek **Linux microVM** thi jis mein **Python, Node, shell aur file tools** the.

### Teen Naye Words
| Word | Matlab |
|---|---|
| **Proxy** | Wo computer jo **traffic aage pass** karta hai, taake check kar sake **traffic kahan ja raha hai** |
| **Reclaim** | Paused VM ko **Anthropic wapas le leta hai** |
| **MCP server** | Chhota program jo **Claude ko extra tools** deta hai. **Local** wala **aapke apne computer** par chalta hai. **MCP = Model Context Protocol** |

### Cloud Sandbox Ka Table
| Pehlu | Kaise kaam karta hai | Basis |
|---|---|---|
| **Scope** | **Har session ka ek sandbox**, doosri chats ke saath **shared nahi** | Vendor-documented |
| **Persistence** | **Files aur installed packages** ek turn se doosre tak **session ke andar** rehte hain, **jab tak VM replace na ho** | Observed |
| **Lifetime** | **Chalti VM session khatam hone par destroy.** **Saved sandbox state aur snapshots** kuch der **alag** rakhe jate hain. Idle waqt mein kya hota hai **product par depend** | Vendor-documented |
| **Network** | **Outbound traffic proxy** se, **sirf allowed jagahon (allowlist)** tak. **Web search aur web fetch alag tools** hain, ye setting unhe cover nahi karti | Vendor-documented aur observed |
| **Aapka computer** | **Sirf Claude desktop app** ke zariye, jab wo **online** ho. Phir Claude **wo folders** use kar sakta hai jo aap dein. Jahan task aapke computer par chalta hai wahan **desktop workspace ka shell**, **screen, browser aur local MCP servers** bhi | Vendor-documented |

- Kaunse products aur plans ko cloud sandbox milta hai: **Appendix: runtime details**. Settings: **Cloud environments and self-hosted runners** page.

## The Desktop Workspace: Aapke Computer Par Doosri VM
**[Vendor-documented]**
- Jab task **aapke computer** par chalta hai, **Claude Desktop wahan ek Linux VM** chalata hai.
- Anthropic ye **local sessions (Team aur Enterprise plans)** aur **6 Oct 2026 se pehle shuru hue tasks** ke liye document karta hai.
- **Pro, Max aur Ultra plans** par **6 Oct 2026 se naye tasks cloud mein** chalte hain. Un plans ka page **aapke computer par VM ka zikr nahi** karta.
- **Hypervisor** (system ka wo hissa jo VMs chalata aur unhe **aapki files aur programs se alag** rakhta hai) isay isolate karta hai.
- VM **Anthropic ki banayi signed image** chalati hai, **sessions usay badal nahi sakte.**
- VM ke andar **har session apna user** (limited rights) aur **apna sandbox**. **Network sirf wahan tak jahan administrators allow karein.**
- **Security guide:** cloud session is VM tak **sirf us computer ke Claude desktop app** ke zariye, **aur sirf jab app online ho**, pahunchta hai.
  - **Connected folders ki files padhna aur edit karna aapke computer par hota hai, VM ke bahar.**
  - Agar **VM start na ho** (jaise **locked-down work laptop**), to Claude **sirf file operations** use karta hai. **Scripts nahi chalte** aur kaam **zyada der** leta hai.
- **Settings > Capabilities** mein tay karo desktop workspace **kahan pahunch** sakta hai. **Sab domains allow na karo** to wo **GitHub se download** kar sakta hai lekin **push nahi.**
- **File delete** ke liye **aapki explicit permission** chahiye (siwaye jab Claude **computer use** se aapki screen use kare).
- Anthropic: ye limits **"aren't a security boundary"**, **sirf inhi par bharosa mat karo.**

**[Observed]** Examine kiye gaye session mein desktop workspace **alag Linux machine** thi (cloud wali se **system aur size alag**). **Har command nayi shuru** hoti thi, sirf **files** ek command se doosri tak jati thin.

### Files Dono Ke Beech Kaise Jati Hain
**[Observed]** **Dono VMs ka koi shared disk nahi.** Files sirf **Stage** aur **Commit** steps se jati hain:

| Step | Direction | Kya karta hai |
|---|---|---|
| **Stage** | **Desktop → Cloud** | File **cloud workspace mein copy** |
| **Commit** | **Cloud → Desktop** | Result **connected folder mein wapas likhna** |

- **Sirf desktop workspace** wale kaam (jaise **files rename** karna, **CSV wahin edit** karna): **kuch stage nahi hota**, Claude file **wahin edit** karta hai.
- **Cloud workspace** par jate hain: **heavy tools**, **web**, **image ya PDF page dekhna.**

**[Inferred]** **Aapke computer ke sessions ek hi VM share** karte hain. Isliye **"sessions ke beech kuch shared nahi"** sirf **cloud sandboxes** ka usool hai, **apne computer par ye mat maano.**

## Demo: VM Mein Python Program
**[Observed]** **8 Nov 2026** ko `hello_vm.py` script **banayi, save ki aur chalayi** (greeting, Python version aur chhota sum print kiya).

**Beech mein kya hua:**
- Script likhne aur chalane ke **beech session interrupt** hua aur **resume**.
- **Run nahi hua tha.** File **conversation se read-only copy** ki shakal mein wapas aayi.
- **[Inferred]** Session ab **shayad nayi VM** par thi, isliye **purani VM par jo install ya chal raha tha wo kho gaya.** Ye **"cleared desk"** hai, asli session mein dekhi hui.

## Where Chat History Lives
| Label | Baat |
|---|---|
| **[Vendor-documented]** | Cloud mein **sessions aur files aapke Claude account** mein save hote hain |
| **[Observed]** | **Harness ke paas VM mein conversation ki apni working copy** thi |
| **[Inferred]** | **Browser mein bhi sirf display ke liye copy.** **Asli saved record account par, backend mein**, kisi bhi device se pahunch ke andar. VM replace ho to harness ki copy **wahan se dobara bani**. Isi liye demo mein VM badalne par **chat bach gayi** |

- **Local Claude Code** mein **transcript aapki machine** par rehta hai.

## When the VM Is Paused, Restored or Replaced
**[Vendor-documented]** **Sandbox session khatam hone par destroy.** **Idle waqt** mein kya hota hai wo **product par depend**. **20 Nov 2026** ko Anthropic **do alag rules** document karta hai (**ek rule dono ke liye nahi**).

| | **Claude Code cloud sessions** (Code tab, Cloud set) | **Cowork in the cloud** (single conversation bhi) |
|---|---|---|
| **Idle par** | **Kuch minute** bina activity ke **VM pause** hoti hai, **files saved** | **~5 minute** idle ke baad VM **snapshot, encrypt aur teardown** |
| **Agla message** | **Wahi VM restore** hoti hai aur Claude Code **dobara shuru** | Files **nayi VM mein restore**, session restart |
| **Baad mein** | Anthropic paused VM **reclaim** kar sakta hai. Phir session kholne par **nayi VM**. Reclaim **background kaam bhi rok** deta hai | Sandbox state aur snapshots **session banne ke 30 din baad expire**, aur **export nahi** ho sakte |

- **[Inferred]** Examine ki gayi chat **shayad doosre rule (Cowork)** par chali. Harness ki report ki hui value **Cowork ka naam** leti hai aur **do observations is rule se milti** hain.
- **[Unknown]** Ye page isay **saabit nahi** kar sakta, aur Anthropic ye **nahi batata** ke paused **Claude Code VM kitni der** rakhi jati hai.
- **Dono rules mein** nayi VM wahi rakhti aur khoti hai jo *Why the borrowed desk gets cleared* mein likhi hai.

**Session mein 3 technical details:**
1. **Conversation ki files copies** ki shakal mein wapas aati hain.
2. **Environment variables** (programs ke padhne wali named settings) aur **temporary files kho jati hain.**
3. **Harness ki working copy bhi kho jati hai**, backend se **dobara banti** hai.

> **Practical tip:** Chhota break sirf **pause** ho sakta hai, lekin phir bhi **scripts ko check karna chahiye ke unhe kya chahiye aur wo install kar lein.** **Projects** ye aadat product mein daal dete hain.

## Stateful Sessions on a Stateless Model
- **Model stateless**, lekin **session stateful** (yaad rakhta hai).
- **Harness** har call ka **context banata** hai aur calls ke beech **transcript, files, packages aur tool results** rakhta hai.
- **Compact** = context bahut bada ho jaye to **purane hisse ki jagah chhota summary**. Examine ka session **80% full** hone par **khud compact** hone par set tha.
- **Prompt caching** model ko **dohraya hua context tez process** karne deta hai, lekin **ye memory nahi** hai.
- **Developers apne agents** API ya **Agent SDK** se banayein to **state unka apna code** rakhta hai.

### Kaun Si Layer Kitni Der State Rakhti Hai
| Layer | Kitni der |
|---|---|
| **Ek model call** | **Bilkul nahi** (calls ke beech kuch nahi) |
| **Harness aur VM** | **Chhoti**: session khatam ya VM replace hone tak |
| **Backend conversation** | **Lambi**: account mein saved |
| **Outside stores** | **Sabse lambi**: **jab tak aap rakhein**. **Isi layer ke liye design karo** |

## Sources (Pakki Baatein)
| Baat | Source |
|---|---|
| Cowork cloud mein, chat aur Cowork combined | Claude Help Center, 17 Nov 2026 |
| Delete ke liye explicit permission, cloud environment **sirf us session ke liye** aur **session khatam hone par remove** | **Use Claude Cowork safely**, 19 Nov 2026 |
| Firecracker, idle rule, shared storage | **Unified Claude Security Best Practices v1.3.6** (7 Nov 2026) |
| Code idle pause aur restore | Claude Code Docs: **Configure cloud environments**, **Use Claude Code in the cloud** |
| Team aur Enterprise: **do jagah** chalte hain; **"Run Cowork in the cloud"** Team par **default on**, Enterprise par **default off** | Anthropic support |
| **6 Oct 2026**: Pro, Max, Ultra par naye Cowork tasks cloud mein | Claude Help Center, 19 Nov 2026 |
| Desktop VM shell commands | Anthropic, **Network access for shell commands** |
| Desktop workspace inspection | Panaversity, **16 Nov 2026** (Mac, ek connected folder). Anthropic **machine sizes, folder paths, tool names ya staging limits publish nahi karta** |

## Quiz Answer
**Python demo mein session interrupt aur resume hone par kya hua?**
**C: File sirf read-only copy ki shakal mein wapas aayi, jo replaced workspace ka ishaara hai.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **VM kya hai** | **Scratch space**, session khatam = **destroy** |
| **Zaroori cheez kahan rakho** | **Delivered file, artifact, Drive, repository** |
| **Cloud sandbox** | **Har session ka apna**, Firecracker microVM, network **proxy + allowlist** |
| **Desktop workspace** | **Aapke computer par alag Linux VM** (Team/Enterprise local, ya 6 Oct 2026 se pehle ke tasks) |
| **Files crossing** | **Stage** (desktop → cloud), **Commit** (cloud → desktop), **shared disk nahi** |
| **Idle: Claude Code** | **Kuch minute → pause**, agla message **same VM restore**, baad mein **reclaim** |
| **Idle: Cowork cloud** | **~5 min → snapshot + teardown**, **fresh VM**, **30 din baad expire** |
| **Chat history** | **Account/backend par**, harness ki copy dobara banti hai |
| **Replace par kho jata hai** | **Env variables, temp files, harness ki working copy** |
| **Compact** | **80% full** par context ka **summary** |
| **Design kis layer ke liye** | **Outside stores** (sabse lambi umar) |

## One-Line Takeaway
> **Claude ki VM ek udhaar ki scratch desk hai jo idle hone par pause ya replace aur session khatam hone par destroy ho jati hai, chat history account par safe rehti hai lekin env variables aur temp files kho jate hain, isliye jo ahem hai wo delivered file, artifact, Drive ya repository (outside stores) mein rakho aur scripts ko hamesha nayi VM ke liye taiyar rakho.**

Agla page **Cloud environments and self-hosted runners** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.