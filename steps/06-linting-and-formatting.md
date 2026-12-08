# Step 6: Linting and formatting

[← Back to the overview](../README.md)

## The short version

This is the easiest step. It's mostly a one-time setup that keeps your code consistent and catches simple mistakes automatically.

- A **formatter** tidies up how code *looks*: spacing, indentation, line breaks, quote marks. Like auto-correct for layout. It never changes what the code does.
- A **linter** is a spell-checker for code. It reads your code and flags likely mistakes: a variable you named but never used, a typo in a name, a piece of code that can never run.

## Why bother?

- **Consistency.** When AI tools and different sessions write code in different styles, a formatter makes it all look the same. That makes changes easier to read in Git, because the diff shows real changes instead of spacing shuffles.
- **Free mistake-catching.** A linter catches a whole class of bugs before you ever run the app.
- **It costs almost nothing.** Set it up once and it runs on its own, or with one command.

## Common tools

You don't need to pick these yourself (Claude can), but you'll see the names:

| Language | Formatter | Linter |
|----------|-----------|--------|
| JavaScript / TypeScript | Prettier | ESLint |
| Python | Ruff (does both) | Ruff |

## Try it

1. Ask Claude to set up a formatter and linter for your project.
2. Run the formatter once over everything, and commit that as its own commit ("Format all code"), so later changes stay easy to read.
3. Run the linter and look at what it finds. Ask Claude to explain anything that's unclear.
4. Optional: ask Claude to make your editor format files automatically when you save.

## Prompts for Claude

```
I'm a beginner. Explain what a linter and a formatter are, and how they're different, in a few sentences.
```

```
Set up a formatter and a linter for my project, using the standard tools for this language. Keep the setup simple. Tell me the commands to run each one, and set up my editor to format on save if possible.
```

```
I ran the linter and got these warnings: [paste the output]. Explain what each one means in plain English, and tell me which ones actually matter.
```

## You're ready to move on when...

- [ ] Your project has a formatter and a linter set up.
- [ ] You know the commands to run them.

[← Previous: Step 5](05-automated-testing.md) · [Next: Step 7, Continuous integration →](07-continuous-integration.md)
