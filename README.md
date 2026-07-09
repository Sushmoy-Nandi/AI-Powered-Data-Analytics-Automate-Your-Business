# AI Powered Data Analytics - Automate Your Business

![AI Powered Data Analytics](Screenshot_01.png)

**My friend was losing sleep over his business.**

**He came to me with a messy Excel file and a lot of stress. Here's what I did.**

---

A few weeks ago, my friend Rahim(Name changed to protect privacy) called me late at night.

Rahim is a Textile Engineering Student(Currently studying). Last year, he started an online shop — "myShop"(Name changed to protect privacy). Things were moving. Orders were coming in. But something was eating him alive.

> "Bro, I need your help. I don't know if my business is making money or losing money. I can't sleep. I feel like everything is falling apart and I can't even see it."

I told him to come over the next day with whatever data he had.

---

**He showed up with his laptop and one file: Order_export.xlsx.(Data changed to protect privacy)**

He opened it and said:

> "This is all I have. The courier company sends me this every day. I look at it, I try to understand it, but I can't figure anything out. Am I profitable? Am I losing money? I have no idea."

---

**This is what was on his screen:**

![The Problem — Raw Order Export Data](Screenshot_02.png)

| Date | Consignment ID | Order ID | Customer Name | Phone | Amount |
|------|---------------|----------|---------------|-------|--------|
| 1/22/2026 | CS50020 | #34 | Taslima Akter | 1712345688 | ৳3,576 |
| 1/23/2026 | CS50030 | #10 | Monira Begum | 1712345708 | ৳1,040 |
| 1/24/2026 | CS50019 | 9 | Name: Nusrat Jahan | 1612345686 | ৳224 |
| 1/27/2026 | CS50036 | #3 | N/A | 1912345695 | ৳735 |
| 1/28/2026 | CS50032 | - | Alamgir Kabir | 1712345703 | ৳282 |
| 2/2/2026 | CS50027 | #68 | 1712345698 | 1712345698 | ৳0 |
| 2/3/2026 | CS50022 | #70 | 1912345685 | 1912345685 | ৳3,468 |

I looked at it. Then I looked at him.

> "Rahim… this is what you've been trying to run a business from?"

He just nodded. You could see the frustration in his eyes.

---

**The file was a disaster:**

- ❌ Customer names were sometimes "N/A" — or just a phone number
- ❌ Half the Order IDs were missing — just a dash "-"
- ❌ One entry showed ৳0 — a return? An error? Nobody knows
- ❌ "Name: Nusrat Jahan" — random prefix stuck in the data
- ❌ No profit column. No delivery cost. No totals. **Nothing.**

No wonder he couldn't sleep. He was staring at this file every night, trying to squeeze meaning out of meaningless data. It was like trying to navigate in complete darkness.

![The Frustration — What can you do with raw data?](Screenshot_03.png)

---

I asked him a few questions:

> "Who is your best customer?"

*"I think Monira apa… she orders a lot. But I'm not sure how much."*

> "How much did you spend on delivery this month?"

*"I don't know… I'd have to go row by row and add it up."*

> "Are you even covering your investments? Rent, inventory, marketing?"

He looked down.

*"That's exactly what I'm scared of. I don't know."*

---

**That's when I made him a promise:**

> "Rahim, don't worry. Give me your data. Give me one week. I'll build you a system where you'll never have to guess again."

---

### 🛠️ What I Built for Him:

![The Solution — AI-Powered Analytics Pipeline](Screenshot_04.png)

**Step 1:** I took that messy Order Export and structured it into **Google Sheets** — clean, organized columns for sales, customers, investments, and daily tracking.

**Step 2:** I wrote **formulas** that auto-calculate everything: revenue, profit, delivery cost, gross margins, customer lifetime value, investment categories — all updating automatically.

**Step 3:** I connected **Google Apps Script** to the **Gemini AI API** (gemini-2.5-flash). Every day, the script reads the day's sales, sends the numbers to AI, and gets back a professional business analysis — written in Bangla.

![The AI Brain — How the system works](Screenshot_10.png)

**Step 4:** That analysis gets packaged into a clean **HTML email** and sent directly to Rahim's inbox. Every single morning. Automatically.

![Daily Email Report to Owner](Screenshot_11.png)

---

### 📊 When I Showed Him the Dashboard, He Almost Cried:

![Dashboard — One place, all the answers](Screenshot_05.png)

| His Fear | The Reality |
|----------|-----------|
| "Am I making money?" | **৳518,734** gross profit — 95.8% margin ✅ |
| "Who are my customers?" | **Monira Begum** — 22 orders, ৳117,281 profit 🏆 |
| "Where's my money going?" | **৳740,700** invested — categorized across 10 types 📊 |
| "Is it getting better or worse?" | July: **+৳118,373** net cash flow — first positive month! 🎉 |
| "How much revenue total?" | **৳541,344** from **210 orders** (Jan–Jul 2026) 📈 |

#### Monthly Revenue vs Net Cash Flow
![Monthly Performance Chart](Screenshot_06.png)

#### Where Is the Money Going?
![Investment Breakdown](Screenshot_07.png)

#### Top Customers
![Customer Analytics — Know your buyers](Screenshot_08.png)

#### Daily Pulse of the Business
![Daily Performance Tracking](Screenshot_09.png)

---

**He sat there staring at the screen. Then he said:**

> "Bro… all this was inside that same Excel file?"

Not exactly. The Excel file was the starting point. But the **answers** were always there — buried under the mess. They just needed a system to pull them out.

---

**The next morning, he got his first automated email.**

A clean daily report in his inbox: today's orders, revenue, profit, and an AI-written business analysis in Bangla. No spreadsheet to open. No manual calculations. Just answers.

He called me:

> "I slept properly last night for the first time in months. I finally know where I stand."

#### The Full Automation Pipeline
![End-to-End Automation Pipeline](Screenshot_12.png)

---

### 💡 The Lesson:

**The stress wasn't about the business. It was about not knowing.**

Rahim's business was actually doing well — **95.8% gross margin, ৳5 lakh+ revenue in 7 months.** But he couldn't see it. He was drowning in raw data with no way to make sense of it.

The moment he could see his numbers clearly, the anxiety disappeared.

**Data without analysis isn't just useless — it's dangerous.** It makes you doubt a business that's actually working.

#### The Transformation
![Before vs After — The Impact](Screenshot_13.png)

---

Sometimes your friend doesn't need motivation or advice.

Sometimes they just need someone to look at their messy spreadsheet and say:

> *"I got you. Give me a week."*

![AI + Automation = Smarter Business](Screenshot_14.png)

---

### 🔖 Tech Stack:
`Google Sheets` · `Google Apps Script` · `Gemini 2.5 Flash API` · `HTML Email Automation`

---

### 🔗 Links:
- 📗 **Google Sheet (Dashboard):** [View Sheet](https://docs.google.com/spreadsheets/d/1C6U6jnh_uir2v9WeyKiOlLZOA5Mti7TcCKUTVxUSBeU/edit?usp=sharing)

---

*Stop guessing. Start knowing.*

**#AIAnalytics #DataDriven #SmallBusiness #GoogleSheets #GeminiAI #Automation #Ecommerce #Bangladesh #TechForBusiness #BuildInPublic #FriendsHelpFriends**

---

*Written by Sushmoy Nandi · 2026* 
