# Overview

Cognitive debt is the gap between what a system does and why, and what the people responsible for it actually understand. It grows quickly when agents write the code. This skill finds it by asking you, not by guessing from who wrote each commit.

## How it works

1. You agree on what to review and over what period.
2. The agent reads the history, pull requests and project records, and picks the changes that would be most costly to misunderstand.
3. It asks you about six questions, which you answer from memory.
4. It writes a report showing which areas you understand least and how to close the gap.

You need `git`. The GitHub command-line tool (`gh`) is optional and lets the agent read pull request discussions.

## Ideas that matter

- The agent only reads what it reviews. It changes nothing there.
- It does not explain the changes until you have answered, so the result means something.
- The report is private.

## Documents

| Document | What it covers |
| --- | --- |
| [The skill](../SKILL.md) | The full instructions the agent follows |
| [Quick start](../README.md) | Installing and running it |
