# User Research: How people check vendor invoices

I spoke to two people who have checked bills as part of their work: a former treasurer of a residents' welfare association (RWA), and a chartered accountant with 10+ years of experience. This page covers how they check a bill, where it goes wrong, what they think of AI, and what that means for khata.ai.

Quotes are in their own words, with English translations below. Names are left out for privacy.

## Who I spoke to

| | P1 | P2 |
|---|---|---|
| Role | Chartered accountant with 10+ years of experience, handling finance for multiple companies | Former treasurer of a residents' welfare association (RWA) |
| Relevant experience | Audit background; knows invoice approval, but says it has been many years since they last did bill-by-bill checking | Described a fully manual bill-checking process with gate entry, stores and tendering |
| AI use | Heavy user, including for tax work | None for this process |
| Time per bill | 10 to 12 min, from past experience | 10 to 15 min |

## What they do today

Both described the same job: **checking an invoice means matching it with other records, not just reading it.**

1. Check the basics: GST number, dates, amount.
2. Compare the rate, tax and terms with the purchase order.
3. Confirm the goods arrived, using gate entry and store receipt records.
4. Clear the bill for payment.

## Pain points

### 1. The answer is spread across many documents

> "और जो मेन ये होता है, कि उसको हम अपने परचेज ऑर्डर या सर्विस ऑर्डर से चेक करते हैं।" (P1)
>
> *The main thing is that we check it against our purchase order or service order.*

> "अब हमें परचेज ऑर्डर पूरा पढ़ना पड़ेगा, उससे टर्म कंडीशंस निकालनी पड़ेगी।" (P2)
>
> *We have to read the whole purchase order and pull the terms and conditions out of it.*

### 2. Wrong amounts are the error to catch

> "अक्सर जनरली अमाउंट की ही होती है हमारे यहाँ पे।" (P2)
>
> *Here, it is usually the amount that is wrong.*

> "आज वो हमें 5000 का दे रहा, कल वो 6000 का दे रहा, या 10000 का दे रहा।" (P2)
>
> *Today they give it to us for 5,000, tomorrow for 6,000, or 10,000.*

**Where they differ:** P1 also named rates that don't match the purchase order, but said this happens less now that systems are computerised. P2's process is still manual.

### 3. A stamp is not proof

> "बंदे ने सील लगा दिया, उसने वेरिफाई नहीं किया कि मटेरियल अंदर आया भी है या नहीं आया।" (P2)
>
> *Someone put the stamp on without verifying whether the material had come in at all.*

> "केवल डॉक्यूमेंट बेस पे ही हम वेरिफाई कर पाते हैं।" (P2)
>
> *We can only verify on the basis of documents.*

### 4. Knowing when to doubt AI depends on experience

> "मैं तो बहुत रिलाई करता हूँ, बहुत एक्सटेंसिवली चेक करता हूँ एआई का यूज़। लेकिन एआई को अपने आप भी देखना पड़ता है।" (P1)
>
> *I rely on it a lot and use it very extensively. But you also have to look at the AI's work yourself.*

> "हमें पता चलता है क्योंकि हमारे पास एक्सपीरियंस है।" (P1)
>
> *We can tell, because we have experience.*

### 5. AI fills gaps with invented answers

This example is from P1's tax work, not invoice checking.

> "लेकिन वो अगर उसको केस नहीं मिल रहा, या कुछ नहीं है न, हेलुसिनेट करके केस बना देगी।" (P1)
>
> *If it can't find a case, it will hallucinate and make one up.*

P1's safeguard is to instruct the AI not to hallucinate. That instruction doesn't show whether an answer is right, so **too much trust is a risk as well as too little.**

### 6. Trust grows when AI matches what the person already expected

> "वो सेम आउटपुट अगर वो एआई दे रहा है, तो आफ्टर सम टाइम पीपल रियलाइज़ कि हाँ, इसमें कैपेसिटी है और इसको हम यूज़ कर सकते हैं।" (P2)
>
> *If the AI gives that same output, then after some time people realise it is capable and we can use it.*

P2 has not used AI for this work, so this is a prediction, not experience.

## What this means for the product

| Evidence | Product direction |
|---|---|
| Pain 1 and 2 | Match the invoice with the purchase order and show the mismatches first |
| Pain 3 | Say what the AI cannot confirm: "I can see a receipt stamp. I can't confirm the goods arrived." |
| Pain 4 and 5 | Show where each value came from. If a value is missing or unreadable, say so and never guess |
| Pain 6 | For early bills, let the manager answer first, then compare with the AI and count agreements |

## Assumptions Invalidated

My beliefs came from handling budgets for my college societies' events. Checking bills in the real world turned out to be different.

| What I believed before | What I found | How it changed my direction |
|---|---|---|
| Checking a bill just means seeing if the quantities tally with the amount | Both people also check GST details, the purchase order, and records showing the goods arrived. P1: "उसको हम अपने परचेज ऑर्डर या सर्विस ऑर्डर से चेक करते हैं।" (*We check it against our purchase order or service order.*) | Matching the bill with the order and receipt became the main feature, not just adding up the total |
| AI wouldn't get this wrong, especially experienced tools like ChatGPT and Notion AI | I tested both on 3 bills. Both said one bill added up when it was ₹500 off. See the [teardown](02_competitive_teardown.md) | khata.ai shows its sum and its source for every number, so nobody has to take its word for it |

**Bias to note:** some questions were leading. For example, I described a fast tool that doesn't hallucinate before asking P1 about trust. I give those answers less weight.
