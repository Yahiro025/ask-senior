# ask-senior

An agent skill that works like a senior engineer sitting next to you. Describe something in your own words and it teaches you the real term, how it works, how professionals do it, and what to do next.

It is for people who build with AI agents and want to learn professional engineering along the way.

## Install

```bash
npx skills add Yahiro025/ask-senior
```

## Use

It only runs when you type it.

| You type | You get |
| --- | --- |
| `/ask-senior that's called hot reload right?` | The real term, how it works, and where it is in your project |
| `/ask-senior I want an app where people order food and the store sees it instantly` | The expert words for what you're building, and a prompt to paste |
| `/ask-senior idk what to do next` | Where you are in the development life cycle, and one next step |
| `/ask-senior what is the agent doing right now?` | What it is doing, what that work is called, and what you should do |
| `/ask-senior` after a confusing reply | The jargon in that reply, explained |

These are examples, not modes. Every answer covers the same six things: the answer, the professional name for it, how it works, how pros do it, your next step, and your request reworded like a pro.

It tags its advice as **Standard**, **Debated** or **Big-team**, so you can tell real rules from opinions. It looks at your project and explains; it is told not to change anything until you say go.

It can get details about your project wrong. Ask "where did you see that?" when it matters.

## Optional extras

`ask-senior` works on its own. It can also point you to skills that carry out the next step, from these projects:

```bash
npx skills add mattpocock/skills
npx skills add addyosmani/agent-skills
```

## Credits

- [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (poteto): the "Reframe it" section is adapted from its `reframe` skill, and `bro` was the starting idea. MIT License, see [LICENSE](LICENSE).
- `ask-emil` and `ask-matt` inspired the "ask a guide" format.

## License

[MIT](LICENSE)
