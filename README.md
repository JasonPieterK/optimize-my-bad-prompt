# optimize-my-bad-prompt

![Claude Skill](assets/skill.svg) ![License: MIT](assets/license.svg) ![Built-in Q&A](assets/qna.svg) ![Never runs the prompt](assets/gate.svg)

A Claude skill that turns a rough prompt into a short, complete prompt for another agent. It questions you until nothing is missing.

## Contents

[Flow](#flow) · [Install](#install) · [Use](#use) · [Worked example](#worked-example) · [Rules](#rules) · [Files](#files) · [License](#license)

## Flow

```mermaid
flowchart TD
    A[Your rough prompt] --> B[Read files it mentions]
    B --> C[List the gaps]
    C --> D[Questions]
    D --> E{Any gap left?}
    E -- Yes --> D
    E -- No --> F[Write the prompt]
    F --> G{Clear to a fresh agent?}
    G -- No --> D
    G -- Yes --> H[One block to copy]
```

## Install

**Claude Code** (all your projects):

```bash
git clone https://github.com/JasonPieterK/optimize-my-bad-prompt ~/.claude/skills/optimize-my-bad-prompt
```

For one project only, clone into `.claude/skills/optimize-my-bad-prompt` inside it.

**claude.ai:** turn on code execution (Settings > Capabilities). Make a ZIP that holds the folder:

```bash
git clone https://github.com/JasonPieterK/optimize-my-bad-prompt
zip -r optimize-my-bad-prompt.zip optimize-my-bad-prompt -x '*/.git/*'
```

Then open Plugins (or Customize > Skills), add, and upload the ZIP. Menu names can differ; see [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use

```text
Optimize my bad prompt: make my app faster and fix the login
```

`whatever you think` lets it pick and list the assumption. `just write it` stops the questions.

## Worked example

A made-up case, to show the shape.

```mermaid
sequenceDiagram
    actor You
    participant S as Skill
    You->>S: make my app faster and fix the login
    S->>You: Gaps: which app, what is slow, what breaks, done test
    S->>You: Questions, with a pick for each
    You->>S: Answers
    S->>You: This is two jobs. Split into two prompts?
    You->>S: Keep one, login first
    S->>You: Finished prompt
```

| Stage | File |
|---|---|
| Before | [draft](example/draft.md) |
| Questions and answers | [qa](example/qa.md) |
| After | [prompt](example/prompt.md) |

## Rules

- It never carries out the prompt.
- Only facts you gave or it read. No invented features.
- Unknown values become placeholders. No secrets in prompts.
- Short, but no fact is cut.

## Files

```text
SKILL.md      the skill
templates/    gap checklist and prompt shape
example/      before, questions, after
assets/       badges
```

## License

[MIT](LICENSE)
