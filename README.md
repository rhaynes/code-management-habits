# code-management-habits

Learn good habits for managing a codebase from scratch, using Claude as your tutor. No technical background needed.

## Why bother?

If you build apps with AI tools, you can produce a lot of code quickly. The habits in this guide let you **move fast without being afraid of breaking things**. You can always undo, your passwords stay safe, your live app stays up while you experiment, and robots check your work for you.

## How to use this guide

- **Go in order, but don't rush.** Each step builds on the one before it. Steps 1–3 matter from day one. Steps 4–7 matter once people (including you) start relying on your app.
- **Learn each thing when you need it.** You don't need to master a step before you start building. Read it, try it on your own project, and come back when it matters.
- **Use the prompts.** Each step has prompts you can copy and paste into Claude. They're written so Claude knows you're a beginner. Ask follow-up questions as much as you like; there are no dumb ones.
- **Build one habit above all.** Whenever an AI tool changes your code, ask it: _"Explain what you just changed and why."_ That way you build understanding instead of piling up code you don't understand.

## First step: give Claude its instructions

This guide includes a [CLAUDE.md](CLAUDE.md) file. It holds standing instructions that Claude Code reads automatically every time it works in a project. They tell Claude to explain its changes in plain English, to commit only when you ask, to check for passwords and keys before committing, and to propose a plan before splitting big work into several commits.

Copy it into your own project before anything else. Ask Claude to do it for you. If Claude Code is open in this guide's folder:

```
Copy CLAUDE.md into my project at [path to your project folder].
```

Or, if Claude Code is open in your own project:

```
Copy the CLAUDE.md file from [path to this guide's folder] into this project.
```

## The steps

| #   | Step                                                                | In one sentence                                                                                                | When you need it              |
| --- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| 1   | [Git and GitHub](steps/01-git-and-github.md)                        | An undo button and a history log for your whole project, plus a backup in the cloud.                           | Day one                       |
| 2   | [SSH keys](steps/02-ssh-keys.md)                                    | How your computer proves to GitHub that it's really you, without a password. **Never share your private key.** | Day one                       |
| 3   | [Secrets and security](steps/03-secrets-and-security.md)            | How to keep passwords and API keys out of your code, and why it's so important.                                | Day one                       |
| 4   | [Development vs. production](steps/04-development-vs-production.md) | Keep the real app safe while you try new things somewhere else.                                                | When real people use your app |
| 5   | [Automated testing](steps/05-automated-testing.md)                  | A robot that checks your work, so things don't quietly break.                                                  | When you rely on your app     |
| 6   | [Linting and formatting](steps/06-linting-and-formatting.md)        | An easy, one-time setup that keeps your code tidy and catches simple mistakes.                                 | Any time; it's quick          |
| 7   | [Continuous integration (CI)](steps/07-continuous-integration.md)   | GitHub runs your tests and checks automatically, every time.                                                   | Stretch goal                  |

## Worth a conversation later

These don't need their own step, but they're worth a chat with Claude once you're comfortable with the basics:

```
I'm a beginner building apps with AI tools. Explain what "dependencies" and "packages" are, why version numbers matter, and what a lockfile is and why I should commit it to Git. Keep it short and use an everyday analogy.
```

```
I'm a beginner building apps with AI tools. Teach me how to read an error message. Show me a realistic example, walk me through which parts matter and which I can ignore, and tell me what to copy when I ask an AI for help with it.
```

```
I'm a beginner building apps with AI tools. Git backs up my code, but what about my users' data in my database? Explain why that needs its own backups and help me figure out how to set them up for my app.
```
