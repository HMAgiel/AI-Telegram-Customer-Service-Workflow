<div align="center">

# AI Telegram Customer Service Workflow

An [n8n](https://n8n.io/) workflow that combines Telegram and OpenAI to automate routine customer support and escalate high-responsibility messages to a human worker.

[![n8n](https://img.shields.io/badge/n8n-workflow-ea4b71?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io/)
[![Telegram](https://img.shields.io/badge/Telegram-integration-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://telegram.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=flat-square&logo=openai&logoColor=white)](https://openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

[Features](#features) - [Workflow overview](#workflow-overview) - [Getting started](#getting-started) - [Customization](#customization)

</div>

This project contains a ready-to-import n8n workflow for a photocopy, stationery, and office-supplies shop. Customers contact the business through Telegram, while OpenAI analyzes each message, prepares a reply, and determines whether the conversation needs human attention.

> [!IMPORTANT]
> This repository contains an n8n export. Review the file and replace its credential references, Telegram chat IDs, and other instance-specific metadata before sharing or deploying it.

## Features

- Receive incoming Telegram messages with an n8n Telegram Trigger.
- Use OpenAI GPT-4o-mini to understand customer intent.
- Return a structured result with the intention, responsibility level, and suggested reply.
- Automatically reply to the customer in a friendly tone.
- Alert a shop worker when a message is classified as `high` responsibility.
- Keep the workflow focused on shop-related questions, complaints, and requests.

## Workflow Overview

```text
Telegram message
       |
       v
OpenAI: classify intent, responsibility, and reply
       |
       v
Is responsibility high?
   /             \
 yes               no
  |                 |
Worker alert       Customer reply
  |
Customer reply
```

The first OpenAI node returns a JSON object with this shape:

```json
{
  "intensi": "Customer asks whether printing is available",
  "mark": "low",
  "reply": "Yes, we provide printing services. Please send us the document details."
}
```

When `mark` is `high`, the workflow sends the shop worker an alert containing a short reformulation of the customer intention. The customer still receives the generated reply. Messages marked `low` or `medium` are sent directly to the customer without a worker alert.

## Project Structure

```text
.
├── flow/
│   └── My workflow 3.json    # n8n workflow export
└── README.md
```

## Getting Started

### Prerequisites

- A running [n8n](https://docs.n8n.io/hosting/) instance.
- [ngrok](https://ngrok.com/) or another HTTPS tunnel when n8n is running locally.
- A Telegram bot created with [BotFather](https://core.telegram.org/bots#botfather).
- An OpenAI API key with access to `gpt-4o-mini`.
- Access to the Telegram chat where worker alerts should be delivered.

### Expose local n8n with ngrok

Telegram must be able to reach a public HTTPS webhook. If n8n is running on your local machine, start an ngrok tunnel for the n8n port, commonly `5678`:

```bash
ngrok http 5678
```

Copy the HTTPS forwarding URL shown by ngrok and configure n8n to use it as its public webhook URL. For a local environment, this is commonly done with the `WEBHOOK_URL` setting:

```bash
WEBHOOK_URL=https://your-ngrok-domain.ngrok-free.app/
```

Restart n8n after changing the setting, then activate the workflow so the Telegram Trigger can register its webhook. Keep the ngrok process running while testing. The public URL may change when the tunnel restarts unless you use a reserved ngrok domain.

> [!NOTE]
> ngrok is only needed when n8n is hosted locally without its own public HTTPS endpoint. It is not required for n8n Cloud or another correctly configured public deployment.

### Import the workflow

1. Open your n8n instance.
2. Select **Workflows** and choose **Import from File**.
3. Select [`flow/My workflow 3.json`](./flow/My%20workflow%203.json).
4. Open the imported workflow and configure the credentials referenced by the Telegram and OpenAI nodes.
5. Replace the worker alert destination with your own Telegram chat ID.
6. Send a test message to the Telegram bot.
7. Review the execution output and activate the workflow after testing.

> [!NOTE]
> The exported workflow is inactive by default. Telegram updates will not be processed until the workflow is activated in n8n.

### Configure credentials

The workflow requires two n8n credentials:

| Credential | Used by | Purpose |
| --- | --- | --- |
| Telegram API | Telegram Trigger and Telegram nodes | Receive messages and send replies or alerts |
| OpenAI API | OpenAI nodes | Classify messages and generate text |

The customer reply uses the chat ID from the incoming Telegram message. The worker alert currently uses a fixed chat ID in the workflow, so update it before use.

## Example Message Flow

**Customer message:**

> Can you print 20 pages in color tomorrow?

**AI classification:**

```text
Intention: Customer is asking about color printing availability and timing
Responsibility: low
```

**Customer response:**

> Yes, we can help with color printing. Please send the file and let us know when you need it.

For a complaint, unusual request, or message that requires a human decision, the workflow can classify the message as `high`, notify the worker, and still acknowledge the customer.

## Customization

The workflow can be adapted by editing the OpenAI system prompt and n8n expressions. Common changes include:

- Add shop opening hours, services, prices, or ordering rules.
- Define clearer criteria for `low`, `medium`, and `high` responsibility.
- Create a separate branch for medium-priority messages.
- Store messages and classifications in a database or spreadsheet.
- Add conversation memory for multi-message customer interactions.
- Replace the fixed worker chat ID with an environment variable or n8n expression.
- Add an error path and fallback message when OpenAI or Telegram is unavailable.

## Security and Privacy

- Never commit Telegram bot tokens or OpenAI API keys.
- Do not publish workflow exports containing private chat IDs or internal n8n metadata.
- Review the data sent to OpenAI before using the workflow with sensitive customer information.
- Apply least-privilege access to the n8n instance and its credentials.
- Test the workflow with non-sensitive messages before activating it for customers.

## Technologies

- [n8n](https://n8n.io/) for workflow automation
- [Telegram Bot API](https://core.telegram.org/bots/api) for customer and worker messaging
- [OpenAI GPT-4o-mini](https://platform.openai.com/docs/models) for intent classification and reply generation

This project is available under the [MIT License](./LICENSE).
