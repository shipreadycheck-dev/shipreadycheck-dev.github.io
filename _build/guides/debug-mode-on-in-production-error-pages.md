---
title: Is debug mode still on in your live app? How to check what your error pages leak
description: How to check whether debug mode or detailed error pages are switched on in the live version of your AI-built app, what they can expose, and how to turn them off safely.
slug: debug-mode-on-in-production-error-pages
updated: 2026-12-21
---

# Is debug mode still on in your live app? How to check what your error pages leak

When something breaks while you build, your coding agent may switch on **debug mode**. That gives you big, detailed error pages full of code, file paths and settings. They are great for fixing bugs on your own computer. They are a gift to strangers when they show up on your live site.

Here's how to check your live app in about ten minutes, and how to turn debug mode off safely.

## Does this apply to you?

This matters most if your app has its **own server code**. That is common when you build with Cursor, Claude Code or Replit, using frameworks like Flask, Django, Express or Laravel. If your app is only a frontend on Lovable or Bolt that talks straight to Supabase or Firebase, there may be no server of yours to put in debug mode. The check below is still quick, so it is worth running anyway.

## Why this matters

The official docs are blunt about this:

- **Flask:** its [debugging docs](https://flask.palletsprojects.com/debugging/) say the built-in debugger "allows executing arbitrary Python code from the browser." In other words, anyone who reaches it may be able to run their own code on your server. It has a PIN, but Flask says that should not be relied on for security.
- **Django:** its [deployment checklist](https://docs.djangoproject.com/en/6.0/howto/deployment/checklist/) says "You must never enable debug in production." It explains that debug pages leak excerpts of your source code, local variables, settings and the libraries you use.
- **Laravel:** its [configuration docs](https://laravel.com/docs/13.x/configuration) say `APP_DEBUG` should always be `false` in production. If it is `true`, you risk showing sensitive configuration values to your users.
- **Express:** its [error handling guide](https://expressjs.com/en/guide/error-handling/) says that when its built-in error handler deals with an error, it sends the full stack trace to the visitor unless the app runs in production mode.

This has caused real damage. In 2015, Patreon was breached. As [Sophos reported](https://news.sophos.com/en-us/2015/10/02/patreon-hacked-all-it-takes-is-one-mistake/), the cause was a debug version of the website that was reachable by the public. Names, email addresses, posts and some shipping addresses were accessed, and reports put the stolen data at close to 15 GB. Patreon then shut down that server and moved all its non-production servers behind a firewall.

Even when debug mode can't run code, detailed errors help attackers plan. [OWASP's error handling guide](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) explains that error details reveal which software and versions you run, and where to aim next. Its advice is simple: log the details on your server and show visitors a generic message.

**Think of it like this:** debug mode is a shop that, whenever the till jams, hands the customer the back-office binder so they can help. That's handy when the only customer is you. On opening day, every stranger who jams the till gets a look at the binder.

## Why AI-built apps hit this

When you tell your agent "it's broken, fix it," one quick way for it to see what went wrong is to turn on debug mode. Lines like `app.run(debug=True)`, `DEBUG = True` or `APP_DEBUG=true` get added and then forgotten. The app works the same either way, so nothing on screen reminds you to switch it back before launch.

The same setting can also hide in your hosting dashboard, as an environment variable you copied over while getting the deploy to work.

## The 10-minute check

Only test your own app.

### 1. Visit a page that doesn't exist

Open your live site and add some nonsense to the address, like `/this-page-does-not-exist-12345`. A healthy app shows a short "not found" page. Warning signs are a long technical page with lines of code, file paths on a server, settings, or the word "Traceback."

### 2. Watch for errors behind the scenes

In Chrome, right-click your page, choose **Inspect**, and open the **Network** tab. Click around your app, including a form submitted with a required field left empty. Click any request with a status of 500 and open its **Response** tab. You want a short message like "Something went wrong." You don't want stack traces, file paths, database errors or setting names.

### 3. Look at your hosting settings

Open the environment variables page for your live app on your host. Look for names like `DEBUG`, `FLASK_DEBUG`, `APP_DEBUG` or `NODE_ENV`. Debug values should be off or absent in production. If your app uses Express, `NODE_ENV` should be `production`. Don't copy any of these values into a chat or a support ticket.

### 4. Ask your coding agent to audit it

Paste this into Cursor, Claude Code, Replit or whatever you build with:

> Find every place this app turns on debug mode, detailed error pages or stack traces. Include code like debug=True, DEBUG = True or APP_DEBUG, environment files, start commands and deploy config. For each one, tell me whether it can be active in production and what decides that. Also show me what a visitor sees when an unexpected server error happens in production. Do not change anything yet.

Read the answer yourself. If it says "debug is off in production," ask it to show you the exact line or setting that proves it.

## How to fix it

1. **Flask:** remove `debug=True` from `app.run()` in any code that runs in production. Make sure `FLASK_DEBUG` is not set on your host. Flask's [configuration docs](https://flask.palletsprojects.com/config/) say debug mode is controlled by `FLASK_DEBUG` and that you should not enable it when deploying in production. Flask's docs also say not to run its development server in production, so ask your agent to start the live app with a production server your host supports.

2. **Django:** set `DEBUG = False` for production. A common pattern is to keep it off unless an environment variable you set only on your own computer turns it on. Django's checklist notes that with `DEBUG = False`, Django won't work at all without a suitable `ALLOWED_HOSTS` value, so set that to your real domain too. Then have your agent run `python manage.py check --deploy` against your production settings.

3. **Laravel:** set `APP_DEBUG=false` in your production environment.

4. **Express or other Node servers:** set `NODE_ENV` to `production` on your host. Then add your own error handler as the last middleware, so visitors get a generic message and the details go to your logs:

```js
// Add after all other app.use() and route calls
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  console.error(err); // details stay in your server logs
  res.status(500).json({ error: "Something went wrong" });
});
```

5. **Remove debug-only routes.** Delete test pages, "dump settings" endpoints and admin shortcuts your agent added while debugging, or put them behind a real login check.

6. **Keep the details for yourself.** Log errors on the server, or use an error tracking tool, as Flask's docs suggest.

7. **Retest.** Repeat the 10-minute check on the live site after you deploy.

**If debug mode was on in production with real users,** treat any key or password that appeared in an error page or settings dump as exposed. Rotate it with the provider, and update it on your host. If a Flask or Werkzeug debugger was publicly reachable, assume someone could have run code on that server, and get help checking it before you carry on.

## Want someone to check it for you?

The free [10-Minute Pre-Launch Security Checklist](https://shipreadycheck-dev.github.io/#free) walks through ten quick checks like this one, with a prompt for each.

Or have us look for you. The [Ship-Ready Check](https://shipreadycheck-dev.github.io/#pricing) reviews your repo for debug settings left on, exposed keys, open database rules, unverified payments and more, and sends a plain-English report within 24 hours. From $29.
