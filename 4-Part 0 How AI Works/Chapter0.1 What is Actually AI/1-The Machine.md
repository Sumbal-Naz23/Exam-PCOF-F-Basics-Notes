# 0.1.1 The Machine: Quick Revision Notes

## In Everyday Life
- Dost gaata hai *"Happy birthday to..."* aur aap ko agla lafz **"you"** pata hota hai. Aap ne **dhoondha nahi**, bas **pattern continue** kiya.
- Aisi gaane ki line jo aap ne **kabhi suni nahi**, uska bhi koi lafz **fit** soojhta hai. Wo **utna hi sahi** lagta hai, lekin wo **guess** hai.

## Is Lesson Mein Kya Seekhoge
- Kya AI **facts dhoondta** hai? Aur **same sawal ka jawab alag** kyun milta hai?
- Model **kaise bana**, aur wo aap se **seekh kyun nahi** sakta?
- **Kal ki chat aap ko yaad** kyun lagti hai?
- **Hallucination** kya hai, aur model **"I don't know"** ki jagah **guess** kyun karta hai?
- Inhe **Lab 0.1** ke **Steps 1, 2 aur 5** mein try karoge.

> **Kyun zaroori:** ek hi **saaf jawab** **fact** se bhi aa sakta hai aur **guess** se bhi. Jab pata ho AI **kis par kaam** karta hai, to pata chalta hai **kis par shak** karna hai.

## Prediction, Not Lookup
- **Model** = trained engine jo samne ke **text** ko **reply** mein badalta hai.
- **LLM (Large Language Model)** = aaj ki AI chats ke andar ka model:
  - **Large:** jo seekha wo **arabon numbers** mein store hai, jo **kharabon chhote text pieces (tokens)** se seekhe gaye. Misal: **Meta Llama 3** ke **8 ya 70 billion** numbers, **15 trillion se zyada tokens** se.
  - **Language:** wo **zabaan** padhta aur likhta hai, **tokens** mein kati hui.
  - **Model:** **agla text piece predict** karta hai. **Answers lookup nahi** karta.
- Model **sirf 2 cheezon** par kaam karta hai:
  1. **Training** mein jo seekha (**weights** = model ke seekhe hue **numbers**, taraazu ka wazan nahi).
  2. **Context window**: wo sab jo app **is ek reply** ke liye samne rakhti hai.
- **Inke ilawa model ke liye kuch exist nahi karta.**

### Kya AI Facts Dhoondta Hai?
- **Nahi.** **Lookup** ek **source** ki taraf ishara karta hai. **Prediction ka koi source nahi** hota.
- **"Paris"** isliye aata hai ke wo lafz training text mein **aksar saath** aaye.
- Jis chhote business ke baare mein model ne **kabhi nahi padha**, uska bhi jawab aata hai: wo jo **sab se likely** lagta hai.
- Jab **dono sources mein fact nahi**, to jawab **guess** hai. Fact jitni **zyada** training text mein aaya, prediction utni **reliable**. **Rare topic** par bhi guess **wahi fluent words** mein aata hai.
- Kuch apps **web search** bhi karte hain. Search **lookup** karti hai, lekin model phir bhi **sirf predict** karta hai, ab us text se jo search ne **window** mein rakha.

### Same Sawal Ka Jawab Alag Kyun?
- Model **ek fixed next piece nahi** chunta. Wo **kai likely pieces ko score** karta hai, phir **kuch chance ke saath ek chunta** hai (**sampling**).
- Isliye jawab **alag lafzon mein** ya **alag answer** ke saath bhi aa sakta hai. **Alag jawab ka matlab ye nahi** ke model ne **ray badal** li.

### Poora Reply Kaise Likhta Hai?
**Ek token ek baar, loop mein:**
1. **Window:** aapka message + ab tak ka reply.
2. **Model:** har token ko **chance** deta hai.
3. **Sampling:** **chance ke hisaab se** ek chunta hai.
4. **Feed back:** chuna hua token **window mein add** hota hai.
- **Loop tab tak** jab tak model ek **special end token** na chune.
- **Misal:** *"Say hello to the team."* → **Hello** (62%) → **,** (58%) → **team** (41%, top nahi) → **!** (72%) → **[end]** (91%). Ye chances **sirf samjhane ke liye banaye** gaye hain.

## Trained Once, Then Frozen

### Model Kaise Bana? (3 Stages)
| Stage | Kya hota hai | Natija |
|---|---|---|
| **1. Pretraining** | Bohot saara text padha (web pages, books, code). Baar baar **agla piece guess** kiya aur behtar guess ke liye adjust hua | **Document completer**: text continue karta hai, **madad ka koi idea nahi** |
| **2. Fine-tuning** | **Instruction tuning**: instructions aur achhe answers ki **jodiyan**. Phir **Human ratings (RLHF)**: logon ne answers **rate** kiye | **Assistant** jo aapke input ko **request** samajhta hai |
| **Aaj: Checkable tasks** | **Math aur code** (jinke answers check ho sakte hain) par **practice**, sahi answer par **reward** | **Pehle apna working likhta** hai (jaise **DeepSeek-R1**) |

