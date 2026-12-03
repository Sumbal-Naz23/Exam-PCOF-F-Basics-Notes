# What Happens When You Send a Message

## Main Idea
- Ye page batata hai ke **send** dabane ke baad **parde ke peeche** kya hota hai.
- Misal request: **"Make a chart from this spreadsheet."**

## The 6 Steps
1. **You type the request:** app usay company ke **servers (backend)** ko bhejti hai, jo usay aapki **conversation mein save** karta hai.
2. **The organizer starts:** backend request **organizer (harness)** ko deta hai.
   - Panaversity ne jo **Claude session** examine kiya, usme organizer **borrowed desk par hi** baitha tha. **Doosre products** mein wo kahin aur ho sakta hai.
3. **The consultant thinks:** organizer **model** ko call karta hai aur use **ab tak ki conversation** deta hai (kabhi **purane hisson ki summary** ke saath). Model ek **plan** deta hai, jaise *"file kholo, phir ye Python code chalao"*.
4. **The organizer does the task:** wo code **borrowed desk** par **chalata** hai aur **result** leta hai (shayad **chart** ya **error**).
5. **Back to the consultant:** organizer model ko **dobara call** karta hai. Model pichli call **bhool** chuka hota hai, isliye organizer use **request, pehle ke steps** aur **naya result** deta hai.
6. **Repeat until done:** **steps 3 se 5** tab tak dohrate hain jab tak model kahe **job khatam**. Phir aapko **answer aur chart** dikhta hai.

## Where Does the Model Run?
- **Zaroori point:** **model company ke AI servers** par chalta hai, **desk par nahi**.
- **Desk** wo jagah hai jahan **hands-on kaam** hota hai.

## Word to Know
- **Tool:** wo **action** jo AI le sakta hai, jaise **code chalana, web search, file padhna**. Desk par ek tool.

## Source Se Pakki Baat
- Anthropic kehta hai ke **Cowork cloud sessions** mein **agent loop aur code execution** ek **isolated, temporary sandbox** mein, **Anthropic-managed infrastructure** par chalte hain.
- **Agent loop** = harness ka **step-by-step kaam**.

## One-Line Takeaway
> **Backend save karta hai, harness model ko call karta hai, model plan deta hai, desk par kaam hota hai, aur ye loop tab tak chalta hai jab tak model kahe "done".**