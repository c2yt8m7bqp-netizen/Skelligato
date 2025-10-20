# Lesson 1: Your First Commit

## What is Git and GitHub?

**Git** is like a time machine for your code. It tracks every change you make, so you can:
- Go back to earlier versions
- See what changed and when
- Work on multiple versions at once

**GitHub** is where you store your Git projects online so you can:
- Access them from anywhere
- Share with others
- Collaborate on projects

## What is a Commit?

A **commit** is like saving a checkpoint in a video game. It captures the current state of your files with a message describing what you changed.

Think of commits as entries in a diary:
- "Added contact form"
- "Fixed login bug"
- "Updated homepage design"

## Your First Exercise

Let's create your first file and commit it!

### Step 1: Create a file about yourself

Create a file called `about-me.txt` with:
- Your name (or username)
- What you want to learn
- A fun fact about yourself

### Step 2: Check what changed

After creating the file, you'll use `git status` to see what Git noticed.

### Step 3: Stage your changes

"Staging" is like putting items in a shopping cart before checkout. You choose what to include in your commit.

Use: `git add about-me.txt`

### Step 4: Commit your changes

Now create your checkpoint with a message:

`git commit -m "Add my personal introduction"`

### Step 5: Push to GitHub

Send your commit to GitHub so it's saved online:

`git push`

## Good Commit Message Tips

- Start with a verb: "Add", "Fix", "Update", "Remove"
- Keep it short but descriptive
- Explain WHAT changed, not HOW you did it

**Good examples:**
- "Add user profile page"
- "Fix broken navigation links"
- "Update README with installation steps"

**Bad examples:**
- "changes" (too vague)
- "asdfasdf" (meaningless)
- "Fixed the bug where the thing didn't work when I clicked the button and it crashed" (too long)

## Try It Now!

Tell me you're ready, and I'll help you:
1. Create your `about-me.txt` file
2. Make your first commit
3. Push it to GitHub

Or if you want to try yourself first, go ahead! I'm here if you need help.

---

**Next Lesson:** Once you've completed this, we'll learn about branches!
