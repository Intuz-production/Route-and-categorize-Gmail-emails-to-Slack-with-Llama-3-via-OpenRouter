*Intuz — Your automation partner, one workflow at a time.*

<p align="center">
  <picture>
    <img alt="Banner Image" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
  </picture>
</p>

[Intuz](https://www.intuz.com) helps organizations orchestrate AI, automation, and enterprise systems through scalable workflows. Our repository showcases proven implementations across healthcare, operations, customer support, document processing, sales, and back-office functions, enabling teams to accelerate automation initiatives without starting from scratch.

[N8N Creator](https://n8n.io/creators/intuz/) · [AI Automation Service](https://www.intuz.com/ai-automation-services/) · [Custom AI Development](https://www.intuz.com/ai/) · [For Custom Workflow Automation](https://www.intuz.com/get-started/)

# Automate a 'Chat with your PDF' Bot on Telegram with Google Gemini & Pinecone

This n8n template from Intuz provides a complete solution to run a **Chat with your PDF** assistant on Telegram.

Users upload a PDF to your bot; the workflow ingests the document, stores searchable embeddings in Pinecone, and answers follow-up questions with Google Gemini using retrieval-augmented generation (RAG)—so replies stay grounded in the uploaded file.

## Quick overview

- **Telegram** is the chat interface for uploads and Q&A.
- **Google Gemini** generates answers from retrieved context.
- **Pinecone** holds vector embeddings for fast, relevant chunk retrieval.

## Who’s this workflow for?

- Teams that need internal document Q&A without a custom app
- Support and ops teams sharing policy or product PDFs
- Consultants and agencies delivering client-specific knowledge bots
- Anyone building a lightweight RAG assistant on messaging

## How it works

1. **Telegram trigger:** A user messages your bot—typically uploading a PDF or asking a question after a document is indexed.

2. **PDF ingestion:** The workflow extracts text from the PDF, splits it into chunks, and creates embeddings suitable for vector search.

3. **Store in Pinecone:** Chunks and embeddings are written to your Pinecone index (often keyed by user, session, or document ID so multiple uploads stay organized).

4. **Question handling:** When the user asks a question, the workflow embeds the query, retrieves the most relevant chunks from Pinecone, and passes them to Gemini as context.

5. **Reply on Telegram:** Gemini’s answer is sent back to the user in Telegram, grounded in the retrieved PDF content rather than generic model knowledge.

## Setup

### 1. Telegram

- Create a bot via [BotFather](https://t.me/BotFather) and copy the bot token.
- Connect the token in your Telegram trigger / Telegram nodes in n8n.
- Activate the workflow and use the webhook URL n8n provides (Telegram must reach your n8n instance).

### 2. Google Gemini

- Connect your Google Gemini (Vertex AI / API) credentials in the Gemini chat model and embedding nodes.
- Confirm your project has the models enabled that this workflow uses.

### 3. Pinecone

- Create a Pinecone account and index with dimensions that match your embedding model.
- Add your Pinecone API key and set the index name (and namespace, if used) in the Pinecone nodes.

### 4. LangChain nodes (if used)

- This workflow may use `@n8n/n8n-nodes-langchain`. On self-hosted n8n, ensure that package is installed.

### 5. Activate

- Save the workflow, toggle **Active**, and test by uploading a sample PDF and asking a question only answered in that file.

## Requirements

- **n8n:** Cloud or self-hosted instance reachable by Telegram webhooks.
- **Telegram Bot Token:** From BotFather.
- **Google Cloud / Gemini:** API access for chat and (if separate) embeddings.
- **Pinecone:** Index configured for your embedding size.
- **PDFs:** Text-based PDFs work best; scanned images may need OCR added separately.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own Telegram, Gemini, and Pinecone credentials, not a specific n8n pricing tier.

**Can users chat with any PDF they send?**
Yes, for documents processed by the ingestion path in this workflow. Each upload is chunked and indexed in Pinecone; questions use retrieved chunks so answers reflect that PDF's content.

## Related n8n templates from Intuz

- [Automate data extraction from faxes & PDFs using Google Gemini and Google Sheets](https://github.com/Intuz-production/AI-Document-Data-Extraction)
- [Review contract risks and route approvals with Google Drive, OpenAI, and Gmail](https://github.com/Intuz-production/Legal-document-review-automation)
- [Route Gmail Emails to Slack Channels Using AI](https://github.com/Intuz-production/AI-Powered-Gmail-to-Slack-Email-Routing)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## Connect with us

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

* **Website:** [https://www.intuz.com](https://www.intuz.com)
* **Email:** [getstarted@intuz.com](mailto:getstarted@intuz.com)
* **LinkedIn:** https://www.linkedin.com/company/intuz/
* **Get Started:** https://n8n.partnerlinks.io/intuz

## For Custom Workflow Automation

[Click here - Get Started](https://www.intuz.com/get-started/)
