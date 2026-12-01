# Route and categorize Gmail emails to Slack with Llama 3 via OpenRouter

Automatically read, AI-categorize (Llama 3 via OpenRouter), and route incoming Gmail messages to the right Slack channel. No manual inbox triage.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/12671-route-and-categorize-gmail-emails-to-slack-with-llama-3-via-openrouter/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Route and categorize Gmail emails to Slack with Llama 3 via OpenRouter workflow in the n8n editor](workflow-canvas.png)

## Quick overview

This n8n template from Intuz provides a complete and automated solution to transform your team’s inbox management.

It acts as an intelligent agent that reads incoming Gmail messages, uses AI to determine their category, and automatically routes them to the correct Slack channel—even creating new channels on the fly for new topics.

## How it works

1. **Monitor new emails:** The workflow continuously checks a specified Gmail account for new, unread emails. It automatically filters out spam, drafts, and duplicates.

2. **AI categorization:** Each new email’s subject and body are sent to an AI model (Llama 3 via OpenRouter). The AI analyzes the content and assigns a category based on a predefined list (e.g., sales, marketing, accounts, internal).

3. **Find or create Slack channel:** The workflow checks your Slack workspace to see if a channel corresponding to the AI’s category already exists (e.g., `#sales`).

4. **Route the email:**
   - **If the channel exists:** The workflow posts a formatted summary of the email, a link to the original message in Gmail, and a “Reply” button directly into the existing channel.
   - **If the channel does NOT exist:** The workflow automatically creates a new public channel (e.g., `#new-category`), invites a designated user, and then posts the email summary.

## Setup

### Gmail configuration

In the **Capture Gmail Event** (Gmail Trigger) node, connect your Gmail account using OAuth2 credentials.

### OpenRouter AI configuration

In the **OpenRouter Chat Model** node, create a new credential and add your OpenRouter API key.

### Slack configuration

1. **Create a Slack App:** Go to [api.slack.com/apps](https://api.slack.com/apps), create a new app, and install it to your workspace.
2. **Set permissions:** In your app’s **OAuth & Permissions** settings, add the following Bot Token Scopes:
   - `channels:read`
   - `channels:manage`
   - `chat:write`
   - `groups:write`
   - `users:read`
   
   Reinstall the app to your workspace after adding them.
3. **Get Bot Token:** Copy the **Bot User OAuth Token** (it starts with `xoxb-`).
4. **Connect in n8n:** In all Slack nodes in the workflow, create a new credential and paste this Bot Token.
5. **Set user to invite:** In the **Invite a user to a channel** node, replace the placeholder User ID (`U0A6ULM7CGK`) with the Slack Member ID of the user you want to be automatically invited to new channels.

Save the workflow and toggle the **Active** switch to ON. Your intelligent email routing system is now live!

## Requirements

- **n8n instance & required nodes:** An active n8n account (Cloud or self-hosted). This workflow uses the official n8n LangChain integration (`@n8n/n8n-nodes-langchain`). If you are using a self-hosted version of n8n, please ensure this package is installed.
- **Gmail account:** An active Gmail account with API access enabled.
- **Slack workspace & app:** A Slack workspace where you have permission to install apps. A Slack App with a Bot Token that has the scopes listed above.
- **OpenRouter account:** An account with OpenRouter to access various AI models like Llama 3. You will need an API key.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own Gmail, OpenRouter, and Slack credentials, not a specific n8n pricing tier.

**How does it decide which Slack channel to route a message to?**
An AI step (Llama 3 via OpenRouter) reads and categorizes each incoming Gmail message, then the workflow routes a summary of it to the matching Slack channel—or creates that channel if it doesn’t exist yet.

## Related n8n templates from Intuz

- [Hyper-personalize email outreach with AI, Gmail, and Google Sheets](https://github.com/Intuz-production/Cold-Email-Personalization-Automation)
- [AI-Powered Support Ticket Triage and Routing](https://github.com/Intuz-production/AI-Support-Ticket-Triage-Routing-Automation)
- [Send pre-meeting Slack briefings using Google Calendar, Notion, GitHub, and Jira](https://github.com/Intuz-production/AI-meeting-assistant)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
