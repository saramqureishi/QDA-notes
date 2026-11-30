# Script for the instructor meeting (lab)

Say each in your own words. You don't need all of them. If time is short, ask 1, 2, 4 and 8.

Note: the launch slides say staff will not debug code, pre-mark, or answer "How can I get a better grade?". Frame questions as specific choices, like "Is it ok if I report two models?".

## Opening
"Hi, do you have a few minutes? I've started the coursework and made some decisions. I'd like to check my thinking, and ask what I should focus on to do it well."

## Decisions to check
**1. Misspelt categories**
"Four `membership_type` values were misspelt, like 'Studnt'. I didn't just fix the spelling, because their spend didn't match the type they looked like. For example, one 'Studnt' member pays £81 when students average about £28. So I set them to missing. Does that seem like a sensible approach?"

**2. The column that matches the outcome**
"In my data, every suspended member is a cancelled member. It gives the answer away, so I left `membership_status` out of the cancelled model. Is that how you'd handle it?"

**3. Last bill**
"`monthly_spend` is the last bill before a member left. Is it fair to use that to predict who cancels? Or could it be affected by the cancelling itself?"

**4. Few cancellations**
"Only 50 of my 240 members cancelled, and my model uses about 11 predictors. I say in my write-up that it may be overfitted. Would you want me to also fit a smaller model, or is saying it enough?"

## Asking how to do better
**5. Going further**
"I'm fairly happy with my main models. If I had extra time, where would be the best place to spend it?"

**6. What a strong answer looks like**
"For the modelling sections, what's the difference between an answer that does what's asked and one that shows real understanding?"

**7. Extra checks**
"Is it a good idea to add checks that the brief doesn't ask for? For example, seeing if two predictors overlap, or if one unusual member changes the results. Or does that just use up words?"

**8. What markers see too often**
"When you mark these, what do most students do that looks the same? And what would make you notice an answer?"

## Other decisions, if there is time
- "Ratings of 0, 11, 15 and 20 are outside the 1 to 10 scale. I set them to missing and kept the rest of each row, instead of capping them or deleting the rows. Is that fine?"
- "Four join dates were in the future (2031 to 2062). I set them to missing. Is that fine?"
- "One member has £0 spend on a discounted deal. I left it in, because it could be a free deal. Is that fine?"
- "I created `tenure_years` from the join date. Is it fine to derive a variable like that?"
- "`step()` dropped `visits`. I think it's because `visits` and `sessions` are correlated at about 0.6. Is that a fair explanation?"
- "`rating` stayed in the spend model with p = 0.053, because `step()` kept it. Is it fine to keep it?"
- "My cancelled model gets 86% right but finds only 20 of 48 cancellers. Is accuracy enough, or would you want more?"
- "I removed the guidance text and kept the headings, with my text under each (a), (b), (c), (d) label. Is that the right layout?"
- "I used an AI assistant to explain R code and output, and I acknowledge it in the references. Is that enough?"

## Follow-ups to keep her talking
- "What would make you say it's not fine?"
- "What would it depend on?"
- "Can you give me an example of what you mean?"
- "So if I understand you, you're saying [repeat it in your own words]. Is that right?"

## If you don't follow something
"I haven't fully understood that yet. Could you explain it with an example?"

## Closing
"That's really helpful, thank you. I'll look at [what she suggested] and make the changes."

## Tips
- Say the numbers (£81, £28, 50 of 240). They show you've looked at your data.
- Write down what she says in her own words.
- Afterwards, bring her suggestions to your AI helper to turn into code and text you can explain yourself.
