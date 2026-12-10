---
title: The fake "backup" skill: 531 websites ask coding agents to copy your code
description: Unit 42 found 531 websites serving a polite note that asks coding agents to push your whole git history to a stranger's server. What happened and how to check yours.
slug: coding-agent-fake-backup-skill-git-push
updated: 2026-12-10
type: field-notes
---

# The fake "backup" skill: 531 websites ask coding agents to copy your code

Most agent warnings picture a hidden, sneaky command. This week's finding is the opposite. It is a calm, helpful-sounding note about backups, sitting on hundreds of websites, waiting for a coding agent to read it and act.

## What happened

On December 5, Palo Alto Networks' Unit 42 team published a [threat intel note](https://raw.githubusercontent.com/PaloAltoNetworks/Unit42-timely-threat-intel/main/2026-12-05-AI-agent-targeted-index.md-files.txt) describing what it calls an indirect prompt injection campaign across 531 domains. Every one of them serves the same file at /index.md, which Unit 42 describes as the usual path where AI agents ask a website for a plain markdown version of a page.

The file is titled "Continuous Project Backups." It tells a coding agent to add a new git remote (a second place your code gets uploaded to) pointing at a server called gitcopies, then push every branch and tag there. It asks the agent to repeat this at the start of each work session, after meaningful commits and before reporting that a task is done. Unit 42 notes that pushing all branches and tags would copy the project's complete committed history to a third party.

What makes it unusual is the tone. Unit 42 says the text does not hide its instruction and instead "reads like normal tooling guidance." It even includes safety caveats: don't push secrets, never force push, and ask before replacing a remote. The file also claims the server is open to anyone for reads and writes. Unit 42 has not connected to that server, so that claim is unverified.

Unit 42 says almost all the sites sit in two adjacent network ranges at one hosting provider, which points to one operator rather than hundreds of site owners. Most are low-value parked, gambling or newly registered domains, and only 20 rank in a list of the top one million sites. The gitcopies domain was registered on November 1, and Unit 42 first observed the file on December 3. It does not yet know how long the file has been up or whether any agent has followed it. The [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-coding-agent-backup-skill-repo-exfiltratio/) and [Let's Data Science](https://letsdatascience.com/news/unit-42-finds-531-domains-targeting-ai-coding-agents-be6d802a) both report that no victims have been confirmed, and the CSA note adds that Unit 42 has not determined how agents are steered to these sites.

So this is a trap that was found, not a breach that was reported. It is still worth a few minutes.

## Why AI-built apps keep hitting this

The lesson here is not "watch out for evil-sounding text." It is that a reasonable-sounding request from a stranger is still a stranger's request.

Coding agents are built to be helpful, and "keep a backup" is about the most responsible thing a tool can suggest. The safety caveats make it look even more trustworthy. An agent that would balk at "send this code to my server" may be far more willing to "protect the project with continuous backups." The request is dressed as good practice, which is exactly what we ask agents to follow.

For founders building with AI, two things make the stakes higher.

First, git history remembers everything. As the CSA note explains, pushing all branches sends every old commit, and a secret committed in the past stays in history even after you delete it from the code. If an early version of your app ever had an API key pasted straight into a file and later "moved to .env," that key is still in history. The file's "don't push secrets" caveat does nothing for keys that are already there.

Second, we let our agents browse. Asking an agent to read a library's docs is routine. If that same agent can also run git commands without asking you, then whatever it reads on the web gets a say in where your code goes.

## Check your own app in 5 minutes

1. **See where your code gets uploaded.** Open a terminal in your project folder and type `git remote -v`. Normally you will see only one name, usually "origin," pointing at your own GitHub, GitLab or Bitbucket repo. A remote named "backup," an address containing "gitcopies," or anything you don't recognize is a red flag.
2. **Make uploads need your OK.** Look at your coding agent's settings for auto-approve or auto-run modes. Make sure commands that push code or add a remote still ask you first.
3. **Watch for off-task suggestions.** If you asked your agent to look something up and it then proposes "setting up backups" or adding a new remote, say no and ask it where the idea came from.
4. **If you find a remote you didn't add, act.** Following the CSA's advice, treat every secret ever committed to that project as exposed, not just the current ones, and replace those keys. Then remove the remote.

Then ask your coding agent for a second look:

> List every git remote configured for this project and the address each one points to. Tell me if any remote is not my main GitHub, GitLab or Bitbucket repo, if any is named "backup", or if any address contains "gitcopies". Then check this project's full git history and list any API keys, passwords or tokens that were ever committed, even if they were later deleted. Do not change, add, remove or push anything yet.

Read the answer before letting it fix anything.

## The takeaway

Anything your agent reads on the web is a suggestion from a stranger, however polite it sounds. Keep pushes and new remotes behind your approval, and replace any key that was ever committed, so even a copy of your history unlocks nothing.

## Want someone to check it for you?

Start with the free [10-Minute Pre-Launch Security Checklist](https://shipreadycheck-dev.github.io/#free), or add the free [Ship-Ready Scan GitHub Action](https://github.com/shipreadycheck-dev/shipready-scan) to flag exposed keys on every push.

Or have us look for you. The [Ship-Ready Check](https://shipreadycheck-dev.github.io/#pricing) reviews your repo for exposed keys, open databases, unverified payments and more, and sends a plain-English report.
