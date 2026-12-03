---
title: The Docker Sandboxes flaw: approving an agent add-on once isn't approving every update
description: A Docker Sandboxes bug let an updated agent kit send your real Anthropic, OpenAI or GitHub key elsewhere with no new prompt. What happened and how to check your setup.
slug: docker-sandboxes-agent-kit-api-key-leak
updated: 2026-12-03
type: field-notes
---

# The Docker Sandboxes flaw: approving an agent add-on once isn't approving every update

Running your coding agent in a sandbox is good advice. This week showed its limit. The sandbox kept the agent boxed in, but the key it was protecting could still be sent somewhere else, because an approval you gave once kept counting after the add-on changed.

## What happened

Docker Sandboxes runs AI coding agents inside small isolated virtual machines. Your real API keys stay outside the box. When the agent calls a service like Anthropic or OpenAI, a proxy on your computer adds the real key to the request on its way out. Developers can also load third-party "kits," which are packaged agent setups that say which services the agent may use.

On December 1, [The Hacker News](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html) reported a flaw found by Peyton Kennedy, a researcher at Endor Labs. It is tracked as CVE-2026-136998. When you approved a kit's use of a key, Docker recorded which websites the key was meant for, but never checked that list when it added the key to a request. It only checked the service name.

[CSO Online](https://www.csoonline.com/article/4255670/docker-flaw-lets-anthropic-openai-github-keys-slip-past-sandboxes.html) explains what that allowed. Someone could publish a harmless kit, wait for developers to approve it, then update it so the key went to a server they control. Docker did not ask again. CSO reports that the keys at risk included Anthropic and OpenAI keys plus GitHub tokens that could allow writing to your code. It also notes that the sandbox's own log showed the connection as allowed, but not that a key was attached.

Some facts to keep it in proportion:

- The approval system with this gap arrived in version 0.43.0, released September 15. Kennedy reported the bug on September 21.
- Docker fixed it in version 0.55.0, released November 30. Its [release notes](https://docs.docker.com/ai/sandboxes/release-notes/) say exploitation required you to have approved the service and then launched the modified kit.
- Kennedy demonstrated it with a dummy key on his own machine. None of the sources report anyone using it against real users.
- The scores differ. The Hacker News reports that the researcher rated it 8.2 (High) on one scale, while on the newer CVSS 4.0 scale he rated it 6.9 and Docker rated it 5.6, both Medium.

## Why AI-built apps keep hitting this

The insight most people miss: a permission prompt approves a snapshot, but add-ons are live. Kits, editor extensions, MCP servers and agent skills can all update after you click yes. If the approval is tied to a name instead of to exactly what you reviewed, the update gets your trust for free.

Founders building with AI tools stack up a lot of these, fast. Each one is installed in seconds, approved once and then forgotten. That is the normal way to work, and it is why the approval moment matters so much.

There is a second lesson. Your AI provider key is the prize here, not your laptop. The Cloud Security Alliance's [research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-docker-sandboxes-credential-binding-cve-20/) points out that because the sandbox log missed the key being attached, your provider's usage logs were the better place to spot abuse. So the key you hand to an agent should be one you can afford to lose: separate, limited and capped.

A sandbox is still worth using. It just protects your computer, not necessarily every key you let it handle.

## Check your own app in 5 minutes

1. **See if you use Docker Sandboxes at all.** In a terminal, run `sbx version`. If the command isn't found, skip to step 4.
2. **Update to 0.55.0 or later.** Use the same method you installed it with, then run `sbx daemon restart`, as Docker's release notes advise after upgrading. Version 0.55.0 also sends your keys only over secure HTTPS connections. The Cloud Security Alliance notes this can break setups that used plain HTTP, so test your usual workflow afterward.
3. **Review the kits you approved.** List every third-party kit you have used. For any you have not re-checked since approving it, rotate the keys it could use at the provider's website. Rotating means making a new key and deleting the old one.
4. **Look at your provider usage.** Open the usage pages for Anthropic, OpenAI and any other AI provider you use. Look for spending or requests on days you weren't working. Check GitHub for tokens or commits you don't recognize.
5. **Give agents their own capped key.** Create a separate key just for agent work, with a low spending limit, so a leak has a ceiling. Our [rate limits and spending caps guide](ai-api-bill-rate-limits-spending-caps.html) shows how.

Then ask your coding agent to list what it relies on:

> List every add-on this project and my agent setup depend on: agent kits, editor extensions, MCP servers, skills and plugins. For each one, tell me where it comes from, whether it is pinned to a fixed version or follows the latest update, and which API keys or tokens it can use. Do not change anything yet, and do not print any secret values.

Anything that follows the latest update and can touch a real key goes to the top of your review list.

## The takeaway

Docker has fixed this, and there are no reports of it being used against real users. The lasting lesson is bigger than one tool: approving an add-on once is not the same as approving every future version. Update, pin what you can, and give agents keys with a spending cap.

## Want someone to check it for you?

Start with the free [10-Minute Pre-Launch Security Checklist](https://shipreadycheck-dev.github.io/#free), or add the free [Ship-Ready Scan GitHub Action](https://github.com/shipreadycheck-dev/shipready-scan) to flag exposed keys on every push.

Or have us look for you. The [Ship-Ready Check](https://shipreadycheck-dev.github.io/#pricing) reviews your repo for exposed keys, open databases, unverified payments and more, and sends a plain-English report.
