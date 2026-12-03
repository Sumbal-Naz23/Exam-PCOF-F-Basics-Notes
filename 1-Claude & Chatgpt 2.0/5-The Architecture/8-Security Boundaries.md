# Security Boundaries: Quick Revision Notes

## Containment Is Not Authority (Sabse Ahem Hissa)
Ye *Staying safe* ke **locked office** aur **second signature** ka engineers ki zubaan mein bayan hai.

| | **Containment boundary** | **Authority boundary** |
|---|---|---|
| **Kya hai** | **VM** | **Permissions, connector scopes, approvals** |
| **Kya karta hai** | Limit karta hai ke **action kahan chal sakta hai** aur **kya tak pahunch sakta hai** | Tay karta hai ke **action allowed hai ya nahi** |

- **Connector ka scope** = un cheezon ki list jo wo **kar sakta hai.**

> **Sandbox nuqsan ko contain karta hai, lekin ye tay nahi karta ke agent kya kar sakta hai.**

**Figure ka flow:**
1. **Untrusted content** (jis mein **chhupi hui instructions** ho sakti hain) model ke **tool call** tak pahunchta hai.
2. Call **containment** se guzarti hai (**VM, egress proxy, koi connector tokens nahi**): ye **reach limit** karta hai, **permission nahi deta.**
3. Phir **authority** (permissions, scopes, approvals) faisla karti hai.
4. **Allowed calls** ka **asar** hota hai. **Baaki ruk jati hain ya insaan se puchti hain.**

- Anthropic apne cloud controls ko bhi **containment** kehta hai: *"are designed to contain a prompt-injected or otherwise compromised agent".*
- **Project ke andar bhi yahi taqseem:** project coordinator ko di gayi instructions **save hoti hain lekin enforce nahi**, aur **har thread approval sirf apne andar** maangta hai.
- Note: baaki page **builders ke liye**, pehli baar skip kar sakte ho.

## The Controls Around a Session

| Control | Kya karta hai | Basis |
|---|---|---|
| **Egress proxy** | **Gatekeeper jo VM se nikalne wali har cheez check karta hai.** **Saari outbound traffic Anthropic ke egress proxy** se guzarti hai jo **allowlist** enforce karta hai. Jo addresses **machine ya uske aas paas ke network** ki taraf wapas jaate hain wo **block**. **Enterprise plan par conversation ke task** mein network access **default off**. Claude Code environments **apna level** khud set karte hain | Vendor-documented. **Proxy aur allowlist observed** |
| **Credentials** | **Aapki apps ki keys VM ke bahar.** **Connector authorization tokens sandbox mein kabhi nahi aate**; Anthropic ka **connector proxy** unhe add karta hai. VM ke paas **do short-lived tokens**: ek **model requests** ke liye, ek **file upload** ke liye. VM ka code unhe **padh** sakta hai lekin wo **connectors call nahi kar sakte**. **Kuch ghanton mein expire** | Vendor-documented. **Session tak limited token environment mein observed** |
| **Aapka computer** | **Claude sirf app ke zariye, sirf aapke diye folders tak.** **Desktop app ke zariye, jab online ho, outbound connection se.** Folder: **read-only**, **read-write bina delete (default)**, ya **read-write with delete** (agar aap us session ke liye allow karo) | Vendor-documented |
| **Desktop workspace ka network** | **Aap tay karte ho aapke computer ki VM kya tak pahunche.** **Settings > Capabilities** mein, ya **admin organization ke liye.** | Vendor-documented |
| **Approvals** | **Claude VM ke bahar action se pehle puchta hai.** | Vendor-documented |

### Desktop Workspace Network Ke Levels
| Level | Kya tak pahunchta hai |
|---|---|
| **Egress off** | **Sirf Anthropic hosts** |
| **Package managers only** | **Package registries** (jahan se programs download hote hain) aur **`github.com`, sirf download**. **Code bahar bhejna (push ya publish) block** |
| **All domains** | **Koi bhi host** |

- Anthropic: ye limits **"aren't a security boundary"**, isliye **sirf inhi par bharosa mat karo** data VM mein rakhne ke liye.

### Approvals Ki Detail
- **Cloud VM ke andar shell aur file ka kaam approval nahi maangta.**
- Claude **puchta** hai: **jis connector call ki standing approval nahi** us se pehle, aur **linked computer use karne se pehle.**
- **Auto mode** mein in connector calls par **classifier** (doosra AI model) faisla karta hai, aur **classifier fail ho to call block.**
- **Scheduled tasks** ke apne approval rules (*Scheduled tasks* page).