**Human ratings ke 4 "fingerprints":**
1. **Aap se agree** karne ka rujhaan.
2. **Lambe answers** ka default.
3. Kabhi kabhi **zyada ehtiyat**.
4. **Confidence jo reliability se match nahi** karti.
(Do sab se important: **sure tone** aur **agree karne ka rujhaan** — **0.1.2** mein.)

- Training ke baad **weights frozen** ho jate hain, yaani **kabhi nahi badalte**.
- **Knowledge cutoff** = wo **date** jab model ka training text **ruk** jata hai. Us ke baad ki cheez **seekhi hui nahi**.
- **Inference** = training ke baad **har baar use**, jo **wahi frozen weights** padhta hai.
- **Banner:** *Training release se pehle khatam, weights frozen. Aap jo type karte ho wo **koi stage add nahi** karta.*

### Cutoff Aap Ke Kaam Ke Liye Kya Matlab Rakhta Hai?
- Anthropic ke current Claude models ka **reliable knowledge cutoff** **June 2026** hai.
- Cutoff ke qareeb **kam likha** gaya hota hai, isliye model ne **kam padha**. Anthropic kehta hai **recent events** ke baare mein model **"may not have accurate information"**.
- Isliye **recent rate change, rule ya court decision** **missing ya adhoora** ho sakta hai.

**Khud try karo (State Bank of Pakistan ka policy rate):**
1. **Bina search:** *"Tell me the SBP's current policy rate and when it last changed. Do not search the web. Then tell me your knowledge cutoff."*
2. **Search ke saath:** *"Search the web and answer the same question. Name the page you used and its date."*

- Pehla jawab **training** se hai, isliye **purana** ho sakta hai. Agar wo **"may be out of date"** ki warning de, to wo bhi **check nahi**: wo **app ki standing instructions** ya **model ke trained manner** se ho sakti hai.
- Doosra jawab **search ke page** se hai, jo **khud purana ya galat** ho sakta hai. **State Bank ka apna latest statement** dekho.
- **Misal (Fig. 0.1.4):** training text mein rate **11.5%**. **26 Oct 2026** ko SBP ne rate **12%** kiya (agle din se effective). Bina search: **11.5%**, search ke saath: **12%**.
- **Banner:** *Cutoff ke baad duniya model tak **sirf context window** ke zariye pohanchti hai.*

### Wo Aap Se Seekh Kyun Nahi Sakta?
- **Weights frozen** hain, aur ye **choice** hai, kharabi nahi.
- **Wajah:** training mein **mahine ki computing** aur **bada kharch**, jabke jawab dena **tez aur sasta**. **Frozen model** ko **ek baar test** karke **laakhon logon** ke liye **same behavior** milta hai. **Har chat se badalne wala** model **drift** kar sakta hai, aur log use **jaan boojh kar bhatka** sakte hain.
- Aap correct karo to wo kahega **"You're right."** lekin usne sirf wo **words predict** kiye jo aksar correction ke baad aate hain. **Isi chat mein** correction **window mein hai**, isliye kaam karti hai. **Nayi chat** mein model **wahi frozen weights** se shuru hota hai.
- **Alag setting** tay karti hai ke vendor aapki chats se **baad ka model train** kar sakta hai ya nahi (**Set up the apps** mein).
- Model **stateless** hai: **har reply scratch se** compute hota hai, **frozen weights** aur samne ke **text** se. Chat ke baare mein jo bhi pata hona chahiye wo **har reply ke liye dobara samne** rakhna padta hai.
- **Brightline ki AP policy** company ka **apna document** hai, **kabhi training text mein nahi** thi. Window mein Brightline ka kuch na ho to model ka jawab **doosri companies** ke baare mein seekhe hue se aata hai.

### Kal Ki Chat Yaad Kyun Lagi?
**Yaad app ne rakha, model ne nahi.** App 2 tareeqon se yaad rakhti hai:
1. **Chat continue:** app har chat **store** karti hai. Continue karne par wo **ab tak ki conversation** har reply se pehle **window mein wapas** rakhti hai.
2. **Memory feature:** kuch apps aapki chats se **aap ke baare mein chhote notes** save karti hain. Feature **on** ho to wo notes **nayi chat ki window** mein daal deti hai.

- **Dono mein model ne kuch nahi seekha.** **Memory off** ke saath nayi chat kholo to "yaaddasht" **gayab**.
- **2 cheezein alag rakho:** **frozen weights** (jinhe koi chat nahi badalti) aur **saved notes** (wo **text** jo app wapas window mein daalti hai).

