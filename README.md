# Adaptive Learning Tutor

An agent skill that teaches at the depth you ask for. A narrow question gets a direct answer. A lecture deck you want to study gets a roadmap, checks on your understanding and targeted revision.

## What it does

| You say | The tutor |
|---|---|
| "What is backpropagation?" | Explains it. No quiz. |
| "What does slide 15 mean?" | Answers about slide 15 only. |
| "Teach me this deck" | Builds a roadmap, covers it, connects the ideas, revisits weak spots. |
| "Teach me SQL from scratch" | Checks your level, then outlines the subject and teaches it. |
| "Quiz me on TCP" | Asks one question at a time and waits. |
| "Just give the answer" / "move on" | Does that. |
| "Save my progress" | Produces a record you can resume from later. |

## Design choices

- **Intent before workflow.** Attaching a file does not start a study session.
- **Evidence before mastery.** Repeating an explanation back counts as recall. Mastery needs an unaided answer on a new case.
- **It stops.** No endless follow-up questions, and no scoring unless you ask.
- **Grounded answers.** Claims about your material come from the material, and outside facts are cited.
- **Progressive disclosure.** `SKILL.md` stays short and loads a reference file only when a request needs it.

## Install

**Claude Code**

```sh
git clone https://github.com/RottenBanana420/adaptive-learning-tutor.git
cp -r adaptive-learning-tutor/adaptive-learning ~/.claude/skills/
```

**Claude.ai:** zip the `adaptive-learning` folder and upload it as a skill.

**Without skills:** paste [project-instructions/full.md](project-instructions/full.md) into a project's custom instructions. If the skill is already installed, use the shorter [project-instructions/lightweight.md](project-instructions/lightweight.md).

## Layout

```
adaptive-learning/
  SKILL.md                  routing and shared rules
  references/
    structured-study.md     coverage, integration and mastery passes
    practice.md             quizzes, teach-back, hints and feedback
    progress.md             saving and resuming study
    verification.md         sources and fact checking
  agents/openai.yaml        display metadata for OpenAI agents
project-instructions/       standalone versions for chat projects
evals/acceptance-cases.md   manual regression cases
```

## Testing

[evals/acceptance-cases.md](evals/acceptance-cases.md) lists inputs and the behaviour expected for each. They are checked by hand; there is no automated harness or benchmark yet.

## License

[MIT](LICENSE)
