---

# PART D: Lesson 0.2.3, A Copy You Can Check

## The Point
- **Misal:** Print shop par aap **order form** bharte ho: size, paper, kitni copies, kab chahiye. Kaam ready ho to aap use **form se line by line check** karte ho. Form **chhota** hai, aur har line wo cheez hai jo **tayyar kaam mein honi** chahiye.
- **Sawal:** Aisi copy ki request kaise likhein jo **har line rakhe**?
- **Fayda:** **Vague request** se bani copy wo line **gira** sakti hai jo aap ko chahiye thi. **Chhoti request jis mein har cheez ki ek line** ho, aap ko copy **ek minute mein check** karne deti hai.

## Key Terms
| Word | Matlab |
|---|---|
| **Specification** | Aisi **request jo markdown page ki tarah likhi** ho, jis mein copy ko **rakhne wali har cheez ki ek line** ho |
| **AP (accounts payable)** | Company ka **wo office jo vendors ko payments** karta hai |
| **Controller** | Brightline mein **Dave**, jo payments approve karta hai |

## Brightline Ke AP Notes Ke Saath Ek Subah

**Original notes (kai logon ne waqt ke saath likhe):**
- Vendors ko **hafte mein ek baar, Friday** ko pay karte hain.
- **$5,000 se upar** ki cheez **Dave ki approval** ke baghair pay nahi hoti.
- Dave **agle saal limit $10,000** karne ka soch raha hai.
- Vendor **email se nayi bank details** bheje to **us email ka reply** kar ke confirm karo, phir record update karo.
- **Canadian dollars** wale invoice ka kya karna hai, **abhi kisi ko nahi pata**.

**Asal policy (AP policy version 3, Dave ne approve ki):**
| Line | Rule |
|---|---|
| **4.1** | **$5,000.00 se upar** ke invoices ko **controller ki approval** chahiye, payment se pehle |
| **4.3** | Controller **har weekly payment run ko poora** approve karta hai, **4.1 ke ilawa** |
| **5.1** | **Email ki wajah se vendor ki bank details kabhi mat badlo.** Vendor record mein **pehle se maujood phone number par call back** karo |

**Timeline:**
| Waqt | Kya hua |
|---|---|
| **9:00** | Nayi chat mein notes paste karke approval limit poochi. Jawab **sure** lagta hai, lekin paragraph mein **kuch nahi batata** ke **rule kaunsa** hai aur **Dave ka idea kaunsa** |
| **9:04** | **Rules, Remarks, Open questions** ke neeche markdown maanga. Ab **har line ki jagah** nazar aati hai. **$10,000** wali line **Remarks** mein hai (jahan honi chahiye). Ye wahi **galat limit** hai jo 0.1 mein thi, lekin ab **colleague ke note** se aayi, training se nahi. **Bank-details line Rules mein** hai, do neat steps ki tarah |
| **9:08** | **Policy attach** karke **har rule check** kiya. Bank-details rule **line 5.1 ka ulta** nikla. **Policy approved hai, notes nahi**, isliye **line 5.1 ke lafz** rule ki jagah aaye |
| **9:10** | "Anything over $5,000" wapas **"Payments over $5,000"** ban kar aaya. To **line 4.1 ke apne lafz** maange: **"Invoices over $5,000.00"**, saath **"(policy 4.1)"** |
| **9:12** | Line 4.3 **"every weekly payment run"** kehti hai, lekin in lines mein **Friday ka zikr nahi** jo notes dete hain. To **din Open questions** mein gaya, **Canadian dollars** wali line ke saath. Page **brightline-ap-notes.md** ke naam se save kiya |
| **9:14** | Dono vendors ko **page aur chhoti request** di, ek **web page** ke liye jo Dave **AP team** se share kar sake. **Har web page ko brightline-ap-notes.md se check** kiya. **Ek ne open question chhod di**, to usse **dobara** banwaya |
| **9:20** | **Nayi chat** mein **brightline-ap-notes.md attach** karke poochha ke **$7,800 invoice** ko Dave ki approval chahiye? Jawab **"yes"**, **policy 4.1** ka naam ke saath. **Canadian dollars** poocha to jawab ne kaha **notes ise khula chhodte hain** |

> **Note:** Abhi **kisi ne page approve nahi kiya**. Company aisa page kaise approve karti hai ye **Chapter 8** mein hai.

## Aisi Request Jis Se Copy Check Ho

### Copy ko har line rakhne ke liye kaise kaho?
- **Short specification** se: ek **markdown page**, jis mein **copy ko rakhne wali har cheez ki ek line** ho.

**Dave ke web page ke liye 5 lines:**
> **Title:** A web page from brightline-ap-notes.md
> 1. **Every rule**, in its own words, with its policy line.
> 2. **The open questions**, under their own heading.
> 3. **No remarks.**
> 4. **Nothing that is not on the page.**
> 5. **Easy to read on a phone.**

**Kaise kaam karti hai:**
- **Har line = ek cheez jo copy aane par aap check** karte ho.
- **9:14 par** wo copy jis mein open question nahi thi, **doosri line par fail** hui.
- **Vague line**, jaise **"make it look good"**, **kisi kaam ki nahi**. Use **check nahi** kar sakte, isliye **buri copy bhi pass** ho jati hai.

## Is Book Ki Working Files Markdown Kyun Hain?
- Kyunke har file **baar baar padhi** jati hai, **insaanon aur AIs** dono se, aur **line by line check** hoti hai.
- Ye sab **markdown pages** hain:
  - **Chapter 5** ke **briefs**
  - **Chapter 6** ke **Review Contracts**
  - **Chapter 8** ke **records**
  - Book ki **lab files aur answer keys**
- **Book khud markdown mein likhi** gayi hai.

## Is Lesson Ke Baad Aap Kar Sakte Ho
1. Notes ko **Rules, Remarks, Open questions** mein baantna.
2. **Har rule ko approved policy se check** karna, aur **galat rule ki jagah policy ke lafz** rakhna.
3. Rule ke saath **source line ("(policy 4.1)")** likhwana.
4. **Jo tay na ho** use **Open questions** mein rakhna, aur page ko **.md file** ki tarah save karna.
5. Copy ke liye **5 line ki checkable specification** likhna.

## Quiz Ka Ek Sawal (Yaad Rakhne Ke Liye)
- **Sawal:** Page neat hone ke baad bhi har rule ko policy se kyun check kiya?
- **Jawab:** **C: Page ne har line ki jagah dikhai, uska sach nahi.**

## Lesson Ka One-Line Takeaway
> **Copy ke liye chhoti specification likho jis mein har cheez ki ek checkable line ho (har rule + policy line, open questions alag, remarks nahi, kuch extra nahi). Neat page sirf jagah dikhata hai, sach nahi, isliye har rule approved source se check karo.**