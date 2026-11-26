# Pharmacy MCP Server

**Stock, expiry and drug-reference tools for an AI agent, built in n8n, with human approval for anything that changes data.**

A pharmacist at a busy counter doesn't want a dashboard. They want to ask a question and get a straight answer: *What's about to expire? Do we still have this? What should I know before dispensing it?* This project gives an AI agent exactly the tools to answer those questions, and the judgement to know what it shouldn't do alone.

> **Demo video:** [WATCH HERE]([YOUR_YOUTUBE_LINK](https://youtu.be/OHHeoAxaC20))
> *(add a screenshot or GIF of the chat page here: `docs/chat-demo.png`)*

---

## What it does

The server exposes four tools over the Model Context Protocol (MCP). An AI agent (Gemini, running in n8n) decides when to call them.

| Tool | What it does | Example question |
|---|---|---|
| `check_stock` | Finds a drug by generic or brand name and returns usable quantity across batches (expired batches excluded), a low-stock flag, per-batch expiry status and shelf location. | "Do we have Brufen in stock?" |
| `list_expiring` | Lists batches already expired and batches expiring within N days, soonest first, with quantities and locations. | "What do I need to pull off the shelf this month?" |
| `lookup_drug` | Fetches reference label information (indications, contraindications, warnings, interactions) from the US FDA drug label database via openFDA, with the source named every time. | "What are the main warnings for ibuprofen?" |
| `flag_for_reorder` | Requests a reorder. Sends an approval request to Slack and only logs the reorder to a sheet if a human approves. | "Amoxicillin is running low, flag 100 units for reorder." |

---

## How it fits together

```
Chat page (n8n hosted chat, Basic Auth)
        |
   AI Agent (Gemini)  ---- memory
        |
   MCP Client Tool
        |
   MCP Server (n8n MCP Server Trigger)
        |
   +----+-----------+-----------------+------------------+
   |                |                 |                  |
check_stock   list_expiring      lookup_drug      flag_for_reorder
   |                |                 |                  |
Google Sheet   Google Sheet      Google Sheet ->     Google Sheet ->
 (Stock)        (Stock)          openFDA API         Slack approval ->
                                                     Google Sheet (Reorder)
```

Each tool is its own n8n sub-workflow, called from the MCP server through a "Call n8n Workflow" tool. The workflows live in [`/workflows`](./workflows).

---

## Design decisions

Most of the interesting work in this project is in the small decisions about what a tool should and shouldn't do.

- **Expired stock doesn't count as available.** `check_stock` subtracts expired batches from the usable quantity and reports how many units were excluded. A reorder shouldn't be justified, or avoided, because of stock nobody can dispense.
- **Expired batches are always reported.** `list_expiring` shows expired stock in its own "remove from shelf now" section regardless of the time window asked for. It's a safety issue, not a scheduling one.
- **Status is computed in code, not by the model.** Each batch comes back already labelled `expired`, `expiring_soon` or `ok`. Models are unreliable at date arithmetic, so the workflow does it.
- **Brand names resolve to generic names through the pharmacy's own records.** Many local brands (Brufen, Lonart) don't exist in the US label database. `lookup_drug` maps a brand to its generic name from the stock sheet before querying openFDA.
- **The tool refuses to vouch for mislabelled data.** Some label records file unrelated text under the interactions section. The tool checks whether the text actually reads like interaction information and otherwise returns an explicit "not reliably available" message, so the agent can't present a gap as a clean result.
- **The best label wins.** openFDA returns several label records per drug (over-the-counter and prescription, from different manufacturers). The tool fetches a few and keeps the one with the most useful sections filled in.
- **Writes are validated in code and gated by a human.** `flag_for_reorder` rejects invalid quantities before anything is sent, matches drug names exactly (no guessing on a write), shows the approver the *usable* stock figure, and logs nothing unless the request is approved in Slack. The agent is instructed to say a reorder was logged only when the tool returns `logged`.
- **Every drug-information answer carries its source and a notice** that the information comes from US labels and is not clinical advice.

---

## Run it yourself

**You'll need:** an n8n instance (cloud or self-hosted), a Google account, a Slack workspace, a Google AI Studio (Gemini) API key, and a free openFDA API key.

1. **Create the sheet.** Make a Google Sheet with two tabs:
   - `Stock`: import [`sample-data/Stock.csv`](./sample-data/Stock.csv). Format the `expiry_date` column as **plain text** (`YYYY-MM-DD`).
   - `Reorder`: headers only:
     `requested_at, generic_name, brand_name, strength, dosage_form, supplier, quantity_requested, available_at_request, reorder_level, status`
2. **Import the workflows** from `/workflows` into n8n.
3. **Add credentials** in n8n: Google Sheets, Slack, Gemini, and a Query Auth credential named `api_key` for openFDA.
4. **Replace placeholders** in the workflow nodes: `YOUR_SHEET_ID`, your Slack channel or user, and your n8n URL.
5. **Publish** the MCP server workflow and copy its production URL into the agent's MCP Client Tool.
6. **Turn on the hosted chat** on the Chat Trigger (Hosted Chat, with Basic Auth enabled) and publish the agent workflow.

**Try these:**

1. "What do I need to pull off the shelf this month?"
2. "Do we have Brufen in stock, and what are its main warnings?"
3. "Amoxicillin is running low, flag 100 units for reorder."

---

## Limitations

- The inventory is **fictional demo data**. Do not point this at real patient or pharmacy records without proper access controls.
- Drug information comes from **US FDA labels** and may differ from the product registered with NAFDAC in Nigeria. It is reference information, **not clinical advice**, and the tool deliberately does not return dosing.
- Label sections in public data can be incomplete or mislabelled; the tool says so rather than guessing.
- The hosted chat is protected with Basic Auth to protect model quota and the approval channel. A public deployment would need proper rate limiting.

---

## Why I built it

Most automation demos stop at "it works." I wanted one where the details a pharmacist cares about are built into the logic: what counts as stock, what needs removing from the shelf, and who has to say yes before anything is ordered.

Built by **Oluwaseyi**, a pharmacy student who builds automation. [LinkedIn](YOUR_LINKEDIN) · [Other MCP project: GHL lead-to-booking server](YOUR_GHL_REPO_LINK)
