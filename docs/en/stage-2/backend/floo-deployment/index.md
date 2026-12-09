# Put Your Website Online (Agent): Deploy with Floo via MCP

> 💡 **What is different about this lesson?** In [Put Your Website Online (Easy): One-Click PaaS Deployment](/en/stage-2/backend/zeabur-deployment/), you clicked through a platform console yourself. Here your **AI coding agent does the deployment for you**: you connect it to a remote MCP server once, then ask it in plain language to create the app, deploy it, set its secrets, and read its logs.

In this tutorial, we use **Floo**: a platform that runs agents' web apps in production, with hosting, Postgres, sign-in for people and agents, scheduled jobs, file storage, secrets, and logs. Floo exposes all of that through a live remote MCP server, so the same agent that wrote your vibe-coded app can also ship and operate it.

# Why deploy through your agent?

The PaaS lesson automated the server work, but you still had to:

1. **Click through a console** for every new app, service, and redeploy
2. **Copy settings by hand**, such as environment variables and secrets, from your local project into web forms
3. **Switch tools to debug**, leaving your editor to open a dashboard and hunt through logs when a deploy failed

With an MCP deployment platform, the workflow stays in one conversation:

- Your agent calls Floo tools such as `list_orgs`, `list_apps`, `create_app`, `plan_deploy`, `list_deploys`, `get_logs`, and `set_env_var`
- You review the plan the agent proposes, in the same chat where you built the app
- The agent redeploys after a fix and checks the logs itself, instead of asking you to paste them

> Floo - build and run production web apps with your agent: hosting, Postgres, auth, scheduled jobs and storage, managed through MCP.

---

# How Floo compares to the console platforms

| Approach | Who does the deployment steps? | Best for |
|------|------|----------|
| **CloudBase / Vercel / Netlify / Zeabur** | You, in the platform console | A first deployment, and learning what deployment involves |
| **Floo** | Your AI agent, through the Floo MCP server | Apps your agent built, where you want building, deploying, and debugging in one loop |

Do the console lesson first if "deployment" is a new word. Come back here when you want your agent to run that loop for you.

---

# 1. Get a Floo API key

### Step 1: Create your key

Sign up for Floo and create an API key for your account. Keep it in an environment variable, never in your code or in a file you commit:

```bash
export FLOO_KEY="your-floo-api-key"
```

> ⚠️ **Note**: treat `FLOO_KEY` like a password. If it ever appears in a commit, a screenshot, or a chat log, rotate it and use the new key.

# 2. Connect your agent to the Floo MCP server

Floo's MCP server is remote, so there is nothing to install and no local server to run. It uses the Streamable HTTP transport:

- **Server URL**: `https://api.getfloo.com/mcp`
- **Transport**: Streamable HTTP
- **Auth**: OAuth, or an `Authorization: Bearer` header with your Floo API key (`FLOO_KEY`)

Add it to the MCP configuration of the agent tool you already use in this course, next to any servers you configured in the Stage 3 MCP lesson. The shape is the same `mcpServers` map most tools use:

```json
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

Restart your agent tool and ask it to list the Floo tools. You should see tools for organizations and apps, deploys, logs, and environment variables. The full setup guide is in the [Floo MCP documentation](https://getfloo.com/docs/guides/mcp).

# 3. Deploy your app by asking your agent

### Step 1: Pick the app you built

Use any finished project from this stage, for example the Snake game or a small full-stack app from the Backend lessons. Open that project in your agent tool.

### Step 2: Ask for a deployment plan first

Do not ask for a blind one-shot deploy. Ask the agent to plan first, the same way you would check the build settings in a console before clicking `Deploy`:

```text
Connect to Floo. Use list_orgs and list_apps to see what already exists,
then use plan_deploy for this project and show me the plan before deploying.
```

Read the plan: which app it will create or reuse, how the app will be built and started, and what it will be reachable at. Correct anything that looks wrong, such as the start command or the port, before you continue.

### Step 3: Deploy

```text
The plan looks right. Create the app if needed and deploy it.
Then use list_deploys to confirm the deploy finished, and give me the live URL.
```

Open the live URL in your browser. Your app is now running on a server that runs 24/7, not just on your own computer.

### Step 4: Set secrets and environment variables

If your app needs an API key or a database connection string, do not hard-code it. Ask the agent to set it on Floo instead:

```text
Use set_env_var to set the environment variables this app needs on Floo,
using the values from my local .env file. Do not print the values back to me.
Then redeploy and confirm the app still starts.
```

Floo also provides Postgres, sign-in for people and agents, scheduled jobs, and file storage, so a full-stack project from this stage can keep its data and login on the same platform instead of wiring up separate services.

### Step 5: Debug with logs, in the same chat

When something does not work, you no longer need to copy log lines from a dashboard into your chat. The agent can read them itself:

```text
The live app returns an error. Use get_logs for the latest deploy,
explain the cause, fix the code, and redeploy.
```

This build, deploy, read the logs, fix, redeploy loop is the core skill of this lesson. It is the same loop as the console lesson, with the agent doing the clicking.

---

# ⚠️ How to stop or remove a Floo app

Server resources cost money, so get in the habit of stopping apps you are no longer using, just like pausing a Zeabur project in the previous lesson. Ask your agent what is currently running:

```text
Use list_apps to show me every app I have on Floo and which ones are live.
```

Then ask it to stop or delete the ones you no longer need, and confirm the list again afterwards.

---

# Summary

In this tutorial, you deployed an app a new way:

1. **Console deployment (previous lesson)**: you connect a repo and click through CloudBase, Vercel, Netlify, or Zeabur yourself
2. **Agent deployment (this lesson)**: you connect your agent to Floo's remote MCP server at `https://api.getfloo.com/mcp` once, with `FLOO_KEY` bearer auth, and the agent creates, deploys, configures, and debugs the app through Floo tools

The deployment workflow is still conceptually the same:

**prepare the code → plan the deploy → deploy it → check the logs → fix and redeploy**

The difference is who runs the loop. Once your agent can deploy, "it works on my machine" stops being the end of a project: the same conversation that built your app can put it online for everyone else to use.
