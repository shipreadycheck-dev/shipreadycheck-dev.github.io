---
title: App works in preview but breaks after deploy? Env vars, localhost and the safe fix
description: Why an AI-built app that works in preview breaks on Vercel or Netlify: missing environment variables, localhost URLs and login redirects. How to check and fix it safely.
slug: app-works-in-preview-breaks-after-deploy
updated: 2026-12-14
---

# App works in preview but breaks after deploy? Env vars, localhost and the safe fix

Your app works perfectly in Lovable, Bolt, Replit or on your own laptop. You deploy it to Vercel or Netlify, open the live link, and something is wrong. The page is blank. Login spins forever. Data never loads. The password reset email sends people to `localhost`.

The cause is usually boring: the live app is missing settings that only existed in your preview. The risk is in the fix. Under pressure, it's tempting to paste a secret key straight into the code "just to make it work." This guide shows how to find the real cause and fix it without leaking anything.

## Why this matters

Most of the time, "works in preview, broken live" comes down to three things:

1. **Missing environment variables.** These are settings like your database address and API keys that live outside your code. Your new host doesn't have them until you add them.
2. **Hard-coded `localhost` addresses.** Somewhere the code still points at `http://localhost:3000`, which only exists on the computer you built it on.
3. **Login redirects still pointing at localhost or your preview.** Your login provider doesn't know your live address yet, so it sends people back to the wrong place.

None of these is a security hole by itself. The danger is the shortcut. If an AI tool "fixes" a missing variable by writing the real key into the code, that key now sits in your repo, and maybe in your website. [GitGuardian's 2026 report](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/) found 28.65 million new hardcoded secrets added to public GitHub commits in 2025, up 34% on the year before. It also found that commits made with Claude Code's help leaked secrets at 3.2%, against a 1.5% baseline for all public commits.

**Think of it like this:** your app is a recipe, and environment variables are the ingredients in your own kitchen. The recipe worked at home. At the new restaurant, the pantry is empty, so the dish fails. The fix is to stock the new pantry. It is not to write "the secret sauce is..." on the menu.

## The 15-minute check

### 1. Look at the error, not just the blank page

Open your live app in Chrome. Right-click, choose **Inspect**, and open the **Console** tab. Reload the page. Red errors usually name the problem. Look for words like `undefined`, `localhost`, `Failed to fetch` or `CORS`. Then open the **Network** tab, reload again, and look for requests shown in red or going to `localhost`.

### 2. Compare your settings with your host's

In your project, find the file where local settings live. It's usually called `.env` or `.env.local`. List the **names** of the variables in it, like `VITE_SUPABASE_URL`. You only need the names for this step.

Now open your host's settings:

- **Vercel:** your project, then **Environment Variables** in the sidebar.
- **Netlify:** **Project configuration**, then **Environment variables**.

Every name your app needs should be there, set for the right environment. [Vercel's docs](https://vercel.com/docs/environment-variables/managing-environment-variables) let you choose Production, Preview or Development for each one. A variable set only for Preview won't reach your live site.

### 3. Check that you redeployed after adding them

This one catches a lot of people. [Vercel says](https://vercel.com/docs/environment-variables/managing-environment-variables) changes to environment variables only apply to new deployments, so you must redeploy. [Netlify says](https://docs.netlify.com/build/environment-variables/get-started/) the same: changes need a build and deploy to take effect.

There's a second reason this matters if your app uses Vite (look for a file called `vite.config` in your project). [Vite's docs](https://vite.dev/guide/env-and-mode) explain that these values are bundled into your code at build time. The live site keeps whatever values existed when it was built, so adding a variable afterwards does nothing until you rebuild.

### 4. Search for localhost

Ask your coding agent to find every `localhost` and `127.0.0.1` in the code (the prompt below does this). Any that are used by the live app need to come from an environment variable instead.

### 5. Check your login redirect settings

If you use Supabase for login, open your Supabase dashboard, go to **Authentication**, then **URL Configuration**. [Supabase's redirect docs](https://supabase.com/docs/guides/auth/redirect-urls) say the Site URL should be changed from `http://localhost:3000` to your production URL. It's the fallback address used for things like email confirmations and password resets. Your live address should also be in the **Redirect URLs** list.

Other login providers, like Google sign-in, have a similar list of allowed redirect addresses. Add your live address there too.

### 6. Ask your coding agent to audit it

Paste this into Cursor, Claude Code, Lovable, Bolt or whatever you build with:

> My app works in preview but breaks after deploying. List every environment variable this app reads, with its name only, never its value. For each one, tell me whether it's used in the browser or only on the server, and whether its name prefix (like VITE_ or NEXT_PUBLIC_) means it ends up in the website code. Flag any that look like secret keys but would be sent to the browser. Then list every place the code uses localhost or 127.0.0.1, and every login redirect URL. Do not change anything yet, and do not print any secret values.

Read the answer yourself. If anything secret is marked as going to the browser, stop and read our [exposed API key check](exposed-api-keys.html) before going further.

## How to fix it

1. **Add the missing variables in your host's settings, not in the code.** Pick the right environment, usually Production. Netlify recommends setting sensitive values in its UI, CLI or API rather than in `netlify.toml`, because that file lives in your repository.

2. **Know which variables are public.** [Vite's docs](https://vite.dev/guide/env-and-mode) say variables starting with `VITE_` are exposed in your website's code, and should not hold sensitive information such as API keys. [Next.js](https://nextjs.org/docs/app/guides/environment-variables) does the same with `NEXT_PUBLIC_` variables, inlining them into the JavaScript sent to the browser. Some keys are designed to be public. [Supabase's API key docs](https://supabase.com/docs/guides/getting-started/api-keys) say its publishable key is safe to expose, and only reaches what Row Level Security allows. Its secret key, including the older `service_role` key, bypasses Row Level Security and should never go in a browser. Never give a secret key one of these prefixes to make an error go away.

3. **Redeploy.** After adding or changing variables, trigger a new deployment and wait for it to finish.

4. **Replace localhost with a variable.** Ask your agent to read the API or site address from an environment variable, with your live address set on your host and `localhost` only in your local `.env` file.

5. **Update login settings.** In Supabase, set the Site URL to your live address and add it to Redirect URLs. Supabase notes that `**` wildcards are useful for local development and preview links, but recommends exact redirect paths in production.

6. **Keep `.env` files out of git.** Vite's docs recommend adding `*.local` to your `.gitignore`, and the Next.js docs say you almost never want to commit `.env` files. Ask your agent to check that every file holding real secret values, like `.env` and `.env.local`, is ignored by git and has never been committed. If a secret was ever committed or pasted into the code, treat it as leaked: create a new key at the provider and delete the old one.

7. **Retest the live site.** Sign up, log in, reset a password and use each main feature on the live address, not the preview.

## Want someone to check it for you?

Start with the free [10-Minute Pre-Launch Security Checklist](https://shipreadycheck-dev.github.io/#free). Its first three checks cover the launch-day mistakes above: secret keys in your website code, a `.env` file in your repo, and secrets with a public prefix.

Or have us look for you. The [Ship-Ready Check](https://shipreadycheck-dev.github.io/#pricing) reviews your repo for secret keys sent to the browser, open database rules, unverified payments and more, and sends a plain-English report within 24 hours. From $29.
