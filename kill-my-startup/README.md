# Let AI try to kill your startup

A prompt that makes an AI act as the biggest AI lab, search what already exists, and attack your product with one feature.

[All prompts](../README.md)

## Prompt

Fill in the `[brackets]`, then paste it into any assistant that can search the web.

```text
You are the product lead of the biggest AI lab. Your job today: kill my startup with one feature.
My startup: [what it does, who pays, price, link]
1. Search the web. What have the big labs already shipped that does part of this? Give dates and links. If you find nothing, say so.
2. Write the feature that kills it: name, one-line announcement, and why my best customer would leave on Monday.
3. List every reason customers pay me. Mark each one: DEAD (a model update does it), 12 MONTHS, or SAFE (needs trust, data, hardware, a licence, or a person who gets blamed).
4. Name the one thing you, the lab, would hate to copy. If there is none, say it plainly.
5. End with what I should delete this week, what I should build instead, and the one customer question that would prove you wrong.
No compliments. Don't invent numbers. Under 500 words.
```

## What came back

Our test startup: a Mac app that fills in web forms by voice, for clerks at small insurance brokers, $29 a month. Three of the answers, shortened:

| Reason customers pay | Verdict |
| --- | --- |
| Voice to form-fill on any website | DEAD |
| Workflows for each insurance carrier's portal | 12 MONTHS |
| Someone to blame when a field is wrong | SAFE |

## Made with

Claude Sonnet 5 in Claude Code, December 31, 2026: one prompt, 39 seconds.

- Open the links it gives and check the dates before you act on them.
- It is told to be harsh. It is one opinion, not market research.
