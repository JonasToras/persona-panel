# Persona Panel: a Claude skill for synthetic customer panels that don't just agree with you

A Claude skill for running a synthetic persona or customer panel to stress-test content, offers, workshop topics and ideas before they meet real people.

Most synthetic panels are too polite. Research on LLM personas shows they come out too positive, too similar to each other and too driven by stereotypes. This skill is built to counter that, and to turn every run into questions you can test with real people.

## What it does

- Starts every run with the decision the panel should help you make.
- Picks 8 to 12 relevant personas from your panel file, always including a skeptic, a non-user, an expert and someone with no time.
- Shows the material blind, without saying who wrote it.
- Asks each persona for their "no" first, then for the last time the problem actually happened to them.
- Reviews the answers for flattery, sameness and caricature before summarizing.
- Ends with a summary table, labelled "Synthetic panel. Hypotheses, not data", and questions to ask real people.
- Includes a recipe for building your own panel, where situation matters more than demographics and every persona is marked as an assumption or grounded in real conversations.

## Install

**Claude apps (claude.ai, desktop):** download `skills/persona-panel/SKILL.md`, put it in a folder named `persona-panel`, zip the folder and upload it under Settings, Capabilities, Skills.

**Claude Code:** copy the `skills/persona-panel` folder to `~/.claude/skills/` (personal) or `.claude/skills/` in your project.

## Use

Give Claude a panel file (or ask it to build one), the material you want to test and the decision you need to make. For example:

> Use the persona panel with panel.md. I'm choosing between these two workshop topics for small business owners. Which is clearer, and what would stop people from signing up?

## Limits

A synthetic panel generates hypotheses. It cannot predict sales or attendance, and it does not replace talking to real people. Do not present its output as user research.

## Background reading

- Wang, Morgenstern, Dickerson: [Large language models that replace human participants can harmfully misportray and flatten identity groups](https://arxiv.org/abs/2402.01908)
- Cheng, Piccardi, Yang: [CoMPosT: Characterizing and Evaluating Caricature in LLM Simulations](https://arxiv.org/abs/2310.11501)
- Chen, Zhu, Zheng: [When Synthetic Users Fail](https://arxiv.org/abs/2607.26348)
- Park et al.: [Generative Agent Simulations of 1,000 People](https://arxiv.org/abs/2411.10109)
- Nielsen Norman Group: [Synthetic Users](https://www.nngroup.com/articles/synthetic-users/)

## Author

Created by Jonas at [TÖRAS](https://torasleadership.se), coach and AI builder for small business owners.

## License

MIT. See [LICENSE](LICENSE).
