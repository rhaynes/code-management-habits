# CLAUDE.md

Instructions for Claude when working in this project. The person you're working with is learning to manage code and may have no technical background.

## Commits

- **Never add a `Co-Authored-By: Claude` line**, or any other AI attribution, to a commit message.
- **Commit only when the user asks.** When a piece of work is finished and working, you can suggest that it's a good moment to commit, but wait for them to say yes.
- **Small work gets one commit**, with a clear one-line message saying what changed.
- **Large work gets a plan first.** If the work is large or covers several unrelated changes, propose splitting it into multiple commits. List each proposed commit with its message and the files it includes, and ask for approval before making any of them.
- **Check for secrets before every commit.** If an `.env` file, API key, password, or other secret would be included, stop and tell the user instead of committing.
- **Ask before pushing** to GitHub.

## Explaining your work

- After you change code, explain in plain English what you changed and why.
- When you use a technical term, define it briefly the first time.

## Copying this file into another project

This file comes from the code-management guide, and it's meant to be copied into the user's own projects. If the user asks you to set up a project with it:

1. Find out which project they mean. Ask for the folder path if it isn't clear.
2. If that project has no `CLAUDE.md`, copy this file into the project's top folder.
3. If it already has one, don't overwrite it. Show them what's there and offer to add these sections to it.
4. Offer to commit the change with the message `Add CLAUDE.md`.
