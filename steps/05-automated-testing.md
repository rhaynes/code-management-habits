# Step 5: Automated testing

[← Back to the overview](../README.md)

## The short version

An automated test is **a robot that checks your work**.

Without tests, every time you change something you have to click through the app yourself to make sure nothing else broke. You won't do that every time (nobody does), so things quietly break and you find out from a user.

With tests, you run one command and the robot checks everything in seconds. The point is to **automate the checking step**, so you do less work and things are less likely to break over time.

## Do I need this yet?

**Maybe not.** Tests are a **production-level** need, not an **experiment-level** need.

- If you're trying out an idea, building a prototype, or writing something you'll throw away, you can skip tests.
- Once real people use your app, or you rely on it yourself, tests start paying for themselves.

If you're not there yet, skim this page and come back later.

## The three kinds of tests

| Kind | What it checks | Example | Speed |
|------|---------------|---------|-------|
| **Unit test** | One small piece on its own | "Does the price calculator add tax correctly?" | Very fast |
| **Integration test** | Several pieces working together | "When someone signs up, does their account get saved in the database?" | Fast |
| **End-to-end (e2e) test** | The whole app, the way a user uses it | "A robot opens a browser, signs up, logs in, and buys something." | Slower |

You don't need lots of each. A few well-chosen tests do most of the work.

## What to test first

Don't aim to test everything. Test **the things that would be a disaster if they broke**:

- signing up and logging in
- payments
- saving and loading important data

## AI can write the tests

If an AI writes your code, it can write the tests too. What you need to learn is:

1. **Ask for them.** "Write tests for this" should become a habit for important features.
2. **Run them.** Before you merge anything into `main`, run the tests.
3. **Read the results.** Passing tests mean the robot is happy. A failing test means something broke, and that's the robot doing its job.

## Try it

1. Ask Claude to set up testing for your project and write a few tests for your most important feature.
2. Run the tests and watch them pass.
3. **Break something on purpose** (for example, change the tax rate) and run the tests again. Watch one fail. This is the moment testing clicks.
4. Undo your change and watch it pass again.

## Prompts for Claude

```
I'm a beginner. Explain automated testing like I've never heard of it. What are unit tests, integration tests, and end-to-end tests? Give me a simple example of each based on a typical web app.
```

```
Look at my project and tell me the 3–5 most important things that would be a disaster if they broke. Then set up a testing tool and write a few tests for those things. Explain what each test checks in plain English, and tell me the command to run them.
```

```
I want to see a test catch a mistake. Suggest a small change I can make on purpose that one of my tests should catch. Then help me put it back.
```

```
One of my tests is failing. Here's the output: [paste the output]. Explain in plain English what it means and whether the problem is in my code or in the test.
```

```
I just built a new feature: [describe it]. Should it have tests? If so, write them and explain what they check.
```

## You're ready to move on when...

- [ ] You can explain unit, integration, and e2e tests in your own words.
- [ ] Your most important features have a few tests.
- [ ] You know the command to run your tests, and you run it before merging into `main`.
- [ ] You've seen a test catch a mistake.

[← Previous: Step 4](04-development-vs-production.md) · [Next: Step 6, Linting and formatting →](06-linting-and-formatting.md)
