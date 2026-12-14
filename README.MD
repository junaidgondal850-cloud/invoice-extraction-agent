# Invoice Extraction Agent — AI-Powered Invoice Data Entry Automation

An automation that watches an inbox for incoming invoices, reads the attached PDF, extracts the key billing details using AI, and logs everything into a Google Sheet automatically — no manual data entry required. Built entirely in **n8n**, using **OpenAI** to read and structure the invoice content.

Designed for small businesses and accounts-payable teams that receive invoices by email and currently copy the details into a spreadsheet by hand.

---

## 🎯 Problem It Solves

Every invoice that lands in an inbox has to be opened, read, and manually re-typed into a ledger or spreadsheet: vendor name, invoice number, date, due date, amount. It's repetitive, error-prone, and easy to fall behind on — especially once volume picks up.

This automation turns "an invoice email arrived" into "a row appears in the spreadsheet," with zero manual entry.

---

## 🧠 How It Works

```
Gmail Trigger — watches the inbox for new emails with a PDF attachment
        ↓
Extract from File — pulls the raw text out of the PDF
        ↓
Information Extractor (OpenAI) — reads the text and pulls out:
        vendor name · invoice number · invoice date · due date · total amount
        ↓
Google Sheets — the structured data is appended as a new row
```

The Gmail Trigger only fires for emails that actually look like invoices (`has:attachment filename:pdf`), so the workflow doesn't run on every email that arrives — only the ones worth processing.

---

## 🛠️ Tech Stack

| Component | Tool Used | Why |
|---|---|---|
| Inbox monitoring | n8n Gmail Trigger | Polls for new, matching emails automatically — no manual checking |
| PDF text extraction | n8n Extract from File | Converts the PDF attachment into plain text the AI can read |
| Data extraction | OpenAI (via Information Extractor) | Reliably pulls structured fields out of unstructured invoice text, regardless of the invoice's layout or template |
| Record keeping | Google Sheets | Familiar, shareable ledger that any team member (or accountant) can open |

---

## 📁 Repository Structure

```
├── workflows/
│   └── invoice-extraction-agent.json   # The complete n8n workflow
├── sample-data/
│   └── sample-invoice.pdf              # Example invoice used for testing
├── screenshots/
└── README.md
```

---

## 🚀 How to Run This Yourself

1. Create a free [n8n](https://n8n.io) account (cloud or self-hosted).
2. Connect a Gmail account in n8n via OAuth (used to read incoming invoice emails).
3. Get an [OpenAI](https://platform.openai.com) API key (billing required; cost per invoice is minimal).
4. Connect a Google account via OAuth for Google Sheets, and create a sheet with the columns: `Vendor`, `Invoice Number`, `Invoice Date`, `Due Date`, `Amount`.
5. Import `workflows/invoice-extraction-agent.json`, add your Gmail, OpenAI, and Google Sheets credentials.
6. Activate the workflow — it will now process every new invoice email automatically.

---

## 💡 What I Learned

- Reading and extracting text from binary attachments (PDFs) inside an automation pipeline
- Using an LLM for structured data extraction instead of brittle regex or template-matching rules — so it keeps working even when invoice formats vary between vendors
- Scoping a trigger with search filters so a workflow only runs on relevant events, not every single email
- Debugging real integration issues step by step (binary field names, API host formatting, database permissions)

---
