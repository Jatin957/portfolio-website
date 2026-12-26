# Build your portfolio with agents

An agent here is one text file in `.claude/agents`. It has a name, a description (when to use it), the tools it may use, and its instructions.

You will use three agents. Each one does one job and passes a file to the next:

1. content-writer: reads `about-me.md`, writes `content.md` (already made, as your example)
2. site-builder: reads `content.md`, writes `index.html` and `style.css` (you make this)
3. site-checker: reads everything and lists problems (you make this)

## Step 1: Get Claude Code ready in VS Code
1. Press Ctrl+Shift+X, search "Claude Code", and install the one by Anthropic.
2. Open any file, click the orange Claude icon at the top right, and sign in. It needs a paid Claude plan, or a Claude Console account where you pay for what you use.

## Step 2: Run your first agent
1. Fill in `about-me.md` and save it (Ctrl+S).
2. Open `.claude/agents/content-writer.md` and read it. This is a full agent.
3. In the Claude panel, type: `Use the content-writer agent to write content.md`
4. Read `content.md`. If you do not like the style, change a rule in the agent file and run it again. This is how you improve an agent.

## Step 3: Make your own agent, site-builder
1. Right-click the `agents` folder, choose New File, and name it `site-builder.md`.
2. Paste this, then change the look rules to your taste:

```
---
name: site-builder
description: Builds the portfolio web page. Use when content.md is ready or the design must change.
tools: Read, Write, Edit
---

You build a one-page portfolio website.

Steps:
1. Read `content.md`, and the Style part of `about-me.md`.
2. Write `index.html` and `style.css`.

Rules:
- Use the words from `content.md`. Do not add new facts.
- Use plain HTML and CSS only.
- It must look good on a phone and on a laptop.
- Look: clean, lots of space, one main colour.
```

3. Save it, and type: `Use the site-builder agent to build the website`
4. Double-click `index.html` in File Explorer to see your website.

## Step 4: Write one by yourself, site-checker
Make `site-checker.md` in the same way, but write the instructions yourself. Ideas:
- Give it only `tools: Read, Grep, Glob`, so it can find problems but cannot change files.
- Ask it to check spelling, broken links, and any fact that is not in `about-me.md`.

Then type: `Use the site-checker agent, then ask site-builder to fix what it finds`

If Claude cannot find a new agent, close and reopen VS Code.
