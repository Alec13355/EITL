---
title: I Had AI Do My Grocery Shopping
date: "2026-12-19T12:00:00.000Z"
description: I gave Claude a 40-item grocery list and had it fill my Hy-Vee cart. It saved me 15-20 minutes, picked my milk without asking, and decided I needed six bananas. Here's what it got right, what it guessed on, and what I'd tell it next time.
category: AI & Machine Learning
---

I gave Claude a 40-item grocery list and had it add every item to my Hy-Vee cart online. Is that a silly use of AI? Yes. Did it save me 15-20 minutes? Also yes.

I [posted about this on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7538244564768366592/), and I wanted to go a little deeper here, because the small things it got wrong are the same things that go wrong when you hand an agent real work.

## The Setup

I used Claude Duet with the Claude Chrome extension. The extension is what made this work: it runs in my own browser, where I was already logged in to Hy-Vee, so the agent could use that session. I didn't need an API or a custom integration, and I didn't have to paste my password into a chat.

From there, I handed over the list and didn't give it any preferences: no brands, no sizes, no budget. The agent filtered by "buy it again," so for a lot of the list it had my past orders to go on.

That filter did a lot of the heavy lifting. "Milk" on its own could be dozens of products. "Milk" when you can see what someone bought before is a much easier problem.

## Where It Guessed

All 40 items made it into the cart. Getting an item in the cart and getting the *right* item in the cart are different things, though:

- **Milk:** It picked one type and added it without asking me which kind I wanted.
- **Hamburger:** It chose the fat percentage on its own.
- **Bananas:** It went with six. I never gave it a number, so my best guess is that it came from past orders.
- **Price:** With no preferences to go on, it leaned toward the cheaper option.

None of those are crazy. If you sent a friend to the store with my list, they'd have to make the same calls. The difference is that a friend would probably text you from the dairy aisle, and the agent just picked one and kept going.

## Where It Did Ask

The part I liked the most came at the end. I had added something to the cart that wasn't on the list. When the agent was validating everything at checkout, it noticed the extra item and asked me what to do with it.

That's the behavior I want. It compared the cart to the list, found something that didn't match, and checked with me instead of quietly deleting it or ignoring it.

So it asked about the thing that didn't match the list, but not about the things the list left vague. An extra item is an obvious mismatch. "Milk" looks like a finished instruction unless you already know there's a decision hiding in it.

## What I'd Tell It Next Time

Most of this is on me. I gave it a vague list and it filled in the blanks. Next time I'd add something like this:

```
Add everything on this list to my Hy-Vee cart.

- Use "buy it again" first. If I've bought it before, get the same one.
- If there's more than one reasonable match, don't pick. Add it to a
  list of questions and ask me all of them at the end.
- If I didn't give a quantity, tell me what you chose and why.
- Don't default to the cheapest option unless I say so.
- When you're done, compare the cart to my list and show me anything
  that doesn't match.
- Do not place the order. I'll do that.
```

Asking everything at the end matters. If it stops to ask me about every item, I'm just grocery shopping with extra steps and there go my 15-20 minutes.

The last line matters too. Filling a cart is easy to undo, and spending my money isn't. I'm happy to let an agent do the first part, but I want to look at the cart before anyone charges my card. That goes double when the agent is working in my logged-in session, because the site sees anything it does as me.

## It's Not Really About Groceries

Swap the grocery list for a user story and you've seen this before. You hand an agent a ticket that says "add search to the page," it picks an approach, and it doesn't mention that there were three other options. The work gets done, and you find out what it assumed when you review it.

The fix is the same in both places:

1. **Give it history.** Past orders did for my cart what existing code and good [instructions](/blog/copilot-instructions) do for a coding agent.
2. **Tell it what to do when it isn't sure.** If you don't, it will guess, and it won't always tell you it guessed.
3. **Have it check its work against the original ask.** That's the step that caught my extra item.
4. **Keep a human on the step you can't undo.** For groceries that's checkout. For software that's usually production.

The stakes are also about as low as they get. The worst case is the wrong milk. If you've been wanting to try agents and don't know where to start, a boring chore like this is a great way to learn how they behave before you trust one with something that matters.

## Would I Do It Again?

Yes. 15-20 minutes isn't life changing, but grocery shopping comes back around, and once the preferences are written down I don't have to write them again.

I'd just be a little more specific about the milk.

Have you handed a chore like this off to AI? Tell me how it went on [LinkedIn](https://www.linkedin.com/in/alec13355/).
