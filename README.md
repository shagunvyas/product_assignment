# product_assignment
# khata.ai: check the bill before you pay it

**Live prototype:** https://sensational-stroopwafel-01f16c.netlify.app/

**The problem:** teams stop using an AI tool by Week 3 because they stop trusting it.
**My user:** a finance or ops manager who checks vendor bills.
**My answer:** an AI that adds up the bill in front of you, shows where each number came from, and lets you decide first. Once trust builds, after 20 bills compared, you can skip that step and go straight to the finished check report.

## Read in this order

| File | What's inside |
|---|---|
| [01_user_research.md](01_user_research.md) | Two interviews, with quotes and pain points |
| [02_competitive_teardown.md](02_competitive_teardown.md) | ChatGPT and Notion AI tested on three sample bills |
| [03_prd_and_strategy.md](03_prd_and_strategy.md) | User, 3 features, 4 cuts and what happens when the AI is wrong |
| [Live prototype](https://sensational-stroopwafel-01f16c.netlify.app/) | Clickable demo |
| [05_metrics_and_experiment.md](05_metrics_and_experiment.md) | How I'd know it works, and when I'd stop |

## Try the prototype in 2 minutes

1. Press **See it check a bill**, then **Check my first bill**.
2. **Neelgiri Cartons:** everything matches. Select a source to see the exact line.
3. **Sahyadri Paper & Print Works:** the bill that ChatGPT and Notion AI both got wrong. The items don't add up.
4. **Kaveri Office Supply:** two documents disagree on the rate, so you choose.
5. **Tamra Hardware:** the total is blurred, so you're asked to type it.
6. **Arka Motor Works:** a large payment that needs a second confirmation. You get 10 seconds to undo.
7. Open **Audit log** and **Trust record** to see what changed.

## Why it's called khata

*Khata* (खाता) is the Hindi word for an account or account book, where money in and money out gets written down. I believe Indian words connect with people's feelings, and that is what makes a brand memorable. A shopkeeper, a treasurer and an accountant all know what a khata is before they open the site.

khata.ai is a name for this assignment only. Other products use similar names, and this isn't connected to any of them.

## Design choices

- **Simple to use.** I believe a complicated AI makes people lose interest. So the demo needs no account, starts with one button, and keeps everything under three menu items: Bills, Trust record and Audit log.
- **Mature, so it feels trustworthy.** People are trusting it with money. I chose plum, taupe, cream and gold, with a strong serif headline, to look calm and serious.
- **The test result is on the front page.** ChatGPT and Notion AI both missed a ₹500 mistake on the same sample bill. Catching that mistake is our advantage, so it's the first thing you see when you scroll.
- **It looks like real paperwork.** Red pen circles, stamps and bills on a string come from how people already check bills by hand.

These are my beliefs and choices. I haven't tested them with users yet.

## Who I spoke to

| | Who | How |
|---|---|---|
| P1 | Chartered accountant with 10+ years of experience, handling finance for multiple companies | Recorded, in Hindi |
| P2 | Former treasurer of a residents' welfare association (RWA) | Recorded, in Hindi |

Names are left out for privacy. Their quotes are in [01_user_research.md](01_user_research.md).

## Honest limits

- I completed 2 interviews, not the 3 the brief asks for.
- The bills are samples and the AI in the prototype is scripted.
- I ran each ChatGPT and Notion AI test once, on 30 December 2026.

## How I used AI

I used Claude to build the prototype and to help edit these documents. I did the interviews and the ChatGPT and Notion AI tests myself.

## Sources and credits

| What | Source |
|---|---|
| The 3 bills in the teardown, and the Sahyadri bill in the prototype | [Ledgerly]([https://github.com/IamSaketKukatkar/ledgerl](https://sensational-stroopwafel-01f16c.netlify.app/y) by Saket Kukatkar, MIT licence. Fictional Indian GST invoices |
| The other 4 bills, and all orders and receipts, in the prototype - (https://sensational-stroopwafel-01f16c.netlify.app/)| Made up for this demo |
| AI tools tested | ChatGPT and Notion AI, free plans. Screenshots are in [/assets](assets) |
| Interview transcripts | Auto-transcribed with HappyScribe |
| Headline style | Inspired by the CRED website |
| Fonts | Gloock, Outfit and Inter, SIL Open Font License |
