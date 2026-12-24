---
title: Your AI code editor is a copy of VS Code. Is it six weeks behind on security fixes?
description: VS Code fixed a bug that let a folder run code when opened. Six weeks later, researchers found AI editors built on it still exposed. What happened and how to check yours.
slug: ai-code-editors-behind-vs-code-security-fix
updated: 2026-12-24
type: field-notes
---

# Your AI code editor is a copy of VS Code. Is it six weeks behind on security fixes?

Most AI code editors are built on top of Microsoft's VS Code. That gives them a lot for free. This week's story is about the part that doesn't come for free: security fixes.

## What happened

On November 10, Microsoft fixed a bug in VS Code tracked as CVE-2026-70094, rated 8.8 out of 10 ("high"). The [vulnerability record](https://mallory.ai/vulnerabilities/CVE-2026-70094) describes it in plain terms: a project folder could include settings that made the editor start a program of the folder's choosing. That happened before you had told the editor whether you trust the folder. Simply opening a booby-trapped project could run someone else's code on your computer. VS Code 1.145.3 closed the gap.

On December 21, Pluto Security [published research](https://pluto.security/blog/ai-ides-zero-click-rce/) showing that several AI editors built on VS Code had not picked up that fix. In Pluto's tests, these builds were still exposed, with vendor status as of December 21:

- Google's Antigravity IDE 2.8.0 (tested November 30). Google told Pluto a fix was in progress.
- Positron 2026.11.1-4 (tested November 30). Posit has since [listed a fix](https://magica.com/news/pluto-ai-coding-editors-rce-patch-gap) in its release notes.
- Grok Build 3.34.14 (tested December 13). This is the editor most people still call Cursor. It [took the Grok Build name](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window) on November 30. Pluto says it reported the issue and was still waiting for a reply.

Pluto says Devin Desktop shipped a fix on December 8, and that Amazon's Kiro 1.7.25 reportedly includes the fixed part, which Pluto had not confirmed by testing.

Two limits are worth knowing. First, the attack still needs you to open a folder the attacker controls, such as a cloned repo or a downloaded starter kit. Second, the vulnerability record says there is no known exploitation in the wild, and Microsoft reported none when it published the fix. Pluto says it found a working proof of concept, which it argues makes real attacks more likely.

## Why AI-built apps keep hitting this

The bug isn't the interesting part. The delay is.

When you pick an AI editor, you are also picking a copy of VS Code, frozen at whatever version that company last merged in. Microsoft can fix a problem on day one, and your editor might not carry that fix for weeks. Your editor's own version number won't tell you. Neither will its update button, if the fix hasn't been merged yet.

Founders building with AI tools have one more reason to care. We clone things constantly: templates, boilerplates, a freelancer's repo, a project an agent found on GitHub. Each of those is a folder someone else wrote, opened in an editor that may be weeks behind.

There is a second layer for Cursor users. VS Code's safety net here is Workspace Trust, which opens unfamiliar folders in a locked-down "Restricted Mode." The fix only blocks the risky setting in folders you haven't trusted. But Cursor's own documentation has said Workspace Trust is "disabled by default," something [researchers flagged back in 2025](https://thehackernews.com/2025/09/cursor-ai-code-editor-flaw-enables.html). In our view, that means the protection this fix relies on may not be switched on at all, so turning it on matters as much as updating.

Our rule: treat opening an unfamiliar folder like running it.

## Check your own app in 5 minutes

You only need to do this if you use a desktop AI editor (Cursor or Grok Build, Antigravity, Devin Desktop, Kiro, Positron, or VS Code itself). Browser-based builders like Lovable and Bolt aren't covered by this report.

1. **Update your editor.** Install every pending update, then restart it. For VS Code itself, make sure you're on 1.145.3 or later.
2. **Check what it's built on.** Pluto suggests checking which VS Code release your editor is built on. Some editors show this in their About window (Help, then About, or the app menu on a Mac). If yours doesn't, check the vendor's release notes or ask their support whether CVE-2026-70094 is fixed.
3. **Turn on Workspace Trust in Cursor or Grok Build.** Open your user settings as JSON and set `"security.workspace.trust.enabled": true`, as Cursor's documentation describes. VS Code has this on already.
4. **Look at what you already trust.** In the editor, open the command palette and run "Workspaces: Manage Workspace Trust." VS Code's [Workspace Trust guide](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust) explains the list. Remove broad entries like your whole home folder or Downloads, since trusting a folder also trusts everything inside it.
5. **Read before you open.** Until your editor confirms the fix, look at unfamiliar repos on GitHub's website first, and only open them in your editor if you'd be comfortable running them.

Once your editor is updated and trust is on, you can ask your coding agent to review the project you work in most:

> Without running anything, list every file in this project that tells my editor or debugger what to start automatically, including anything in the .vscode folder, launch and task settings, and terminal or debugger settings. For each one, explain in plain English what it would start and whether I or my tools likely added it. Do not change anything yet.

If you can't explain why a setting is there, find out before you keep building.

## The takeaway

Your AI editor inherits VS Code's bugs on day one, but not always its fixes. Update it, switch on Workspace Trust, and treat opening a stranger's folder like running their code.

## Want someone to check it for you?

Start with the free [10-Minute Pre-Launch Security Checklist](https://shipreadycheck-dev.github.io/#free), or add the free [Ship-Ready Scan GitHub Action](https://github.com/shipreadycheck-dev/shipready-scan) to flag exposed keys on every push.

Or have us look for you. The [Ship-Ready Check](https://shipreadycheck-dev.github.io/#pricing) reviews your repo for exposed keys, open databases, unverified payments and more, and sends a plain-English report.
