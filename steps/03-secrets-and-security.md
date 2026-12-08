# Step 3: Secrets and security

[← Back to the overview](../README.md)

## The short version

A **secret** is any password or key that gives access to something: an API key for an AI service, your database password, your payment provider (like Stripe) credentials. Whoever has the secret can use the service as you, and **you pay the bill**.

The rule: **secrets never go in your code, and never get committed to Git.**

## Why committing a secret is so bad

Remember that Git keeps a history of every commit. That's great for undoing mistakes, but it means **anything you commit stays in the history**, even if you delete it in a later commit. Someone can look back through the log and find it.

```
●───────────●───────────●
          Added       Deleted
          API key     API key   ← the key is still in the commit before this one
```

Getting something truly out of Git history is difficult, and once it's been pushed to GitHub you should assume someone has already copied it.

**If you ever commit a secret, the fix is to change the secret**: go to the service, cancel (revoke) the old key, and create a new one. Then the leaked key is useless. Deleting it from your code is not enough.

## Public vs. private repos

- A **public** repo can be seen by anyone on the internet.
- A **private** repo can only be seen by you and the people you invite.

Bots scan public GitHub repos all day looking for leaked keys, and they find them **within minutes**. People have woken up to thousands of dollars in charges from one leaked key.

**Make your repos private by default.** Only make one public when you mean to share it, and double-check it has no secrets in its history first. A private repo is a safety net, not a substitute for keeping secrets out of your code.

## Where secrets go instead: `.env` files

Instead of writing a secret into your code, put it in a file called **`.env`** ("dot env"):

```
OPENAI_API_KEY=sk-abc123...
DATABASE_PASSWORD=hunter2
```

Your code then reads the value by name (as an **environment variable**) instead of having the value written in it. When your app runs on a hosting service, you enter the same values in that service's settings page instead.

A common habit is to also keep a **`.env.example`** file that lists the names with no real values, so you (or a collaborator) know what's needed:

```
OPENAI_API_KEY=
DATABASE_PASSWORD=
```

## `.gitignore`: telling Git to look away

A **`.gitignore`** file is a list of files Git should pretend don't exist. They never get committed. Your `.env` file must be on that list:

```
.env
```

`.gitignore` is also used for other things that shouldn't be in Git, like big downloaded package folders (`node_modules/`) or system junk files (`.DS_Store`).

Note that `.gitignore` only stops files that **haven't been committed yet**. If a secret is already in your history, see the fix above.

## Watch out for AI tools

AI coding tools sometimes write keys straight into the code to "make it work." Check for this, and ask the AI to move them into a `.env` file. Also be careful about pasting real secrets into a chat at all.

## Try it

1. Check that all your repos on GitHub are private.
2. Look through your project for any keys or passwords written directly in the code.
3. Move them into a `.env` file and make sure `.env` is in your `.gitignore`.
4. If you find a secret that's already been committed, change that key at the service that issued it.

## Prompts for Claude

```
I'm a beginner. Explain what "secrets" are in an app (like API keys and passwords), and why committing them to Git is dangerous even if I delete them later. Keep it short.
```

```
Look through my project for any API keys, passwords, or other secrets that are written directly in the code. List what you find. Then help me move them into a .env file, update the code to read them from environment variables, and make sure .env is in my .gitignore. Explain each change.
```

```
Explain what a .gitignore file is and what should usually go in it for a [type of project, e.g. Next.js / Python] app. Then check my current .gitignore and tell me if anything is missing.
```

```
I think I accidentally committed an API key to GitHub. What should I do, in order? Start with the most urgent step.
```

```
Explain the difference between a public and a private GitHub repo, and help me check that my repos are set to private.
```

## You're ready to move on when...

- [ ] Your repos are private (unless you meant otherwise).
- [ ] There are no secrets written in your code.
- [ ] You have a `.env` file, and `.env` is in your `.gitignore`.
- [ ] You know that if a secret leaks, the fix is to change the key.

[← Previous: Step 2](02-ssh-keys.md) · [Next: Step 4, Development vs. production →](04-development-vs-production.md)
