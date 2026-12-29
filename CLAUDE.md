# template-template

<!--
  Starter file from template-agents (generate_claude_md). Copier never
  overwrites it on update, so fill it in and keep it current.
-->

The agent workflow (tickets, agents, git rules) is in `.claude/rules/agent-workflow.md`, which Claude Code loads automatically. This file describes the project itself. The agents rely on it for the layout, the commands, and the code conventions.

## Layout

- `copier.yml`: the questions, and the task that locks the flake.
- `template/`: the files of a generated template repository. Its own `template/template/` and `template/test/` are the starting point of the new template, not part of this one. Only `*.jinja` files are rendered; file names always are.
- `test/<case>/run_test.sh`: checks one generated project. `create-test-projects` in the `Justfile` generates it in `test/<case>/files/` (ignored by Git), with the answers of that case.
- `run-copier.sh`, `flake.nix`: the `nix run` wrapper, and the dev shell.

## Commands

- `just check` generates every test project and runs its checks. Run it before you consider work done.
- `just create-test-projects` only generates the test projects, to inspect them.
- Both need Nix, direnv, the network and a running Docker daemon, so run them outside the Claude Code sandbox. The tests run in a container, so that this repository doesn't interfere with the generated one.

## Conventions

- Commit messages: Conventional Commits, with `!` for changes that existing projects have to act on.
- The root `Justfile`, `flake.nix` and `run-copier.sh` resemble those in `template/`, but are separate files: check whether a fix applies to both.
- A new question or option needs a test case that covers it.
