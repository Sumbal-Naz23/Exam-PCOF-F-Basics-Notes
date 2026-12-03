---

# PART B: Lesson 0.2.1, Markdown Going In

## The Point
- **Misal:** Recipe card mein **title, ingredients ki list aur numbered steps** hote hain. Dost ko poochna nahi parta ke kaunsi line ingredient hai aur kaunsi step. **Shape ye kaam karti hai.** Lekin card par **"2 cup namak"** likha ho to dost **2 cup namak** daal dega. **Shape galti ko dekhna aasan banati hai, aur follow karna bhi.**
- **Sawal:** Markdown kya hai, AI kab likhta hai, notes ko kaunsi shape dein, aur **neat page phir bhi galat** kyun ho sakta hai?
- **Fayda:** **Saaf shape wale notes** par jawab behtar aate hain, kyunke AI ko **andaza nahi lagana** parta ke kaunsi line kya hai.

## Key Terms
| Word | Matlab |
|---|---|
| **Markdown** | **Plain text** jis mein page ki **shape ke chand marks** hote hain |
| **Code block** | Aisa **box** jo text ko **bilkul waisa dikhata** hai jaisa likha gaya, **marks samet** |
| **Neat page** | Wo page jo app **marks se banati** hai |

## Marks Jo App Page Banati Hai
| Cheez | Mark |
|---|---|
| **Heading** | **#** signs |
| **Bullet point** | **Dash (-)** |
| **Bold** | **Stars** |

- **Plain sentence** bhi markdown hai, bas us mein **marks nahi** hote.
- **Dono vendors ki apps** reply ko in marks se format karti hain, aur app unhein **headings aur lists** bana deti hai.
- OpenAI ki ek setting ka naam hi **"Use more markdown"** hai (zyada headings, lists, tables).
- **Marks khud dekhne ka tareeqa:** AI se page **code block mein** maango.

> **Banner: Model marks likhta hai. App unhein draw karti hai.**

**Do views (ek hi page):**
| Aap chat mein kya dekhte ho | Model ne asal mein kya likha |
|---|---|
| **Bold heading "Rules"**, neeche 2 bullet points. **"Remarks"** ke neeche 1 bullet. **"Open questions"** ke neeche 1 bullet | **## Rules**, do lines jo **"- "** se shuru, **## Remarks**, ek **"- "** line, **## Open questions**, ek **"- "** line |

## AI Ko Notes Saaf Shape Mein Kyun Dein
- **Paragraph chhupa deta hai** ke kaunsi line **rule** hai aur kaunsi **remark**, ya kaunsa number kis se juda hai.
- Jahan **shape missing** ho, model use **training se andaza** lagata hai (guess).
- **Headings, lists ya "Rules:" jaise labels** shape ko **text mein** daal dete hain, jahan model use **padhta** hai.
- Marks model tak **text (tokens)** ki tarah pahunchte hain, **aas paas ke lafzon** ki tarah (0.1.2 mein dekha tha).

**Vendors ki apni guides bhi yahi kehti hain:**
- **Anthropic:** prompt ke **har hisse ko mark** karne se model **kam galtiyon** se padhta hai.
- **OpenAI:** **headings aur lists** prompt ke sections batate hain, aur **doosre marks** dikhate hain ke document **kahan shuru aur khatam** hota hai.

## Kaunsi Shape Maango, Aur Isse Kya Check Hota Hai
| Shape | Kab maango | Kya check kar sakte ho |
|---|---|---|
| **Headings** | Notes ke **hisse** hon, jaise Rules aur Remarks | Har line **sahi heading ke neeche** hai |
| **List** | **Kai items** hon, jaise rules ya steps | Har item **ek hi baat** kehta hai |
| **Table** | Facts **saath jurte** hon, jaise invoice aur uski amount | Har value **apni row aur column** mein hai |
| **Quote (lafz ba lafz)** | **Source ke exact lafz** chahiye | Quote **source se match** karta hai |
| **Har rule ke baad source** | Rule kisi **policy** se aaya ho | Har rule apni **line ka naam** batata hai, jaise **"(policy 4.1)"** |

**Marks ke peeche:** Heading ke aage **##**, list item ke aage **-**. **Lafz ba lafz quote code block mein** rakho, taake model **quote ka end** aur **aap ki request ka start** pehchan sake.

## Kya Marks Khud Type Karne Parte Hain?
- **Shayad hi.** AI se kaho: **"mere notes markdown mein karo, in headings ke neeche"**, aur wo marks type kar dega.
- **Aap ka kaam:** page **padhna aur check karna**.
- Kabhi **marks khud chahiye** hote hain, **page ko file ki tarah rakhne** ya **kisi doosre AI ko dene** ke liye. **0.2.4** mein dikhaya jayega ke dono vendors marks **copy ya save** kaise karne dete hain.

## Neat Hona Matlab Checked Hona Nahi
- **Neat page sirf utna sahi hai jitni uski lines.**
- Marks model ko batate hain **kaunsi line kya hai**, to wo **shape ka andaza** nahi lagata. Lekin marks **lines ko check nahi karte**.
- **Neat bullet mein galat rule** utni hi **yaqeen se follow** hota hai jitna sahi rule. Wo paragraph ke muqable mein **zyada rule jaisa** bhi lagta hai.

**Isliye neat page aap ke liye bhi hai:**
1. Page par dekho har line **kya ban gayi**: rule, remark ya open question.
2. **Har rule ko uske source se check** karo.
3. Rule ke saath **source ki line** likho, jaise **"(policy 4.1)"**.
4. **Jo cheez kisi source se tay nahi hoti**, use **"Open questions"** ke neeche rakho. Phir model ko **gap dikhta** hai aur wo keh sakta hai ke **ye khula sawal hai**, bajaye **guess se bharne** ke.

> **Banner: Marks batate hain kaunsi line kya hai. Lines sirf aap check kar sakte ho.**

**Figure ka khulasa:**
| Notes ek paragraph mein | Notes ek page ki shape mein |
|---|---|
| Model ko **shape guess** karni parti hai (**training se**) | Model **marks se shape padhta** hai |
| | Phir bhi ek line **"Rules" mein neat** dikhti hai magar **galat** hai (jaise **"wrong: policy 5.1"**) |
| | Aap **AP policy version 3** se **check** karte ho. **Wapas model ko koi arrow nahi** jata, check sirf aap ka hai |

## Is Lesson Ke Baad Aap Kar Sakte Ho
1. Batana ke **model marks likhta hai aur app unhein draw** karti hai.
2. **Code block** se **marks khud dekhna**.
3. Notes ke liye sahi shape chunna: **headings, list, table, quote, ya source ke saath rules**.
4. **Har rule ke saath source line** likhwana, aur **jo tay na ho use "Open questions"** mein rakhna.
5. Samajhna ke **neat page galti ko nahi pakadta**.

## Quiz Ka Ek Sawal (Yaad Rakhne Ke Liye)
- **Sawal:** AI app notes saaf karke **bold headings** dikhati hai. Model ne asal mein kya likha?
- **Jawab:** **C: Plain text jis mein marks hain, jaise heading ke aage ##.**

## Lesson Ka One-Line Takeaway
> **Notes ko saaf shape do (headings, lists, tables, source ke saath rules) taake model andaza na lagaye, lekin neat page ka matlab ye nahi ke wo sahi hai. Har rule ko apne source se khud check karo, aur jo tay na ho use "Open questions" mein rakho.**