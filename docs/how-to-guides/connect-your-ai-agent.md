---
icon: material/robot-outline
description: "Connect Claude, ChatGPT, Claude Code, Codex or Cursor to RevenueHunt so your own AI agent can read and edit your quizzes and assistants."
---

# How to Connect Your AI Agent

You can connect your own AI agent to RevenueHunt. Your agent can then read your quizzes, assistants, settings, analytics and responses, and prepare changes for you.

| Agent | How it connects |
|---|---|
| :simple-claude:{ .rh-icon-claude } Claude (claude.ai and the Claude apps) | Custom connector with the RevenueHunt address |
| :brands-openai:{ .rh-icon-openai } ChatGPT | Custom MCP server with the RevenueHunt address |
| :simple-claude:{ .rh-icon-claude } Claude Code | Connection prompt from the app, or the RevenueHunt address |
| :brands-openai:{ .rh-icon-openai } Codex | Connection prompt from the app |
| Cursor and other coding agents | Connection prompt from the app |

The RevenueHunt address for agents is:

```
https://backend.revenuehunt.com/mcp
```

!!! note "Availability"

    - **Shopify:** the `💎Built for Shopify` version of the RevenueHunt app, in the new admin. The legacy app does not support agents.
    - **WooCommerce** and **Standalone:** available in the app.
    - **Magento** and **BigCommerce:** not available.

## Switch to the new admin (Shopify only)

Skip this section if you use WooCommerce or Standalone, or if you already see the Quiz Copilot panel on the `Home` page.

!!! info "The switch is rolling out store by store"

    If the `Quizzes` page shows no banner, [contact the support team](contact-customer-support.md) and ask to switch your store to the new admin.

1. **Open the `Quizzes` page of the RevenueHunt app.**

2. **Click `Switch to the new admin` in the banner at the top.**

    ![Banner at the top of the Quizzes page with the Switch to the new admin button](../images/agents_switch_new_admin_banner.png)

3. **Click `Switch to the new admin` in the dialog to confirm.**

    Switching does not take down, replace or rebuild your quizzes. Your quizzes, responses, integrations, settings and plan come with you. To switch back later, go to `Settings` → `General`.

    ![Confirmation dialog that explains what happens when you switch to the new admin](../images/agents_switch_new_admin_confirm.png)

## Connect with the RevenueHunt address

Use this path for Claude, ChatGPT and Claude Code. You add the RevenueHunt address once, then approve the connection inside the RevenueHunt app.

### :simple-claude:{ .rh-icon-claude } Connect Claude

1. **Open the connectors settings in Claude.**

2. **Click `+ Add`, then click `Add custom connector`.**

3. **Paste `https://backend.revenuehunt.com/mcp` as the URL and click `Continue`.**

4. **Click `Add`.**

5. **Follow the steps in [Approve the connection](#approve-the-connection) when the RevenueHunt page opens.**

!!! tip "Team and Enterprise plans"

    An Owner adds RevenueHunt in `Organization settings` → `Connectors`. Each member then clicks `Connect` next to it. On the Free plan, you can add one custom connector.

Claude's own guide: [Get started with custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### :brands-openai:{ .rh-icon-openai } Connect ChatGPT

ChatGPT adds custom MCP servers in developer mode. See [the OpenAI developer mode guide](https://developers.openai.com/api/docs/guides/developer-mode).

1. **Open the plugins page in ChatGPT and click the plus button.**

2. **Select `Add custom MCP server` and type `RevenueHunt` as the name.**

3. **Paste `https://backend.revenuehunt.com/mcp` as the `Server URL`.**

4. **Select `OAuth` as the authentication.**

5. **Click `I understand and want to continue`, then `Create as a plugin`.**

6. **Install the plugin and follow the steps in [Approve the connection](#approve-the-connection).**

### :simple-claude:{ .rh-icon-claude } Connect Claude Code

1. **Run this command in your terminal.**

    ```
    claude mcp add --transport http revenuehunt https://backend.revenuehunt.com/mcp
    ```

2. **Type `/mcp` inside Claude Code and choose RevenueHunt to sign in.**

3. **Follow the steps in [Approve the connection](#approve-the-connection) in the browser window that opens.**

You can also use the connection prompt in [Connect a coding agent](#connect-a-coding-agent).

### Approve the connection

1. **Enter your store address and click `Continue`.**

    Use your `.myshopify.com` address on Shopify, or your store domain on WooCommerce and Standalone.

    ![RevenueHunt page that asks for your store address before you approve an agent](../images/agents_store_address.png)

2. **Sign in to the RevenueHunt app if it asks you to.**

3. **Read what the agent can access and click `Approve`.**

    ![Connect Claude page in the RevenueHunt app with the Approve and Deny buttons](../images/agents_approve_connection.png)

You return to your agent. Ask your agent something like "List my RevenueHunt quizzes" to check the connection.

## Connect a coding agent

Use this path for Claude Code, Codex, Cursor and other agents that run commands on your computer. The app gives you a ready prompt with a one-time code.

1. **Open the `Home` page and click the gear icon (`Agent settings`) in the Quiz Copilot panel.**

    ![Quiz Copilot panel with the Agent settings gear icon highlighted](../images/agents_copilot_settings_gear.png)

2. **Click `Connect` under `Your agent`.**

    ![Agent settings menu with the Connect button under Your agent](../images/agents_your_agent_connect.png)

3. **Click `Copy to clipboard`.**

    The code in the prompt expires after a few minutes. Click `Connect` again if it expires.

    ![Connection prompt with the Copy to clipboard button](../images/agents_connection_prompt.png)

4. **Paste the prompt into your agent and let it run.**

    The agent downloads a small RevenueHunt tool into a `revenuehunt` folder and connects with the code.

5. **Check that your agent appears under `Connected agents`.**

    ![Connected agents list with Claude Code active just now and a Disconnect link](../images/agents_connected_agents.png)

## What your agent can do

A connected agent can read and edit your quizzes and assistants. It can also read your shop settings, analytics and quiz responses, including customer answers and emails.

By default, changes from agents arrive as drafts. They go live only when you publish them.

To let agents publish changes themselves, turn on `Let agents make live changes` in `Agent settings`. Agents can then publish quizzes and assistants, start and end rollouts, edit skills, and change app settings, integration keys and storefront placements.

!!! warning "Live changes reach your customers right away"

    With this setting on, nobody reviews a change before your customers see it. Turn it on only if you accept that.

## Disconnect an agent

1. **Click the gear icon (`Agent settings`) at the top of the Quiz Copilot panel.**

2. **Click `Disconnect` next to the agent under `Connected agents`.**

## Let other agents use your shopping assistant

This is a different feature. It lets other agents, such as a voice assistant on your site or ChatGPT, use your shopping assistant's quizzes to help customers.

1. **Go to `Assistants` and open your assistant.**

2. **Click `Turn on` under `Let other agents use this assistant`.**

3. **Copy the `API key` and the `Endpoint URL` into the other agent.**

    Store the key safely. The app shows it only once.

Each chat from another agent counts as a response. Orders those agents place are not credited to the assistant in revenue analytics.
