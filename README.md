# 🍽️ Restaurant Customer Services

A WhatsApp-first ordering and customer-service system for a small restaurant, built with **n8n**, **Supabase**, the **WhatsApp Cloud API**, and a **Next.js** storefront.

The customer browses the menu, places an order, edits it, pays, and follows the order to the door — all inside a normal WhatsApp conversation, in Egyptian Arabic. The restaurant owner only steps in for one thing: approving a payment.

> **About this repository:** it explains the idea and the workflow. It is a write-up, not a distribution — there is no implementation code, no database schema, no workflow export, and no credentials here.

---

## 🎯 The Problem

A small restaurant runs its orders on one WhatsApp number. At peak hours the same five questions arrive over and over:

- What's on the menu today?
- I want a medium koshari.
- Where is my order?
- Can I change what I ordered?
- I sent the transfer — did it arrive?

Answering by hand does not scale. Messages go unread, orders get written down twice or not at all, and the customer has no idea whether anything is happening.

---

## 💡 The Idea

Keep the WhatsApp number. Put an agent behind it.

The customer writes the way they already write. The agent reads the real menu, writes a real order into a real database, and reports the real status back. Nothing about the experience asks the customer to learn an app.

---

## ⚙️ How It Works

### 1. Two ways in, one workflow

Orders arrive from **WhatsApp** or from the **website**. Both land on the same n8n webhook, so there is one path to maintain instead of two. A web checkout hands off to WhatsApp with a short verification code, so the order is still confirmed by the person who owns the number.

### 2. Guardrails before the model

Before anything reaches the agent, the workflow checks whether the number is blocked, whether the customer has outstanding warnings, and whether the message is off-topic. Off-topic messages get one polite note per day and are otherwise ignored — abuse does not become an expensive model call.

### 3. The agent

A small, cheap model with a short memory window, a tight system prompt, and a fixed set of tools. The rules that matter are not suggestions in a prompt — they are the only tools it has.

### 4. Every tool is a database function

This is the core design decision. The agent cannot write an order by describing one; it calls a function and the database decides whether the call is valid. Each tool maps to one operation:

| Tool | What it does |
| --- | --- |
| `menu` / `item details` | reads the live menu — the agent never invents an item |
| `place order` | writes the order and returns the order number |
| `edit order` | allowed only while the order has not reached the kitchen |
| `order status` | reads the current state |
| `cancel order` | cancels, and records the customer's reason |
| `payment proof` | stores the transfer screenshot for review |
| `warn customer` | three warnings, then the number is blocked |

If a tool refuses, the agent has to tell the customer the truth. There is no path where a confirmation exists only in the conversation.

### 5. Payment with a human in the loop

The customer sends a screenshot of the transfer. It is stored, and the owner gets an email with two buttons: **Approve** or **Reject**. The n8n execution pauses on a Wait node until one of them is clicked, then tells the customer what happened. Money never moves on the model's word.

### 6. Status updates are pushed, not polled

When an order's status changes, a database trigger fires and calls n8n directly. The customer gets a WhatsApp message the moment the kitchen starts, the driver leaves, or the order is delivered. Nothing polls, and the restaurant never has to remember to send an update.

---

## 🧭 The Workflow

![Workflow](./docs/workflow.png)

---

## 🎬 Demo

A one-minute walkthrough of the idea and the flow:

[`docs/demo.mp4`](./docs/demo.mp4)

![Workflow animation](./docs/workflow-preview.gif)

---

## 🛠️ Technologies Used

- **n8n** — orchestration, the AI agent, and the human-approval wait.
- **Supabase (Postgres + Storage)** — the source of truth; every tool is a database function.
- **WhatsApp Cloud API** — the channel: text, buttons, and images.
- **Next.js on Vercel** — the storefront, cart, and checkout hand-off.
- **OpenRouter** — model access for the agent.

---

## ✨ Features

- Ordering in natural Egyptian Arabic, no commands to memorise.
- One WhatsApp number for the menu, ordering, editing, payment, and tracking.
- A website that hands off to WhatsApp with a verification code.
- Orders, edits, and cancellations written straight into Postgres.
- Edits allowed until the order reaches the kitchen, refused after.
- Payment proof reviewed by a human, approved or rejected by email.
- Push status updates driven by a database trigger.
- Off-topic handling, warnings, and automatic blocking for abuse.
- Buttons for confirm / edit / cancel instead of free-text guessing.

---

## 📌 Example

**Customer:**

    عايز أوردر كشري وسط وكوباية عصير

**The agent:**

- reads the live menu and confirms both items exist
- writes the order and returns the order number
- sends a summary with three buttons: confirm, edit, cancel

**Then:**

    حوّلت الفلوس  →  the screenshot goes to the owner's inbox
                   →  the owner taps Approve
                   →  "تم تأكيد الدفع، طلبك دخل التحضير"

And from that point the customer gets a message at every status change, without asking.

---

## 🧱 Design Notes

A few decisions that shaped the build more than the model choice did:

- **Tools over prompts.** Anything that must be true is enforced by a database function, not by a sentence in the system prompt.
- **Cheap by default.** A small model with a short memory window; the expensive work is a SQL call, not a longer context.
- **One entry point.** Both channels share a webhook, so a fix lands in one place.
- **Humans where money is.** Payments wait for a person. Everything else does not.

---

## 🚀 Future Improvements

- A menu search tool so the full menu stops riding along in every request.
- An admin panel for the owner instead of email-only approvals.
- A daily summary of orders, revenue, and cancellations.
- Voice notes as an ordering input.
- Approved message templates so the bot can open a conversation, not only reply.
- Tighter row-level security review before multi-restaurant use.

---

## 📄 What's in This Repository

    Restaurant-Customer-Services/
    │
    ├── docs/
    │   ├── workflow.png            architecture diagram
    │   ├── workflow-preview.gif    animated excerpt
    │   └── demo.mp4                one-minute walkthrough
    └── README.md

No source code, no workflow export, no schema, no credentials.

---

## 👨‍💻 About

This project is an experiment in how far a single WhatsApp number can be pushed as a complete ordering channel for a small business — and in where an AI agent should be trusted and where a database, or a human, should have the final word.
