# Step 7: Continuous integration (CI)

[← Back to the overview](../README.md)

## The short version

This is a **stretch goal**. Come back to it once you have tests ([Step 5](05-automated-testing.md)) and a linter ([Step 6](06-linting-and-formatting.md)).

So far, running tests and the linter depends on you remembering to do it. **Continuous integration (CI)** means a computer in the cloud does it for you, automatically, every time you push code to GitHub.

It's the point where all the earlier steps start running on their own.

## How it works on GitHub

GitHub has a built-in CI tool called **GitHub Actions**. You add a small settings file to your repo that says, roughly:

> "Every time someone pushes code or opens a pull request, start up a fresh computer, install the project, run the linter, and run the tests."

Then on GitHub you'll see:

- a **green check** ✅ next to a commit or pull request when everything passed
- a **red X** ❌ when something failed, with a link to the details

Combined with the branch workflow from [Step 4](04-development-vs-production.md), you get a strong safety net: **if a pull request has a red X, don't merge it into `main`.** You can even tell GitHub to block merging until the checks pass.

## Why it's worth it eventually

- You can't forget to run the tests.
- Problems are caught before they reach `main`, and so before they reach production.
- It checks every change the same way, whether it came from you or from an AI tool.

## Try it

1. Ask Claude to set up a GitHub Actions workflow that runs your linter and tests.
2. Push it to GitHub and watch it run in the **Actions** tab of your repo.
3. Open a pull request with a deliberate mistake, and watch the check fail.
4. Optional: turn on branch protection so `main` can only receive changes that pass.

## Prompts for Claude

```
I'm a beginner. Explain what continuous integration (CI) is and what GitHub Actions does, in plain English. Why would a solo builder want it?
```

```
Set up a GitHub Actions workflow for my project that runs the linter and the tests on every push and every pull request. Explain what each part of the file does, in plain English.
```

```
My GitHub Actions check failed. Here's the output: [paste the output]. Explain what went wrong and help me fix it.
```

```
Help me set up branch protection on GitHub so nothing can be merged into main unless the CI checks pass. Walk me through the settings one step at a time.
```

## You're done when...

- [ ] Your tests and linter run automatically on GitHub for every push.
- [ ] You check for a green check before merging into `main`.

That's the full set. You now have an undo button, safe secrets, a safe place to experiment, and robots checking your work. Go build. 🎉

[← Previous: Step 6](06-linting-and-formatting.md) · [Back to the overview](../README.md)
