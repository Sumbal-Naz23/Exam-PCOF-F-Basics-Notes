# How a Request Flows: Quick Revision Notes

## Is Page Ke Baare Mein
- Ye page **builders ke liye** hai. **Pehli baar padhte waqt** sirf pehla section **"The path of one request"** padho aur aage badh jao.

## Main Point
> Aapka message **app se Anthropic ke servers** tak jata hai. Wahan **harness (organizer program)** usay **model** tak pahunchata hai, aur model jo bhi **maange wo ek udhaar ke computer** par chalata hai.

## The Path of One Request

### 4 Parts (Figure ke mutabiq, do-tarfa arrows se jure)
| # | Part | Kaam |
|---|---|---|
| 1 | **Browser ya app** | Jahan aap type karte ho |
| 2 | **Anthropic backend** | **Sign in** karata hai, message **sahi jagah bhejta** hai, aur **chat history** rakhta hai |
| 3 | **Harness** (Claude Code, **cloud VM mein**) | **Har step par model ko context deta** hai aur tool calls chalata hai |
| 4 | **Stateless model** | Context padhta hai, **text ya tool call** wapas deta hai |

**Harness se tool calls in cheezon tak jate hain:** **VM**, **Anthropic services**, **connected apps**, aur **aapka computer**.

> **Note:** Jis session ko examine kiya gaya, usme **harness VM ke andar** chala. Lekin **dono roles alag alag bhi chal sakte hain.**

### Labels ke saath Baatein
| Label | Baat |
|---|---|
| **[Vendor-documented]** | **Agent = harness + model** milkar. **Cloud sessions** mein agent **Anthropic ke cloud** mein chalta hai, aur **jo code wo chalata hai wo bhi** |
| **[Observed]** | Harness = **Claude Code**. Wo **sandbox mein** chalta hai. Sandbox is tarah set hai ke **model requests Anthropic ke endpoint** par jayein |
| **[Inferred]** | **Backend UI aur harness ke beech** hai. **Harness har step par model ko call** karta hai, model se aaye **tool calls chalata** hai, phir **dobara model ko call** karta hai, **jab tak model final reply na de** |

- **Endpoint** = wo **web address** jo model ki requests receive karta hai.
- **Agent loop** = ye **dohrata hua cycle** (model call → tool run → model call → ... → final reply).

## Evidence: Claude Code VM Ke Andar Chalta Hai
**[Observed]** **9 Nov 2026** ko ek session ke **running programs aur settings** dekhi gayi. **Ye sirf ek session hai**: ye dikhata hai ke aisa setup **maujood hai**, ye nahi ke **har plan ya app** aisa karta hai.

| # | Finding | Matlab |
|---|---|---|
| 1 | **Claude Code VM mein ek running program tha** | VM ke **shell** (jahan commands type hote hain) mein **har command** isi ne shuru ki. Yani **harness khud sandbox mein** baitha tha |
| 2 | **VM ek Firecracker microVM thi** (chhoti VM jo **bohat tez start** hoti hai) | **PID 1** (VM ka sabse pehla chalne wala program) **Firecracker ka start-up program** tha. **Anthropic ab ye document bhi karta hai** |
| 3 | **Model requests `api.anthropic.com` par ja rahi thin** | Ye **requests kahan bheji jati hain** dikhata hai. **Ye saabit nahi karta ke model kahan chalta hai**, kyunke ye nahi batata **kin computers** par jawab bante hain |
| 4 | **VM sirf lagbhag 19 minute se chal rahi thi** | Wahi chat **ek din pehle** bhi use hui thi. Chhota uptime **suggest** karta hai ke **nayi VM** thi. **Lekin saboot nahi**: Anthropic **idle VM save** karke **baad mein dobara start** kar sakta hai, aur dobara start ki hui VM **band rehne ka waqt gin'ti nahi** |

- **Idle rules:** *The sandbox and its state* page mein.
- **Raw values:** *Appendix: reproducing the observations*.

