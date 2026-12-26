# ask-senior

**Learn the engineering behind the code your AI writes.**

You're presenting your class project. The demo works. Then someone asks, **“You fixed that bug last week. How would you know if it came back?”**

With AI, you can go from “the cart total is wrong” to “fixed” in one prompt. But if your agent traced the bug, chose the fix, and decided how to test it, who got the practice? You can finish a semester with a working app and little experience making those decisions. Even skills you've learned can get rusty.

I built `ask-senior` for students and other vibe coders who want that practice while they build. Ask your coding agent a question in your own words. The skill uses your project to teach you what engineers call the problem, how they reason through it, and what you can try yourself.

## Try it in your project

With [Node.js](https://nodejs.org/) installed, run this in your project folder and choose your coding agent when prompted.

```bash
npx skills add Yahiro025/ask-senior
```

In [Claude Code](https://code.claude.com/docs/en/skills), type `/ask-senior`. In [Codex CLI](https://developers.openai.com/codex/skills/), type `$ask-senior`. Add your question right after the skill name.

```text
/ask-senior I just fixed a bug. How can I tell if it comes back?
```

The skill asks your agent to inspect the project and explain what it finds. It should wait for your go-ahead before changing files.

## What a lesson looks like

Suppose your cart used to charge ₱50 for two ₱50 notebooks. You fixed it, and the total now reads ₱100. Here's a sample reply to the question above.

> **Short answer**
>
> Turn the exact order that broke into an automated check. Then you can catch the bug the next time you change the cart.
>
> **What it's called**
>
> A **regression** is when something that used to work breaks again. A **regression test** checks for that specific failure.
>
> **How it works**
>
> Call the cart's total function with one item priced at ₱50 and a quantity of two. Check that it returns ₱100. A test with just one notebook would pass even if the code ignored quantity.
>
> **How pros do it**
>
> **Standard** · When possible, run the test on the buggy version first. Seeing it fail for the right reason tells you it can catch the bug. Keep the test with the fix.
>
> **Do this next**
>
> Open the cart tests and add the two-notebook case. Run it with the fix in place. It should pass with a total of ₱100.
>
> **Say it like a pro**
>
> “Add a regression test for cart totals that verifies the unit price is multiplied by the quantity.”

**Try explaining it back.** Why would a test with two *different* notebooks, one of each, miss the same bug? If you can answer that, you can explain your test choice in a project defense or a code review.

## More questions to try

| Ask in your own words | What you'll learn |
| --- | --- |
| “I save a file and the screen updates instantly. Is that hot reload?” | Which part of your setup updates the screen and how to tell if the whole app restarted. |
| “How can a restaurant see new orders without refreshing the page?” | The terms for different ways to deliver real-time updates and when to use each one. |
| “What did my agent just do?” | What changed, what you can do now, and what still needs checking. |
| “It works on my laptop. What do I do next?” | Where you are in the software development life cycle and one step you can take today. |

If the last reply was full of jargon, type the skill name on its own to unpack the terms in that reply.

Look for **Standard** on common practices, **Debated** where good teams disagree, and **Big-team** where a solo project can often use a simpler approach. Your agent can still be wrong. A useful follow-up is “Can you show me the line of code or test that proves that?”

## Optional extras

`ask-senior` works on its own. It can also recommend skills from [Matt Pocock](https://github.com/mattpocock/skills) and [Addy Osmani](https://github.com/addyosmani/agent-skills) for the next step.

```bash
npx skills add mattpocock/skills
npx skills add addyosmani/agent-skills
```

## Credits

- The `bro` skill in [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (poteto) inspired this project. The [app idea guide](skills/ask-senior/REFRAME.md) adapts `reframe` under the [MIT License](LICENSE).
- `ask-emil` and `ask-matt` inspired the "ask a guide" format.

## License

[MIT](LICENSE)
