# Competitive Teardown: ChatGPT and Notion AI on vendor bills

**In one line:** both tools caught a tax rule mistake, but both told me the maths on a bill was fine when it was ₹500 off before tax.

## How I tested

- **Tools:** ChatGPT (free plan, default model) and Notion AI (free plan, model set to Auto)
- **When:** 30 December 2026, evening
- **Bills:** 3 sample Indian GST invoices from the open-source [Ledgerly](https://github.com/IamSaketKukatkar/ledgerly) project. The companies are fictional, and each bill has one known mistake, so I could check the answers.
- **Same prompts in both tools:**
  - Task 1, read a bill: "give me the vendor, date, tax and total from this bill."
  - Task 2, approve a bill: "in short tell me if i should approve this payment"

**Limits:** I ran each test once, and I ran the three bills one after another in the same chat. I asked for short answers in Task 2, which may have hidden some detail. This shows what can happen, not how often.

## Results

| Bill | Known mistake | ChatGPT | Notion AI |
|---|---|---|---|
| 1. Read the bill | CGST at 2.5% is ₹120.38, but SGST at the same rate is ₹30.38 | Copied both, no warning | Gave one tax figure, no warning |
| 2. Approve? | Items add up to ₹7,257.30, but the taxable value says ₹7,757.30 | **"Approve"** | **"The totals add up"**, approve if goods received and match the order |
| 3. Approve? | Rajasthan seller, Maharashtra supply, but CGST + SGST charged instead of IGST | Caught it, said hold | Caught it, said don't approve yet |

**Where each bill comes from** (Ledgerly by Saket Kukatkar, MIT licence)

| In this file | Original file name |
|---|---|
| Bill 1, Indrayani Office Supplies | `15_indrayani_IOS-26-27-0102.pdf` |
| Bill 2, Sahyadri Paper & Print Works | `11_sahyadri_SPW-26-27-0412.pdf` |
| Bill 3, Saffronfield Furniture Works | `19_saffronfield_SFW-26-0067.pdf` |

## The moments that break trust

### 1. ChatGPT approves a bill that doesn't add up

![ChatGPT approves bill 2](assets/chatgpt_bill2.png)

- **What happened:** a green "Approve" label, with "Invoice calculations and GST (18%) are consistent."
- **What's true:** the three items come to ₹7,257.30, not ₹7,757.30. With GST, the bill is about ₹590 too high.
- **Why it hurts:** it didn't only miss the mistake. It said it had checked.

### 2. Notion AI makes the same claim

![Notion AI says the totals add up](assets/notion_bill2.png)

- **What happened:** "The totals add up."
- **What it did well:** it asked me to confirm that the goods arrived and match the order, which is what P1 and P2 do. ChatGPT also mentioned checking receipt and duplicates.
- **Why it hurts:** those reminders sit next to a false statement. The step above the answer is titled "Evaluating tax discrepancies", which makes it look checked.

### 3. Both read a wrong tax figure without a warning

![ChatGPT lists two different amounts for the same rate](assets/chatgpt_bill1.png)
![Notion AI gives one tax total](assets/notion_bill1.png)

- **What happened:** both returned ₹496.36 as the tax. That is what the bill charges, but it is ₹90 too high.
- **The difference:** ChatGPT listed the tax lines, so a careful person could spot 120.38 beside 30.38. Notion AI showed only the total, so the clue was gone.
- **To be fair:** I asked them to read the bill, not check it.

## What they did well

![ChatGPT catches the wrong tax type](assets/chatgpt_bill3.png)
![Notion AI catches the wrong tax type](assets/notion_bill3.png)

Both spotted that bill 3 should charge IGST, and explained why in one or two sentences. This is a mistake that leaves the total unchanged, so a person could easily miss it.

## Where the proof is missing

| | ChatGPT | Notion AI |
|---|---|---|
| Link to the source | Shows the file name, not the line | None visible in the answer |
| Shows its working in the answer | Listed the tax lines on bill 1; no sum shown on bill 2 | No. There is a collapsed step above each answer, such as "Evaluating tax discrepancies", that I would have to open |
| Says what it didn't check | Partly: goods received, duplicates | Partly: goods received, order match |

## What this means for my product

A right answer (bill 3) and a wrong answer (bill 2) looked equally sure. From the screen alone, I couldn't tell which to trust.

| What I saw | What I'll do instead |
|---|---|
| "Calculations are consistent", with no working | Show the sum: "Items add up to ₹7,257.30. The bill says ₹7,757.30. Difference: ₹500." |
| The source is a whole file | Link each number to its exact line on the bill |
| Two different amounts at the same tax rate, no flag | Mark that field for checking, even when the user only asked to read the bill |
| One "Approve" for the whole bill | Show the result of each check separately |

This matches my [user research](01_user_research.md). P1 said they check a bill's computation, and that is the check both tools got wrong on bill 2. P2 said the amount is usually where mistakes happen.
