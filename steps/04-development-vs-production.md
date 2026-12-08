# Step 4: Development vs. production

[← Back to the overview](../README.md)

## The short version

- **Production** ("prod") is the real, live app that real people use.
- **Development** ("dev") is a safe place where you build and test things, and where breaking stuff is fine.

You need both. If you experiment directly on the live app, every mistake is a mistake your users see. The most painful version is when a test accidentally deletes or changes real users' data.

## Main is production

Remember `main` from [Step 1](01-git-and-github.md)? The simple rule:

> **Whatever is on `main` is what's live in production.**

So `main` should always work. You don't experiment on `main`. You experiment on a branch.

## The workflow: branch, test, merge

This is where branches come back in. Every time you start something new:

1. **Branch off `main`.** Create a new branch for the feature, like `add-dark-mode`.
2. **Build and test on the branch.** Commit as often as you like. `main` (and your live app) is untouched.
3. **Merge into `main` when it works.** Your feature goes live.

```
main:          ●─────────────────────────●  ← live app updates here
                \                       /
add-dark-mode:   ●──────●──────●──────●
                 build, break things, fix, test
```

If the experiment doesn't work out, just abandon the branch. `main` never knew it existed.

On GitHub, merging usually happens through a **pull request** (PR): a page that shows exactly what the branch changes before you merge it. It's a good moment to look over the changes, or to ask an AI to review them.

## Separate everything, not just the code

A test version of your app should use **test versions of everything it connects to**:

- **A separate database.** So testing never touches real user data. This one matters most.
- **Test API keys.** Many services (Stripe, for example) give you test keys, so fake purchases don't charge real cards.
- **Separate `.env` values.** Your dev `.env` points at the test database and test keys; production's settings point at the real ones.

Many hosting services (like Vercel or Netlify) can give each branch its own **preview** link, so you can click around the new version before it goes live.

## Try it

1. Write down what "production" is for your app: where it's hosted, and which database and services it uses.
2. Set up a separate test database and test API keys for development.
3. Make your next feature on a branch, and merge it into `main` only when it works.

## Prompts for Claude

```
I'm a beginner. Explain the difference between development and production for a web app, and why I shouldn't test changes on my live app. Use an everyday analogy.
```

```
Here's how my app is set up: [where it's hosted, what database, what services like Stripe or OpenAI]. Help me set up a separate development environment, with its own database and test keys, so I can't break the live app. Go one step at a time.
```

```
Walk me through the branch workflow: create a branch off main, make changes, open a pull request on GitHub, and merge it into main. I use [GitHub Desktop / the command line]. Explain each step.
```

```
I'm about to merge my branch into main, which will go live. Review the changes in this branch and tell me anything that looks risky or that I should test first.
```

```
Does my hosting service, [name], support preview deployments for branches? If so, help me set them up.
```

## You're ready to move on when...

- [ ] You know where production lives and what it connects to.
- [ ] Development uses its own database and test keys.
- [ ] You build new features on a branch and merge them into `main` when they work.

[← Previous: Step 3](03-secrets-and-security.md) · [Next: Step 5, Automated testing →](05-automated-testing.md)
