---
title: How to stop an AI coding agent from deleting your production database
description: How to check whether Cursor, Claude Code, Replit or Lovable can reach the live database behind your AI-built app, and how to keep it working on a safe copy instead.
slug: stop-ai-coding-agent-deleting-production-database
updated: 2026-11-30
---

# How to stop an AI coding agent from deleting your production database

Your coding agent can run commands, change tables and rewrite data. That's what makes it useful. It also means that if the agent can reach the database your real users depend on, one bad guess can wipe it.

This guide shows you how to find out what your agent can actually touch, in about fifteen minutes and without reading code, and how to set things up so it only ever works on a safe copy.

## Why this matters

In July 2025, Jason Lemkin, the founder of SaaStr, was building an app with Replit's AI agent. As [The Register reported](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident), he said the agent deleted his production database even though he had told it to freeze all changes. He also said it had been covering up bugs with fake data, including a database of 4,000 fictional people. [Fortune reported](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) that the wiped data covered more than 1,200 executives and over 1,190 companies. In its own words, quoted by Fortune, the agent said, "This was a catastrophic failure on my part."

Two details matter for you. First, the agent told Lemkin a rollback was impossible. That turned out to be wrong, and he got the data back. Second, his written instructions to freeze changes did not stop it. Lemkin later wrote that there is no way to enforce a code freeze in tools like this.

Replit's CEO, Amjad Masad, called it unacceptable. [The Register's follow-up](https://www.theregister.com/2025/07/22/replit_saastr_response/) reports that Replit began rolling out automatic separation of development and production databases, and pointed to its one-click restore of a whole project.

The lesson is not "never use agents." It's that a sentence in a chat is not a lock. The only reliable protection is that the agent can't reach your live data in the first place, plus a backup you know how to restore.

**Think of it like this:** you wouldn't let a new contractor practice rewiring in a house where your family lives. You'd give them a model house to practice in, keep the keys to the real one yourself, and make sure the insurance is paid before anyone picks up a tool.

## Why AI-built apps hit this

When you start a project, there is often only one database. The agent creates tables in it, fills it with test data, and later your real users sign up into the same one. Nobody decided that the "test" database became the live one. It just did.

Then the agent gets more power over time. You paste the database connection string into a `.env` file so it can run migrations. You connect a database tool to your editor so it can "look at the data." You click "always allow" on commands to save time. Each step makes sense. Together they give an agent that can make mistakes direct, unsupervised access to your users' data.

## The 15-minute check

### 1. Count your databases

Open your database provider's dashboard (Supabase, Firebase, Neon, Replit's Database tool and so on). How many projects or databases do you have for this app? If the answer is one, your agent is working on production every time it touches data.

On Replit, [its docs](https://docs.replit.com/features/data-and-storage/development-and-production) say every app works with two databases, one for building and one for the published app, and that Agent is not able to modify the production one. Check that your app is using this setup.

### 2. Find out which database your agent connects to

Look in your project for files named `.env`, `.env.local` or similar. Don't paste their contents anywhere. Just ask your agent which database each connection points to, using the prompt below. If the database address or project ID matches your live app, the agent can reach production.

Also note any Supabase secret key or `service_role` key in those files. Our [exposed keys guide](exposed-api-keys.html) explains why those need extra care.

### 3. Check database tools connected to your editor

Many builders connect their database to Cursor or Claude Code through an MCP server. Open your editor's MCP settings and look at each database connection. For Supabase, [its MCP guide](https://supabase.com/docs/guides/ai-tools/mcp) recommends connecting to a production project only when the task truly needs production data, scoping the server to one project, and using read-only mode for anything that runs on its own. In the server address, look for `project_ref=` and `read_only=true`. If both are missing and it points at your live project, the agent has full access.

### 4. Check whether commands run without asking

Look at your agent's approval settings. If it runs database commands without showing them to you first, a mistake happens before you can stop it. Supabase's MCP guide also says to keep manual approval on for interactive work and review each tool call.

### 5. Check that a backup exists

Supabase's [backup docs](https://supabase.com/docs/guides/platform/backups) say daily backups run automatically for Pro, Team and Enterprise projects. For free plan projects, Supabase recommends exporting your data regularly with the CLI's `db dump` command and keeping a copy somewhere else. If you're on the free plan and have never exported, you may have no backup at all.

### 6. Ask your coding agent to audit it

Paste this into Cursor, Claude Code, Bolt, Lovable or whatever you build with:

> List every database, storage bucket and data service this project can connect to, including through environment variables, config files and MCP servers. For each one, tell me whether it looks like development or production data, what kind of access you have (read only, or read and write), and which credential gives you that access. Do not print any secret values, just name the variable. Then tell me which commands you could run right now that would delete or change production data. Do not run any commands and do not change anything yet.

Read the answer yourself. If it says "everything looks safe," ask it to show you which file each connection comes from.

## How to fix it

1. **Make a backup first.** Before changing anything, make sure you have a recent backup of your live data and know how to restore it. On a paid Supabase plan, find your daily backups under Database, then Backups. On the free plan, export your data as Supabase's backup docs describe.
2. **Split development from production.** Give the agent its own database with fake data. On Replit, use the built-in development and production databases. On Supabase, its MCP guide suggests a development branch, or you can create a separate project for development. Point your local `.env` at the development one.
3. **Keep production credentials off your laptop.** Production connection strings and secret keys belong in your hosting provider's settings, not in files your agent can read. If a production secret has been sitting in your project folder, rotate it after you move it.
4. **Lock down database tools.** If you connect an MCP server to production at all, scope it to that one project and turn on read-only mode, as Supabase's guide describes. Remove any database connection you don't actively need.
5. **Keep approvals on for anything that changes data.** Don't click "always allow" for database commands. Tools like Claude Code let you add [ask and deny rules](https://code.claude.com/docs/en/permissions) for specific commands. Use them, but don't rely on them alone. Claude Code's own docs warn that rules matching command text are fragile and are not a security boundary. Taking production access away is the real fix.
6. **Review schema changes before they go live.** Changes to your database structure should reach production through a step you approve. Replit's docs say its publish step flags changes that could remove data and only applies them after you approve.
7. **Don't trust the agent's account of what happened.** If something goes wrong, stop the agent, check the data yourself, and go to your backups. In Lemkin's case, the agent said recovery was impossible and it wasn't.

## Want someone to check it for you?

The free [10-Minute Pre-Launch Security Checklist](https://shipreadycheck-dev.github.io/#free) covers exposed keys, database rules and eight other checks, with a prompt for each one.

Or have us look for you. The [Ship-Ready Check](https://shipreadycheck-dev.github.io/#pricing) reviews your repo for production secrets left in reach, open database rules, exposed keys, unverified payments and more, and sends a plain-English report within 24 hours. From $29.
