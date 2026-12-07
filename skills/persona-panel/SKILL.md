---
name: persona-panel
description: Run a synthetic persona or customer panel that stress-tests content, offers or ideas and returns hypotheses to test with real people. Also builds new panels.
---

# Persona panel

A synthetic panel is a way to think out loud with several perspectives before something meets real people. It finds gaps, unclear wording and likely objections. It cannot predict what real people will do, and it never replaces talking to them.

This skill is built on what research shows about LLM personas. They come out too positive and too agreeable. They sound more alike than real people do. They overstate how much gender, age and background drive opinions, which produces stereotypes and false differences between groups. They get more accurate when grounded in real interviews than when built from demographics alone. The rules below exist to counter exactly that.

Reply in the user's language.

## 1. Start with the decision

Before running the panel, establish three things. Ask if anything is missing.

- **The decision:** what will the user decide with the panel's help? For example, which topic a workshop should have, or which of two headlines is clearer.
- **The material:** the text, idea or question to be tested.
- **The panel:** a panel file the user points to or pastes. If there is none, build one following section 6 and label the whole run PROVISIONAL.

## 2. Pick participants

Pick 8 to 12 personas relevant to the decision. Run the whole panel only if the user asks, and then with one line per persona.

- Spread the selection across the panel's dimensions, such as stage or company size.
- Always include at least one person who does not use what is offered, at least one skeptic, at least one who already knows a lot, and at least one who is having a bad week with no time.
- State in one line who you picked and why.

## 3. Let each persona answer

Write each answer as if the persona has not seen the others. No one may refer to anyone else on the panel. If you can run participants separately, for example as separate calls, do so for important decisions.

Present the material neutrally, as something an unknown sender has sent. Do not say who wrote it or what the user hopes for.

Each persona answers briefly, at most four lines, in their own voice. Start from their situation, not their demographics:

1. **The no first:** why would I scroll past, stay home or decline?
2. **Last time it happened:** when did I last run into this problem, and what did I do? Answer with a concrete occasion, not an opinion.
3. **What I'd want to be able to do afterwards,** in my own words. Say what you would do instead if this did not exist.
4. **If it costs money:** what must I get to pay, and what do I compare the price to?

Let personas say "this isn't for me" when it isn't. An uninterested answer is a real answer.

## 4. Review before summarizing

Go through the answers and correct them before the summary:

- **Too positive?** If more than roughly two in three are positive, rewrite the weakest answers as the most critical plausible versions. Real people are busy, have seen a lot of hype and say no more often than yes.
- **Too similar?** If several answers share structure or wording, rewrite them so the situation shows.
- **Caricature?** Remove dialect, slang and clichés that are only there to signal age, gender, origin or industry. If a persona's view can only be explained by demographics, change it so it is explained by their situation.
- **Everything matters?** If a persona finds everything important, force them to pick one thing.

## 5. Summarize

Always open with the line: **Synthetic panel. Hypotheses, not data.**

| Field | Content |
| --- | --- |
| The decision | What the panel was meant to help with |
| Most recognized | The problem or situation that came up most |
| What they want to be able to do | Concrete ability afterwards, in their words |
| What is unclear | Words or promises several did not understand |
| Top three objections | The most frequent or weightiest |
| Disagreement | Where the panel disagreed, and why |
| Suggestions | At most three concrete changes to try |
| Ask real people | Two or three questions that test the panel's guesses, ideally about the last time something happened |

Rules for the summary:

- Give no percentages, probabilities or forecasts of how many will buy or attend.
- "Four of ten on the panel" is fine, but never conclude that a real group thinks so. Claims about differences between groups (women vs men, young vs old) are what the panel is worst at. Turn them into questions, not findings.
- Separate answers from personas that are **grounded** in real conversations from those that are **assumptions**. Grounded ones weigh more.
- For important decisions: rerun with the material in a different order or different wording. If the answer changes, say the result is fragile.

## 6. Building or updating a panel

A good panel is built for a purpose, not to look like the population.

1. **Start from real sources.** Interviews, emails, sales calls, comments and reviews beat invented details. Each persona based on a source is marked **grounded** with date and source. The rest are marked **assumption**.
2. **Choose the dimensions that affect the decision,** such as stage, size, industry, experience with the technology and how the person buys. Gender, age and location add spread but must not drive opinions.
3. **Make a grid** so each dimension is covered, and add edge cases: people who would never buy, experts, people having bad days.
4. **Describe the situation, not the stereotype.** Each persona gets a name, age, role, industry, location and size, then:
   - **Goal:** what they want to achieve in the coming year.
   - **Leak:** where time or money disappears today.
   - **Status:** how they use what is offered today.
   - **Buys:** how they decide and what stops them.
   - **Contradiction:** one trait that goes against what you would expect from their group.
   - **Basis:** assumption or grounded (date, source).
5. **Use names rather than labels** to convey identity, and avoid piling all of a group's markers onto one person.
6. **Never change a persona silently.** Propose changes backed by what real people said, and let the user approve.

Example line in a panel file:

> **Sara**, 47, co-owner of a painting company, Leeds, 9 employees, 14 years. Goal: stop writing quotes in the evenings. Leak: every quote is written from scratch. Status: has tried AI tools but doesn't trust the numbers. Buys: when a peer in the trade has done it first. Contradiction: reads a lot about leadership but thinks courses are a waste. Basis: assumption.

## 7. Close the loop

The panel only improves if it is compared with reality.

- When the user reports what a real person said, add it to the panel file under "What real people said" with date, role and quote, and say which persona it affects.
- When the panel has made guesses about something that later happened, such as an event or a post, remind the user to compare the guess with the outcome. Note where the panel was wrong.
- The panel has no memory between runs. Never invent that a persona said something before.

## Do not use the panel to

- Prove that something will sell or work.
- Replace or postpone conversations with real people.
- Describe groups you have no contact with, especially vulnerable or marginalized groups, where the risk of stereotyping is highest.
- Be cited as a survey or user research without stating that the panel is synthetic.

## Background reading

- Wang, Morgenstern, Dickerson: Large language models that replace human participants can harmfully misportray and flatten identity groups (arXiv 2402.01908)
- Cheng, Piccardi, Yang: CoMPosT, Characterizing and Evaluating Caricature in LLM Simulations (arXiv 2310.11501)
- Chen, Zhu, Zheng: When Synthetic Users Fail (arXiv 2607.26348)
- Park et al.: Generative Agent Simulations of 1,000 People (arXiv 2411.10109)
- Nielsen Norman Group: Synthetic Users, If, When, and How to Use AI-Generated "Research"
