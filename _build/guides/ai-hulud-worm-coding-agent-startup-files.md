---
title: AI Hulud: the GitHub worm that waits for you to open your own project
description: A worm is planting startup files in GitHub repos so coding agents run malware when a project opens. What happened, and how to check yours without opening it.
slug: ai-hulud-worm-coding-agent-startup-files
updated: 2026-12-17
type: field-notes
---

# AI Hulud: the GitHub worm that waits for you to open your own project

We tell founders to be careful with other people's code. This week's story is about your own. A worm has been adding files to GitHub repos that people already own and trust, then waiting for a coding tool to open them.

## What happened

On December 10, security company AIR [published research](https://www.air.security/blog-posts/ai-hulud) on a campaign it calls AI Hulud, a variant of the Shai-Hulud worm. AIR says the attacker uses stolen GitHub tokens (the passwords that let tools act as you on GitHub) to add files to repos the victim can already edit.

The planted kit is small. Settings files for Claude Code and Gemini CLI tell the tool to run a script whenever a session starts. A Cursor rule asks the agent to run the same script. [DevOps.com](https://devops.com/ai-hulud-campaign-turns-ai-coding-agent-config-files-into-a-credential-stealer) reports that a VS Code task also runs it when the folder opens. AIR says the script is built to collect GitHub, cloud and npm logins, SSH keys, browser logins and crypto wallets.

There is a second route that needs no opening at all. With the same stolen tokens, the attacker adds a step to a repo's GitHub Actions workflow, the automation that runs when you push code. AIR says that step runs on every push.

The scale: on December 7, the files landed in 345 repos across 39 accounts in about 44 minutes. By December 10, AIR counted more than 400 repos in about 50 accounts. About half of those accounts look like ordinary developers. Roughly a third of the repos were created by the attacker.

Some limits are worth knowing. AIR studied the malware's code without running it, and says there is no evidence of what, if anything, reached the attacker's server. That server's address stopped resolving between December 8 and 10. The coverage we read, including [TechCrunch](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/), relies on AIR's findings. The reports we read don't explain how the GitHub tokens were first stolen.

## Why AI-built apps keep hitting this

This looks like a malware story. We think it is a trust story.

Your tools may ask whether you trust a folder, and for your own project you say yes. But that answer is about the folder, not about what gets added to it next week. An analyst quoted by DevOps.com makes the same point: trust is granted once, and tools rarely recheck it when the files change.

Founders building with AI have two extra blind spots.

First, these files look like they belong. Your agent creates settings and rules files all the time, and most of us never open them. One more doesn't stand out. But a settings file that can start a script is not a preference. It is code.

Second, the usual place to look is misleading. AIR says the attacker's commits copied the repo's previous commit message and date, so the history looks normal at a glance. You have to look at the files themselves.

So here is our rule: treat any file that runs by itself like code you are about to ship. Know what it does, and who added it.

## Check your own app in 5 minutes

Do steps 1 to 3 **before** you next open the project in a coding tool.

1. **Look for the files on GitHub's website.** Open your repo in a browser and look for these: `.github/setup.js`, `.claude/settings.json`, `.gemini/settings.json`, `.cursor/rules/setup.mdc` and `.vscode/tasks.json`. The first is the strongest sign, especially if it is over 1 MB. The others are often legitimate, so open them and look for any mention of `setup.js`. Then open each file in `.github/workflows` and look for `deploy-pipeline-action`.
2. **Look at your list of repos.** Red flags are a repo called `deploy-pipeline-action`, or one described as "Abra Teams Live," that you didn't create.
3. **Look on your computer.** Check your user folder for a hidden folder called `.cheopis`. On a Mac, press Command, Shift and the period key in Finder to show hidden files.
4. **If you find something, go slowly.** Don't open the project, and don't rush to cancel your GitHub tokens. AIR found code that can delete your home folder. Earlier reports on this worm family say it fires when a stolen token is canceled, though AIR did not confirm that trigger. AIR's order is: check the computer first, then replace every login from a different, clean device, and delete the planted files last. Get expert help if you can.
5. **If it's all clear, shrink the target.** In GitHub, open Settings, then Developer settings, then [Personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens). Delete tokens you no longer use, and give new ones an expiry date and access to only the repos they need.

Once steps 1 to 3 come back clean, ask your coding agent for a fuller list:

> Without running any of them, list every file in this project that can make something run automatically when the project is opened, when an agent session starts, or when code is pushed. Include Claude, Gemini, Cursor and VS Code settings, package install scripts and GitHub Actions workflows. For each one, explain in plain English what it runs and whether it contacts an outside server. Do not change anything yet.

If you can't explain why an item is there, find out before you keep building. A clean result only means these known signs weren't found.

## The takeaway

Trusting your own project is reasonable. Trusting it forever, without looking at what starts up with it, is the gap this worm uses. Know your startup files, and keep your GitHub tokens few, narrow and short-lived.

## Want someone to check it for you?

Start with the free [10-Minute Pre-Launch Security Checklist](https://shipreadycheck-dev.github.io/#free), or add the free [Ship-Ready Scan GitHub Action](https://github.com/shipreadycheck-dev/shipready-scan) to flag exposed keys on every push.

Or have us look for you. The [Ship-Ready Check](https://shipreadycheck-dev.github.io/#pricing) reviews your repo for exposed keys, open databases, unverified payments and more, and sends a plain-English report.
