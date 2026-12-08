# Step 2: SSH keys

[← Back to the overview](../README.md)

## The short version

When your computer sends code to GitHub, GitHub needs to know it's really you. Instead of a password, developers usually use an **SSH key**. An SSH key is really two files that work as a pair:

- a **public key**, which you can share with anyone
- a **private key**, which you never share with anyone

> [!CAUTION]
> ## 🔒 Never share your private key. With anyone. Ever.
>
> Your private key is the file **without** `.pub` at the end (for example, `id_ed25519`). Anyone who has it can get into your GitHub account and change or delete your code, just as if they were you.
>
> - Don't paste it into a chat, an email, or a message.
> - Don't give it to an AI tool, even to "help fix a problem."
> - Don't put it in your code or commit it to Git.
> - Don't upload it anywhere.
>
> Nobody legitimate will ever ask for it, including GitHub, Claude, or a helpful stranger. **If you think it has leaked, delete that key from GitHub's settings and make a new one.**

This feels strange at first, because most of us only know passwords. A password is one secret that both you and the website know. An SSH key works differently, and it's worth slowing down to understand it.

## The padlock analogy

Imagine you have a padlock and the only key that opens it.

- **The public key is the padlock.** You can hand out copies to anyone. You give one to GitHub and say "this is mine." Someone who has your padlock can't do anything harmful with it.
- **The private key is the only key that opens it.** It stays on your computer and never leaves.

When you connect, GitHub essentially says "here's your padlock, prove you can open it." Your computer proves it with the private key, **without ever sending the private key over the internet**. That's why it's safer than a password: there's nothing secret to steal in transit, and nothing secret stored on GitHub.

## The rules

- **Never share your private key.** (Yes, again. See the red box above.)
- **Sharing your public key is fine.** That's what it's for.
- **Tell them apart by the name.** They're usually stored in a hidden folder called `.ssh` in your home folder:
  - `id_ed25519.pub` is the **public** key ("pub" for public).
  - `id_ed25519` (with no `.pub`) is the **private** key.
- **One key per computer is normal.** If you get a new laptop, make a new key and add it to GitHub. If a laptop is lost or stolen, remove its key from GitHub's settings.
- **A passphrase is optional.** When you create the key you'll be asked for one. A passphrase adds an extra lock on the key file itself, but most people leave it blank (just press Enter). Your computer's login password and disk encryption already protect the file.

## Do I need this right now?

If you only use GitHub Desktop, it can sign in through your browser, so you can skip this for now. You'll need an SSH key once you use the command line, or AI coding tools that run Git commands for you (like Claude Code). Learn it now anyway; it comes up constantly.

## Try it

Ask Claude to walk you through it (the prompts are below). The steps are:

1. Create a key pair on your computer.
2. Copy the **public** key (the `.pub` file).
3. Paste it into GitHub under **Settings → SSH and GPG keys → New SSH key**.
4. Test the connection.

## Prompts for Claude

```
I'm a beginner and I only understand passwords. Explain public and private keys (SSH keys) using a simple real-world analogy. Why is this safer than a password? Keep it short.
```

```
Walk me through creating an SSH key and adding it to my GitHub account. I'm on [Mac / Windows]. Go one step at a time, explain what each command does before I run it, and wait for me to finish each step.
```

```
I have two files in my .ssh folder. Which one is my public key and which one is my private key? Which one do I give to GitHub, and which one must I never share?
```

```
I'm getting a "Permission denied (publickey)" error when I push to GitHub. Help me figure out what's wrong, one step at a time. Don't ask me to paste my private key.
```

## You're ready to move on when...

- [ ] You can explain the difference between your public and private key in your own words.
- [ ] Your public key is added to GitHub.
- [ ] You know where your private key lives, and that it never leaves your computer.

[← Previous: Step 1](01-git-and-github.md) · [Next: Step 3, Secrets and security →](03-secrets-and-security.md)
