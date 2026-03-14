# Symphony

Symphony turns project work into isolated, autonomous implementation runs, allowing teams to manage
work instead of supervising coding agents.

[![Symphony demo video preview](.github/media/symphony-demo-poster.jpg)](.github/media/symphony-demo.mp4)

_In this [demo video](.github/media/symphony-demo.mp4), Symphony monitors a Linear board for work and spawns agents to handle the tasks. The agents complete the tasks and provide proof of work: CI status, PR review feedback, complexity analysis, and walkthrough videos. When accepted, the agents land the PR safely. Engineers do not need to supervise Codex; they can manage the work at a higher level._

> [!WARNING]
> Symphony is a low-key engineering preview for testing in trusted environments.

## How it works

1. **Poll** — Symphony watches your Linear board for issues in actionable states.
2. **Isolate** — Each issue gets its own workspace cloned from your repository.
3. **Run** — A coding agent (e.g. Codex) receives a workflow prompt and works on the issue autonomously.
4. **Handoff** — The agent transitions the issue through your defined workflow states (e.g. `In Progress` → `Human Review` → `Merging`).
5. **Land** — Once approved, the agent merges the PR and marks the issue `Done`.

The workflow policy lives in a `WORKFLOW.md` file that you keep in your repo, so teams version the
agent prompt and runtime settings alongside their code.

## Key documents

| Document | Description |
|----------|-------------|
| [`SPEC.md`](SPEC.md) | Language-agnostic specification for building a Symphony implementation |
| [`elixir/README.md`](elixir/README.md) | Setup and usage guide for the reference Elixir implementation |
| [`elixir/WORKFLOW.md`](elixir/WORKFLOW.md) | Example workflow contract with all configuration options |

## Running Symphony

### Requirements

Symphony works best in codebases that have adopted
[harness engineering](https://openai.com/index/harness-engineering/). Symphony is the next step --
moving from managing coding agents to managing work that needs to get done.

### Option 1. Make your own

Tell your favorite coding agent to build Symphony in a programming language of your choice:

> Implement Symphony according to the following spec:
> https://github.com/openai/symphony/blob/main/SPEC.md

### Option 2. Use our experimental reference implementation

Check out [elixir/README.md](elixir/README.md) for instructions on how to set up your environment
and run the Elixir-based Symphony implementation. You can also ask your favorite coding agent to
help with the setup:

> Set up Symphony for my repository based on
> https://github.com/openai/symphony/blob/main/elixir/README.md

## Architecture overview

```
┌─────────────────────────────────────────────────────┐
│                     Symphony                        │
│                                                     │
│  ┌──────────────┐      ┌────────────────────────┐  │
│  │ Issue Tracker│      │      Orchestrator       │  │
│  │   (Linear)   │◄────►│  - Poll on cadence      │  │
│  └──────────────┘      │  - Dispatch to agents   │  │
│                        │  - Retry / reconcile    │  │
│                        └──────────┬─────────────┘  │
│                                   │                 │
│              ┌────────────────────┼───────────┐     │
│              ▼                    ▼           ▼     │
│  ┌─────────────────┐  ┌─────────────────┐  ...     │
│  │  Agent (issue A)│  │  Agent (issue B)│          │
│  │  workspace/A    │  │  workspace/B    │          │
│  └─────────────────┘  └─────────────────┘          │
└─────────────────────────────────────────────────────┘
```

Each agent runs inside an isolated workspace and uses a coding agent (e.g. Codex) driven by the
`WORKFLOW.md` prompt. Symphony does not embed business logic for ticket operations — that lives in
the workflow prompt and agent tooling.

## Contributing

Symphony is an engineering preview. Contributions, feedback, and alternative implementations are
welcome:

1. Fork the repository and create a branch for your change.
2. Follow the workflow described in [`SPEC.md`](SPEC.md) when adding features to the reference
   implementation.
3. Open a pull request with a clear description of the change and why it matters.

If you build your own Symphony implementation in another language, we'd love to hear about it.

---

## License

This project is licensed under the [Apache License 2.0](LICENSE).