**Aur:**
- Har cloud session **apne sandbox** mein akela kaam karta hai.
- **Network secrets aur GitHub proxy** (jo **API key aur GitHub sign-in VM ke bahar** rakhte hain): *Cloud environments* page.
- **Tour** ye allowlist aur keys **user ki taraf se** batata hai (*Where the work actually runs*).

## The Controls an Organization Adds
- **Enterprise organization** mein **administrators** har session ke around **aur controls** set karte hain. Learner ko configure karne ki zaroorat nahi, lekin **pata hona chahiye ke wo hain.**
- Ye shamil hain:
  - **Session content ka record** company ke security tools ke liye
  - **Har prompt aur tool call par filter**
  - **Data kahan store ho** ke rules
- Poori list: *Appendix: runtime details*.

## Risks Jo Sirf Isolation Door Nahi Karta

| Risk | Detail | Kya karein |
|---|---|---|
| **Prompt injection** | **Web pages, files, emails aur tool results** mein **chhupi hui instructions** ho sakti hain. Agent **apni permissions ke andar** un par **amal** kar sakta hai | Is content ko **data** maano, **instructions nahi.** **Payments, sends aur deletes ke liye approval** zaroori karo |
| **Workspace mein secrets** | Sandbox ka **koi bhi code uski files aur environment variables padh** sakta hai | **Long-lived key session mein paste mat karo.** **Connector** use karo (uska **token sandbox ke bahar**) |
| **Local access reach badhata hai** | **Computer link karna agent ko us computer ki har cheez tak** pahunchata hai | **Kam se kam folders** do jitne task ko chahiye |
| **Isolation perfect nahi** | Sandboxes **asar kam** karte hain lekin **escape bugs** (jo code ko sandbox se bahar nikalne dein) ko **rule out nahi** karte | **Aise design karo jaise session compromise ho sakta hai.** **Least privilege** (sirf utna access jitna job ko chahiye), **short-lived tokens**, aur **audit logs** (record ke **kis ne kya kiya**) |

## Sources
- **Unified Claude Security Best Practices v1.3.6** (7 Nov 2026), Claude Enterprise administrators ke liye, verified **21 Nov 2026**: egress proxy, credentials, computer access, approvals, organization controls.
- **Network access for shell commands**, Anthropic (verified **16 Nov 2026**): desktop workspace ke network levels.

## Quiz Answer
**Containment aur authority mein kya farq hai?**
**B: Containment reach limit karta hai. Authority tay karti hai kya allowed hai.**

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Containment** | **VM, egress proxy, koi connector tokens nahi**: **reach limit**, permission nahi |
| **Authority** | **Permissions, connector scopes, approvals**: **allowed ya nahi** |
| **Egress proxy** | **Saari outbound traffic**, allowlist enforce, **internal addresses block** |
| **Credentials** | **Connector tokens sandbox ke bahar** (connector proxy add karta hai); VM ke **2 short-lived tokens** connectors call nahi kar sakte |
| **Aapka computer** | **App ke zariye, sirf diye folders**: read-only / read-write (default, bina delete) / read-write with delete |
| **Desktop network** | **Egress off / Package managers only (download-only) / All domains**: **security boundary nahi** |
| **Approvals** | **Cloud VM ke andar shell/file: nahi puchta.** **Connector call (standing approval nahi) aur linked computer: puchta.** Auto mode mein **classifier**, fail = **block** |
| **Prompt injection** | Content = **data**, instructions nahi. **Payments, sends, deletes par approval** |
| **Secrets** | **Long-lived key session mein nahi**, connector use karo |
| **Local access** | **Kam se kam folders** |
| **Escape bugs** | **Least privilege, short-lived tokens, audit logs** |

## One-Line Takeaway
> **Sandbox (containment) sirf nuqsan ko contain karta hai aur reach limit karta hai, lekin ye tay nahi karta ke agent kya kar sakta hai: wo authority (permissions, scopes, approvals) ka kaam hai, isliye web content ko data samjho, secrets connectors mein rakho, kam se kam folders aur kam se kam privilege do, aur aise design karo jaise session compromise ho sakta hai.**

Agla page **Worked example: Brightline's payment run as a business AI Worker** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.