# ask-senior

**Learn the engineering behind the code your AI writes.** `ask-senior` is a skill for coding agents. Ask in your own words and get the engineering terms, the reasoning behind a decision, and one thing to try in your project.

<p>
  <a href="docs/images/order-flow.png">
    <picture>
      <source media="(max-width: 600px)" srcset="docs/images/order-flow-mobile.png">
      <img src="docs/images/order-flow.png" alt="How can a restaurant see new orders without refreshing? In T3 Code, ask-senior explains how the server sends each new order to the kitchen screen.">
    </picture>
  </a>
</p>

<details>
<summary>Read the five steps from T3 Code as text</summary>

> /skill:ask-senior I want an app where people order food and the store sees it instantly without refreshing

1. The customer submits an order. The app saves the items, the store, and the order's initial status, `placed`.
2. The kitchen screen **subscribes** to its store's orders. That means the server sends new orders to the screen as they arrive.
3. Staff move the ticket through a **state machine**, a set of rules for which changes are allowed. A typical order goes from placed → accepted → preparing → ready → completed.
4. The customer sees each change on their own screen.
5. If the kitchen loses its connection, it **resyncs** when it reconnects. It fetches the saved orders again to catch anything it missed.

All three screenshots come from one T3 Code reply. The illustrated prompt and the shorter mobile excerpt use the original wording.

</details>

## Try it in your project

With [Node.js](https://nodejs.org/) installed, run this in your project folder and select your coding agent if prompted.

```bash
npx skills add Yahiro025/ask-senior
```

| Agent | Try asking |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `/ask-senior What did you just change?` |
| [Codex CLI](https://developers.openai.com/codex/skills/) | `$ask-senior How can I check that the fix works?` |
| T3 Code with OMP | `/skill:ask-senior How do orders show up without a refresh?` |

If the last reply was full of jargon, type the skill name by itself. `ask-senior` asks your agent to wait for your go-ahead before editing files.

## What happens if the kitchen loses Wi-Fi?

You can vibe code a working app in a weekend and still get stuck on that question during a project defense. When an agent picks the tools, handles errors, and writes the tests, you get less practice making those decisions. Even familiar skills can get rusty.

I built `ask-senior` for students and other vibe coders who want that practice. Here, **a missed notification shouldn't mean a lost order**. The app saves the order first. When the kitchen screen reconnects, it checks for orders it missed.

### Learn what to look up

Here's how `ask-senior` turns “the store sees it instantly” into terms you can look up and use in a design discussion.

<p>
  <a href="docs/images/engineering-terms.png">
    <picture>
      <source media="(max-width: 600px)" srcset="docs/images/engineering-terms-mobile.png">
      <img src="docs/images/engineering-terms.png" alt="The T3 Code reply defines WebSocket, real-time subscription, and kitchen display system and connects each term to the restaurant app.">
    </picture>
  </a>
</p>

- A [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) keeps a connection open so either side can send a message.
- A **subscription** tells the service which changes a screen wants to hear about. See how [Supabase](https://supabase.com/docs/guides/realtime/postgres-changes) and [Firestore](https://firebase.google.com/docs/firestore/query-data/listen) handle updates.
- A [kitchen display system](https://pos.toasttab.com/hardware/kitchen-display-system) is the screen staff use to track incoming orders.

### Decide what to build first

Should the first version support delivery? If you start with pickup, you can test whether orders reach the kitchen before you worry about addresses or drivers.

<p>
  <a href="docs/images/next-step.png">
    <picture>
      <source media="(max-width: 600px)" srcset="docs/images/next-step-mobile.png">
      <img src="docs/images/next-step.png" alt="Before writing a specification, ask-senior asks whether to support multiple stores, delivery, and online payments.">
    </picture>
  </a>
</p>

**Try it yourself.** Imagine one store, pickup only, and payment at the counter. A customer places an order while the kitchen screen is offline. What should the cook see when it reconnects?

<details>
<summary>Check your answer</summary>

The order should appear **exactly once**, without anyone refreshing the page. If the screen shows two tickets, the cook might prepare the same meal twice.

You've just written an **acceptance criterion**, a condition someone can check to decide whether the feature works.

</details>

## Ask while you build

| Ask in your own words | What you'll learn |
| --- | --- |
| “Is this hot reload?” | What changed when you saved a file and how to tell if the app restarted. |
| “Is the bug really fixed?” | Which tests ran, what they prove, and what's still uncertain. |
| “It works on my laptop. Now what?” | Where you are in the software development life cycle and what to check next. |

<details>
<summary>See a complete six-part example for a cart bug</summary>

> /ask-senior My cart charged ₱50 for two ₱50 notebooks. I fixed it. How do I catch that bug if it comes back?

**In a nutshell**

Save the exact order that broke as a small automatic check — like a receipt you keep re-checking after every edit — so if future code ever brings the bug back, your computer catches it before a shopper does.

**What it's called**

A **regression** is when something that worked breaks again. A **regression test** checks for that failure.

**How it works**

Use one cart item priced at ₱50 with a quantity of two. The total should be ₱100. Two different items with a quantity of one each would pass even if the code ignored quantity.

**How pros do it**

**Standard** · Run the test against the buggy version when possible. Seeing it fail for the right reason tells you it can catch the bug.

**Do this next**

Add the two-notebook case to the cart tests and run it with the fix in place. It should pass with a total of ₱100.

**Say it like a pro**

“Add a regression test that verifies the cart multiplies unit price by quantity.”

</details>

Look for **Standard** on common practices, **Debated** where good teams disagree, and **Big-team** where a small project can keep things simpler. When a claim matters, ask to see the code or test that supports it.

<details>
<summary>Optional companion skills</summary>

`ask-senior` works on its own. It can also suggest related skills from [Matt Pocock](https://github.com/mattpocock/skills) and [Addy Osmani](https://github.com/addyosmani/agent-skills).

```bash
npx skills add mattpocock/skills
npx skills add addyosmani/agent-skills
```

</details>

## Credits

The `bro` skill in [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (poteto) inspired this project. The [app idea guide](skills/ask-senior/REFRAME.md) adapts `reframe`. The teaching format also draws on `ask-emil` and `ask-matt`.

[MIT License](LICENSE)
