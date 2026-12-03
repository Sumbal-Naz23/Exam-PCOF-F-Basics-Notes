# Brightline's Payment Run, Behind the Screen

## Main Idea
- Maan lo **Brightline** ne apne **Friday payment run** ke brief ko ek **scheduled task** bana diya jo **har Friday subah** chalta hai.
- Ye page 3 **problems** aur unke **solutions** dikhata hai jo job ko **safe** rakhte hain.

## Problem 1: Desk Replace Ho Jaye To?
- **Situation:** desk **invoice 8** check karte waqt **replace** ho jati hai (jaise **crash** ke baad).
- **Risk:** agar AI Worker apne **notes sirf borrowed desk** par rakhta, to **kaam kho** jata.
- **Solution:** task har decision **desk se bahar** ek **progress list** mein **usi waqt** save karta hai jab wo decide karta hai.
- Jab kaam **fresh desk** par dobara shuru hota hai, wo **pehle list padhta** hai. **Invoices 1 se 7** wahan pehle se hain, isliye wo **invoice 8** se shuru karta hai. Sirf **adhoora invoice** dobara check hota hai.

## Problem 2: Pay Karne Ka Faisla Kaun Karta Hai?
- AI Worker sirf **suggest** karta hai.
- **"Ask" invoices** ka faisla **ek person** karta hai.
- **Payment officer** us system se pay karta hai jo **AI Worker ko block** karta hai.
- Isliye **tricked AI Worker** bhi **pay nahi** kar sakta: **words action block nahi karte, permissions karti hain** (**What stays your responsibility** ka Rule 3).

## Problem 3: Payment Do Baar Chali Jaye To?
- **Situation:** payment officer payment bhejte waqt **internet drop** ho jaye, to payment system **dobara try** kar sakta hai, aur **wahi payment do baar** ja sakti hai.
- **Solution:** har **approved invoice** ko **ek payment ticket** milta hai.
- Payment system **har ticket ko sirf ek baar** pay karta hai aur **repeat refuse** kar deta hai.

## Brightline Ka Sabak
> **AI Worker kaam karta hai, lekin record aur aakhri "haan" uske bahar rehte hain.**

## Quiz Answer
**Desk replace hone ke baad naye desk par kaam wahin se shuru hota hai jahan se chhoda tha, kyunke wo saved progress list padhta hai.** (Option **C**)

## One-Line Takeaway
> **Progress list desk se bahar, payment sirf permission wale insaan ke paas, aur har payment ka ek ticket jo sirf ek baar chale.**