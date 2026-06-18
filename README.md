![Workflow Screenshot](images/HotelManagementAssistant.jpeg)

# Hotel Management Assistant

An AI-powered WhatsApp agent built in **n8n** that acts as a virtual manager for a food delivery / hospitality business — handling customer conversations end-to-end, from menu questions to placing orders, directly inside WhatsApp.

##  Overview

Customers message the business's WhatsApp number, which triggers the workflow via the **WhatsApp Trigger** node. An **AI Agent**, powered by **Cohere**, interprets the message and decides which tool it needs to call, then replies through the **Send Message** node — all within a single WhatsApp conversation thread. The agent is designed to act like a real manager: it never guesses at stock or menu items, always checks real data before responding, and only logs an order once the customer has confirmed everything.

##  How It Works

1. A customer sends a WhatsApp message.
2. The AI Agent reads the message and decides whether it needs to check inventory, answer an FAQ, or log a confirmed order.
3. It calls the relevant Google Sheets tool, gets real data back, and responds naturally — never inventing information.
4. Once an order is fully confirmed by the customer, it's appended as a new row in the Orders sheet.

##  Tools the Agent Can Call

**Inventory (Read)** — Checks current stock and availability of food items before confirming anything to the customer.

**FAQ's (Read)** — Answers general questions like delivery hours, payment methods, and delivery areas.

**Order Updation (Append)** — Logs a new row into the Orders sheet once the customer has confirmed their full order.

Keeping these as three separate sheets — rather than one — makes the agent's tool selection more accurate and lets non-technical staff update inventory or FAQs without ever touching the workflow itself.

##  Memory

A **Simple Memory** node tracks the conversation per chat session, so the agent remembers earlier context (like an item the customer already mentioned) across multiple WhatsApp messages instead of treating each one in isolation.

##  Tech Stack

n8n (workflow automation / agent orchestration), WhatsApp Business Cloud API (messaging channel), Cohere (chat model powering the AI Agent), Google Sheets API (inventory, FAQs, and order storage).

## 🚀 How to Use

1. Download `workflow.json` from this repo.
2. In n8n, go to Workflows → Import from File.
3. Select the downloaded JSON file.
4. Reconnect your own credentials (WhatsApp Business API, Google Sheets, Cohere).
5. Set up your own Inventory, FAQ, and Orders Google Sheets matching the expected column structure.
6. Activate the workflow and start chatting via WhatsApp.

##  Challenges Solved

Fixing schema validation errors on Google Sheets tool parameters. Enforcing reliable tool-calling behavior through explicit, scoped system prompts and tool descriptions. Preventing the agent from guessing menu items or stock status not present in the data. Selecting an LLM provider with consistent function-calling support. Structuring multi-tool logic so the agent reliably picks the right tool for each type of question.
