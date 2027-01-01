# assess-cognitive-debt

A skill for coding agents that measures how well you still understand the codebases or knowledge bases you are responsible for. It asks you questions about the most consequential recent changes, then writes a private report showing where your understanding is weakest.

## Quick start

For Claude Code:

```bash
git clone https://github.com/jaytoday/assess-cognitive-debt ~/.claude/skills/assess-cognitive-debt
```

Then open a repository and say:

> Assess my cognitive debt for the last two weeks.

Other agents: clone the repository into the folder your agent reads skills from, or ask the agent to read `SKILL.md` and follow it.

You need `git`. The GitHub command-line tool (`gh`) is optional and lets the agent read pull request discussions.

## More

See the [overview](docs/README.md).

## License

[MIT](LICENSE)
