# PRD and Strategy: khata.ai

## Focus

**Who it's for:** the finance or ops manager at a small business who signs off vendor bills, where each bill has to agree with a purchase order and a store receipt.

**Their main job:** "When a vendor bill lands on my desk, help me see what doesn't match before I pay, so I can approve the right ones without rechecking everything."

**Why this is the problem to solve:** both people I interviewed described checking a bill as matching it with other records. It takes them 10 to 15 minutes a bill. When I tested ChatGPT and Notion AI, both said a bill added up when it was ₹500 off. An AI that is wrong and sounds sure is what makes people go back to checking everything by hand.

## Sprint scope: 3 features in 4 weeks

I chose these because they come from what the two people I interviewed do and worry about. I believe that is the main issue to fix first.

| Feature | What it does | Why I chose it |
|---|---|---|
| **1. Match and add up** | Compares quantity and rate with the purchase order, adds up every line, and shows the sum | Both P1 and P2 match bills with the order. P1 also checks the computation, and both AI tools I tested got that wrong |
| **2. Proof for every number** | Links each number to its line on the document. Says "can't read" and never guesses | P1 said AI makes things up when it can't find an answer. ChatGPT named only the file, not the line |
| **3. You answer first** | The manager decides, then sees the AI's answer. Khata counts how often they agree | P2 said people start trusting AI when it gives the answer they already expected |

Feature 3 rests on one person's prediction, so it's the one I'd test first.

**How two engineers would split it** (my estimate)

| Week | AI engineer | Full-stack engineer |
|---|---|---|
| 1 | Read bills and orders, and record where each number was found | Upload screen and document viewer |
| 2 | Match with the order, add up lines, detect unreadable fields | Show sources on the page, mismatch view |
| 3 | Test on bills with known mistakes, fix silent errors | Answer-first step, override, large-payment check |
| 4 | Test with real users' bills | Audit log, trust record, fixes from testing |

## Anti-roadmap: 4 features I cut

| Feature | Why it's attractive | Why I cut it |
|---|---|---|
| **AI chatbot** | Looks impressive and is easy to demo | **Evidence:** neither person asked for one. A chat answer is also what failed in my test: it sounded sure and showed no sum |
| **Connecting to Tally and other common apps** | A big plus, because P1 named Tally as software people already use | **Effort:** each app needs its own setup and testing, which would use up the sprint. It also adds setup before the first result. This is the first thing I'd add next |
| **Writing the price justification** | P2 said it's hard and that everyone avoids it | **Effort:** it needs past prices and market rates, which a new customer hasn't given us on day 1 |
| **Checking GST type and HSN code** | P1 checks these | **Evidence:** both ChatGPT and Notion AI already caught the GST mistake I tested, so it wouldn't set us apart |

## AI failure matrix

The wording is what you'll see in the prototype.

| Situation | What the user sees | Exact words | Fallback | What we record |
|---|---|---|---|---|
| **Low confidence:** the scan is half unreadable | The field is highlighted, with a box to type in. Approve stays off until it's filled | "The scan is blurred here. I won't guess an amount. Please type it from the original bill." | Hold the bill and ask the vendor for a clear copy | Which field was unreadable, the number typed, and whether it fits the line items |
| **Sources conflict:** the order says ₹450, the vendor's email says ₹500 | Both sources side by side, with two choices. Khata doesn't pick | "Your order and the vendor's email disagree. I found no approval for the new rate, so I won't choose for you." | Hold the bill until someone confirms the rate | Which source was chosen, so the next bill from that vendor is compared with it |
| **User overrides the AI** | One question asking why, then it goes ahead | "Approve against Khata's suggestion?" Then "Why?" with 4 reasons to pick from | The manager's decision always wins | The reason, the field and the vendor. "Khata read something wrong" counts as an AI mistake |
| **High stakes:** a payment above about $1,000 | A second step: type the total, and confirm the goods arrived if that's unclear. Then 10 seconds to undo | "₹2,36,000 is above your ₹90,000 limit. Payments can't be pulled back, so please confirm this one." | Undo within 10 seconds, or hold the bill | Who confirmed, the amount, the time, and any undo |

## What could go wrong

- **Answering first adds a step.** It slows people down at the start. I accept that because it's temporary: after 20 bills compared, they can skip it. The number 20 is a starting guess to test.
- **A document can be wrong too.** P2 said a stamp can go on without anyone checking the goods. So Khata says "I can see a receipt stamp. I can't confirm the goods arrived."