## Chat or a Task?
| Term | Matlab |
|---|---|
| **Agentic work** | AI **kai steps khud** leta hai (jaise tools chalana), **ek reply likhne ke bajaye** |
| **Cowork** | Conversation mein **agentic task**. Anthropic ke pages isay **ab bhi Cowork** kehte hain. **Aapke computer par ya Anthropic ke cloud** mein chal sakta hai |

**[Observed]**
- Session **claude.ai chat se shuru** hua (`SESSION_ORIGIN=claude_ai_chat`).
- Lekin harness ne report kiya ke wo **`remote_cowork`** ke taur par shuru hua.

**[Inferred]** Ye chat Claude ke us hisse par chali jo **lambe tasks cloud mein** chalata hai. Anthropic ke documents isay **"Cowork in the cloud"** kehte hain. **Isi liye Cowork in the cloud ki Anthropic ki description yahan lagu hoti hai.**

**[Vendor-documented]** Anthropic ki security guide:
- Wo **chat aur tasks ke ek ho jane** wale single conversation ko **Unified Claude** kehti hai.
- Is mein chat ko **VM tab milti hai jab task ko kai steps chahiye**, aur **jab zaroorat na ho to VM chhod di jati hai.**
- **Ye faisla Anthropic ki service** karti hai. **User kuch nahi karta, aur model isay shuru nahi kar sakta.**
- Kis ke paas abhi combined experience hai aur guide ke apne alfaaz: *Appendix: runtime details*.

## Sources
| Baat | Source |
|---|---|
| Agent cloud mein, Firecracker, VM save aur restart, Unified Claude | **Unified Claude Security Best Practices**, version **1.3.6**, **7 Nov 2026** (Claude Enterprise admins ke liye likhi gayi; verified **20 Nov 2026**) |
| Inspection | **Panaversity** ka test run **8 Nov 2026**, programs aur settings ka jaiza **9 Nov 2026** |
| Cowork / Code tab | **Claude Code Docs, Desktop application** (verified **20 Nov 2026**) |

## Quiz Answer
**Jis session ko examine kiya, usme Claude Code harness kahan chala?**
**B: Session ki apni Firecracker microVM ke andar.**

*(Baqi options galat: browser tab mein nahi, model chalane wale servers par nahi, aur user ke laptop par nahi.)*

## Quick Revision Table
| Cheez | Yaad rakho |
|---|---|
| **Request ka raasta** | App → **Backend** → **Harness** → **Model** (aur harness se tools: VM, Anthropic services, connected apps, aapka computer) |
| **Backend ka kaam** | Sign in, routing, **chat history** |
| **Harness ka kaam** | Context banana, **model call**, **tools chalana**, dobara call |
| **Agent** | **Harness + model** |
| **Agent loop** | Model call → tool run → model call → ... → **final reply** |
| **Harness kahan** | Observed session mein **VM ke andar** (lekin alag bhi chal sakta hai) |
| **VM kya thi** | **Firecracker microVM**, PID 1 = Firecracker start-up |
| **api.anthropic.com** | Requests **kahan jati hain**, **model kahan chalta hai ye nahi** |
| **Uptime ~19 min** | Nayi VM ka **ishaara**, **saboot nahi** |
| **Cowork** | Chat mein **agentic task** (computer ya cloud par) |
| **Unified Claude** | Chat aur task **ek**; **VM ka faisla Anthropic ki service**, user ya model nahi |

## One-Line Takeaway
> **Aapka message backend se harness (Claude Code) tak jata hai jo VM ke andar baitha hai, harness har step par stateless model ko call karta hai aur uske tool calls VM mein chalata hai jab tak final reply na aaye (agent loop); lekin ye sirf ek observed session hai, saboot hai ke aisa setup maujood hai, ye nahi ke har plan par aisa hai.**

Agla page **Why both vendors chose the same design** hai; uska link bhej do to uske notes bhi isi style mein bana dunga.