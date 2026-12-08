# Step 1: Git and GitHub

[← Back to the overview](../README.md)

## The short version

**Git** is a program on your computer that keeps a history of your project. Think of it as an undo button for your whole project, combined with a diary of every change you've made.

**GitHub** is a website that stores a copy of your Git project in the cloud. If your laptop dies, your code is safe. It's also how you share code with other people (or with AI tools).

They're different things: Git is the tool, and GitHub is a place to keep what the tool makes. A project tracked by Git is called a **repository**, or **repo** for short.

## Commits: saving a snapshot

A **commit** is a saved snapshot of your project at one moment, with a short note saying what changed. For example:

```
Add signup page
Fix bug where the login button did nothing
Change homepage colors to blue
```

Commits are your checkpoints. If something breaks, you can go back to any earlier commit, the way a video game lets you reload a save.

Good habits:

- **Commit every time something works.** Small, frequent commits are better than one giant one.
- **Write a one-line message saying what changed.** Your future self will thank you.
- **Push to GitHub often.** "Pushing" sends your commits up to GitHub, so there's a copy that isn't on your laptop.

## Main: your project's official history

Your commits line up one after another to form a **log**, a timeline of every change. The main timeline is called **`main`**. It's the official version of your project.

```
main:  ●───────●───────●───────●
     Start   Add     Fix     Change
     project signup  login   colors
```

## Branches (this can wait)

A **branch** is a side timeline that splits off from `main`. You can make changes there without touching `main`, then bring them back in (called **merging**) when they're ready.

```
main:     ●───────●───────────────●  ← merge the finished feature back in
                   \             /
side-quest:         ●─────●─────●
                  try a new feature
```

Branches are useful for working with other people, or for "side quests" where you want to try something risky. **You don't need them yet.** They come back in [Step 4](04-development-vs-production.md).

## Try it

1. Make a free account on [github.com](https://github.com).
2. Install [GitHub Desktop](https://desktop.github.com). It's a friendly app for Git, so you don't need to type commands yet.
3. Put one of your projects in a repo and push it to GitHub. (Make the repo **private** for now. [Step 3](03-secrets-and-security.md) explains why.)
4. Make a small change, commit it with a message, and push again.
5. Then break something on purpose, and use Git to get back to the working version. Once you've done this, you'll trust Git.

## Prompts for Claude

```
I'm a complete beginner with no technical background. Explain what Git is and what GitHub is, and how they're different. Use an everyday analogy and keep it short.
```

```
I'm new to Git. Explain what a commit is, what "main" is, and what "pushing" means. Then walk me through making my first commit and pushing it to GitHub using GitHub Desktop, one step at a time. Wait for me to finish each step before giving the next one.
```

```
I just broke my project and I want to go back to the version from my last commit. I use GitHub Desktop. Walk me through it slowly, and explain what each step does.
```

```
What makes a good commit message? Show me some good and bad examples. Here's what I just changed: [describe your change]
```

```
I keep hearing about Git branches. Explain what they are and when a solo beginner would actually want one. Keep it short; I just want the idea, not the details.
```

## You're ready to move on when...

- [ ] Your project is on GitHub.
- [ ] You've made a few commits with clear messages.
- [ ] You've rolled back a change at least once.

[Next: Step 2, SSH keys →](02-ssh-keys.md)