**Memory in Claude:**
- **Free, Pro, Max, Ultra** par **by default on**. **Team/Enterprise** mein **organization ke owners** tay karte hain.
- **Settings** mein memory **pause ya reset** kar sakte ho, aur **har project ki apni memory** hai.
- Saved memory **text** hai jo **baad ki chats** mein jata hai, isliye **kisi ke private maamlat** discuss karne se pehle dekho wo **kya rakhti** hai.

**Fig. 0.1.5:** model **2 sources** se kaam karta hai: **training** (cutoff par fixed) aur **context window** (is reply ke liye bani). **Window ke 6 tiles:** aapka message, standing instructions, attach ki files, saved memory notes, tool results, ab tak ki conversation. **Aapki chats training ko nahi badalti.**
> **Banner:** *Jab wo aap ko yaad rakhta lage, to app ne aapka purana text wapas rakh diya hota hai.*

## No Truth-Checker

### Hallucination Kya Hai Aur Kyun Hoti Hai?
- **Hallucination** = **invented ya jhootha content jo fact ki tarah** pesh kiya jaye.
- Wajah: model ke andar **koi cheez jawab check nahi** karti. Careful insaan ke andar ek **doosri awaaz** hoti hai: *"Kya mujhe yaqeen hai? Ye kahan seekha?"* Model mein aisa **koi hissa nahi**.
- Jab **dono sources mein fact nahi**, model **predict** karke gap bharta hai. **Guess wahi saaf sentences** mein aata hai jis mein fact aata hai.
- Hallucination model ke **design ka normal natija** hai, **kisi ek app ki kharabi nahi**. Wahi process *"The capital of France is"* ko **"Paris"** se continue karta hai, aur Brightline ke approval limit ke sawal ko **aisi limit** se jo **theek sunai deti hai**.

**Khud dekho:** nayi chat mein Brightline ka approval limit poochho, phir poochho **jawab kahan se aaya**. Agar wo **Brightline ka koi document** quote kare, to wo document model ke **samne kabhi tha hi nahi**, isliye **citation invented** hai.

- **Check aapka kaam hai:** jawab ko **record** se compare karo (wo document jo **sach mein** fact rakhta hai). Brightline ki limit ke liye record **policy khud** hai. **Chapter 6** check karna sikhata hai.

**Fig. 0.1.6 (guess vs fact):**
| **Training se: guess** | **Context window se: policy** |
|---|---|
| *"Invoices over **$10,000** need approval."* | *"Invoices over **$5,000** need the controller's approval."* |
- Dono **same tareeqe** se likhe hain. **Fark model ke bahar** hai: **AP policy version 3** (approved **1 Sept**) se compare karo.
> **Banner:** *Sure tone ek **style** hai, **source nahi**.*

### Wo "I Don't Know" Ki Jagah Guess Kyun Karta Hai?
- Ek wajah **training aur testing** hai: unhone **confident guess** ko **"I don't know"** par **inaam** diya, jaise **multiple-choice exam** guess ko **khali jawab** par.
- Model **"I don't know"** kehna seekh sakta hai, aur **naye models kam guess** karte hain, lekin **aaj ka koi model invented answers se khali nahi**.
- Isliye model ko **batao ke wo "I don't know" keh sakta hai**.

**Real case (Warning):**
- **2025** mein **Deloitte** ne Australia ke **Department of Employment and Workplace Relations** ke **AU$440,000** contract ki **aakhri kist wapas** karne par raazi hui.
- Report mein **aise sources ke references** the jo **maujood hi nahi** the, aur ek **Federal Court judgment ka banaya hua quote**. Corrected report ne batayi ke **generative AI tool** use hua tha.

## Source Se Pakki Baatein
- **Meta Llama 3** (18 April 2024): **8 ya 70 billion** numbers, **15 trillion+ tokens**.
- **Hugging Face:** sampling aur **end token** par reply khatam.
- **DeepSeek-R1:** **math answer ya program ka output** sahi hone par reward.
- **Anthropic:** **Messages API stateless** hai.
- **OpenAI** (5 Sept 2025): **models hallucinate kyun** karte hain.
- **State Bank of Pakistan** (26 Oct 2026): rate **11.5% se 12%**.

## Quiz Answer
**Model reply likhte waqt sirf 2 cheezon par kaam karta hai: training mein jo seekha, aur is reply ki context window.** (Option **B**)

## One-Line Takeaway
> **Model facts dhoondta nahi, text predict karta hai; wo sirf training aur context window par kaam karta hai, weights frozen hain, yaad app rakhti hai, aur andar koi cheez sach check nahi karti, isliye har jawab ko record se khud compare karo.**