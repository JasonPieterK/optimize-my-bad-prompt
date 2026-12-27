<p align="center"><img src="assets/hero.svg" width="840" alt="optimize-my-bad-prompt: Rough prompt in. Complete prompt out."></p>

<p align="center">
<img src="assets/skill.svg" alt="Claude Skill"> <img src="assets/license.svg" alt="License: MIT"> <img src="assets/qna.svg" alt="Built-in Q&A"> <img src="assets/gate.svg" alt="Never runs the prompt">
</p>

<p align="center"><a href="#flow">Flow</a> · <a href="#install">Install</a> · <a href="#use">Use</a> · <a href="#example">Worked example</a> · <a href="#rules">Rules</a> · <a href="#files">Files</a> · <a href="#license">License</a></p>

**Your two-line prompt is making the agent guess.** This skill finds the gaps, asks you about each one, and writes a short prompt that another agent can follow.

> [!TIP]
> Paste it as messy as it is. Fixing it is the skill's job.

<table>
<tr>
<td align="center" width="25%"><img src="assets/icons/c1.svg" width="40" height="40" alt=""><br><b>Your draft</b><br>Any quality</td>
<td align="center" width="25%"><img src="assets/icons/c2.svg" width="40" height="40" alt=""><br><b>Gap list</b><br>What is missing</td>
<td align="center" width="25%"><img src="assets/icons/c3.svg" width="40" height="40" alt=""><br><b>Questions</b><br>With a pick</td>
<td align="center" width="25%"><img src="assets/icons/c4.svg" width="40" height="40" alt=""><br><b>One block</b><br>Copy and paste</td>
</tr>
</table>

<a name="flow"></a>

## <img src="assets/icons/flow.svg" width="24" height="24" alt=""> Flow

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
    classDef ask fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    class A,D ask
    classDef work fill:#ede9fe,stroke:#7c3aed,color:#2e1065,stroke-width:2px
    class B,C,F work
    classDef gate fill:#fef3c7,stroke:#d97706,color:#451a03,stroke-width:2px
    class E,G gate
    classDef done fill:#dcfce7,stroke:#16a34a,color:#052e16,stroke-width:2px
    class H done
```

<a name="install"></a>

## <img src="assets/icons/install.svg" width="24" height="24" alt=""> Install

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

<a name="use"></a>

## <img src="assets/icons/use.svg" width="24" height="24" alt=""> Use

```text
Optimize my bad prompt: make my app faster and fix the login
```

| You say | It does |
|---|---|
| `whatever you think` | Picks, and lists the assumption |
| `just write it` | Stops asking and lists all assumptions |

<a name="example"></a>

## <img src="assets/icons/example.svg" width="24" height="24" alt=""> Worked example

A made-up case, to show the shape.

```mermaid
%%{init: {'themeVariables': {'actorBkg':'#ede9fe','actorBorder':'#7c3aed','actorTextColor':'#2e1065'}}}%%
sequenceDiagram
    participant You
    participant S as Skill
    rect rgba(37,99,235,0.14)
    You->>S: make my app faster and fix the login
    S->>You: Gaps: which app, what is slow, what breaks, done test
    S->>You: Questions, with a pick for each
    You->>S: Answers
    end
    rect rgba(124,58,237,0.14)
    S->>You: This is two jobs. Split into two prompts?
    You->>S: Keep one, login first
    end
    rect rgba(22,163,74,0.16)
    S->>You: Finished prompt
    end
```

| Stage | File |
|---|---|
| Before | [draft](example/draft.md) |
| Questions and answers | [qa](example/qa.md) |
| After | [prompt](example/prompt.md) |

<a name="rules"></a>

## <img src="assets/icons/rules.svg" width="24" height="24" alt=""> Rules

- **Never carries out** the prompt.
- **Only facts** you gave or it read. No invented features.
- **Unknown values** become placeholders. No secrets in prompts.
- **Short,** but no fact is cut.

<a name="files"></a>

## <img src="assets/icons/files.svg" width="24" height="24" alt=""> Files

```text
SKILL.md      the skill
templates/    gap checklist and prompt shape
example/      before, questions, after
assets/       banner, badges, icons
```

<a name="license"></a>

## <img src="assets/icons/license.svg" width="24" height="24" alt=""> License

[MIT](LICENSE). Icons: [Phosphor Icons](https://phosphoricons.com), MIT, see [assets/icons/LICENSE](assets/icons/LICENSE).
