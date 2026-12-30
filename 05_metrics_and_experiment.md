# Metrics and Experiment: khata.ai

**Success for me:** out of 100 teams that start using khata.ai, at least 70 are still using it in Week 3. Today it's 32.

## Metrics

| Type | What I measure | Today | Target |
|---|---|---|---|
| **North Star** | Bills a team decides in khata.ai each week without rechecking everything by hand | Unknown, so I'd measure it in Week 1 | Half of their bills by Week 4 * |
| **Activation** | New users who get their first checked bill within 2 minutes on day 1 | Unknown, so I'd measure it in Week 1 | 8 in 10 * |
| **Retention** | Teams still using it in Week 3 | 32 in 100 (from the brief) | **70 in 100** |
| **Guardrail 1: silent errors** | Bills where the AI said "fine" but there was a mistake | In my test, ChatGPT and Notion AI each did this on 1 of the 2 bills I asked them to approve | Fewer than 1 in 100 * |
| **Guardrail 2: override rate** | Bills where the manager rejects the AI's suggestion | Unknown, so I'd measure it in the first 2 weeks | Fewer than 1 in 10 * |

\* A starting guess that I'd adjust after the first two weeks.

After every bill, khata.ai would ask one question: "Did you recheck this by hand?" That is how I'd measure the North Star.

## Ship-or-kill rule

**From Shadow Mode to Assisted Review.** Shadow Mode is "You answer first": the manager decides, and the AI's answer is only compared. In Assisted Review, the AI's answer is shown first.

> **Move ahead** if the AI is right on at least **9 out of 10 bills**, over **2 weeks** and at least 100 bills.
> **If it's any lower, stop, fix the cause, and run a fresh 2 weeks.**

**Why 9 out of 10:** this is about money and customers' trust, and neither can be played with. If the AI is right less often than that, people can't build trust in it, and they'll stop using it.

**Why that's safe:** a person still approves every bill in both modes. A silent error also counts against Guardrail 1, which is much stricter.

**When I'd end the project:** only if we ran out of resources. A problem with the product can be fixed and improved, so it's a reason to pause, not to give up.

## What I'd do about the teams that leave

If 70 stay, 30 still left. I'd ask each of them why, and sort the answers into the brief's three causes: the AI was wrong, they didn't know when to check, or setup took too long. Then I'd fix the biggest one first. My real goal is **90 or more in 100**.
