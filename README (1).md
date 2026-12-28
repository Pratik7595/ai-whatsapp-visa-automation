# AI WhatsApp Visa Automation (n8n)

A WhatsApp bot for travel agencies that takes a visa applicant from first "Hi" to "your visa status is available" without manual follow-up. Built in **n8n** with the **Meta WhatsApp Cloud API**, **LlamaParse** for document parsing, an **LLM on Groq** for passport-number extraction, and **Google Sheets** as the case database.

> This is version 2 of my WhatsApp visa workflow. It replaces the earlier webhook-based build with the official Meta WhatsApp Cloud API, adds AI passport reading and an automatic payment update.

---

## What it does

1. **Greets new applicants.** When an unknown number messages the business on WhatsApp, the bot saves them in a `Users` sheet and asks for their travel document.
2. **Reads the passport with AI.** When the applicant sends a photo or PDF, the workflow downloads it from WhatsApp, sends it to LlamaParse to turn it into text, and asks an LLM to pull out the passport number from the printed field.
3. **Opens a case.** The passport number goes into a `Cases` sheet with payment status `pending`, and the applicant is told their documents are being processed.
4. **Answers status questions.** If the applicant writes again, the bot replies based on where their case is: documents still needed, processing, payment pending, or visa ready.
5. **Confirms payment.** When staff change `payment_status` in the `Cases` sheet, a Google Sheets trigger sends the applicant a payment-received message with the visa status link and moves their state to `VISA_STATUS_AVAILABLE`.

## How it works

### Architecture

```mermaid
flowchart TD
    A(["📱 Applicant on WhatsApp"]) -->|Inbound message| B["Meta WhatsApp Cloud API"]
    B -->|Webhook over HTTPS| C["WhatsApp Trigger node"]
    C --> D["Code node: Normalise payload (phone, name, text, media ID)"]
    D --> E[("Google Sheets: Users tab")]
    E --> F{"Existing applicant?"}
    F -->|No| G["Append row: AWAITING_DOCUMENTS"]
    G --> S1["Send message node: Welcome and request passport"]
    F -->|Yes| H{"Switch on state"}

    H -->|AWAITING_DOCUMENTS| I{"Document attached?"}
    I -->|No| S2["Send message node: Request document again"]
    I -->|Yes| J["Update row: DOCUMENT_PROCESSING"]
    I -->|Yes| S3["Send message node: Documents received"]
    I -->|Yes| K

    subgraph IDP ["Intelligent document processing"]
        K["Meta Graph API: Resolve media ID to download URL"] --> L["Download passport image (bearer token)"]
        L --> M["LlamaParse: Upload, returns job ID"]
        M --> N["Wait node"]
        N --> O{"LlamaParse: Job status COMPLETED?"}
        O -->|No| N
        O -->|Yes| P["LlamaParse: Retrieve parsed text"]
        P --> Q["Basic LLM Chain + Groq gpt-oss-120b: Extract passport number as JSON"]
    end

    Q --> R[("Google Sheets: Cases tab, payment pending")]
    Q --> T["Update row: PAYMENT_PENDING"]

    H -->|DOCUMENT_PROCESSING| S4["Send message node: Processing update"]
    H -->|PAYMENT_PENDING| S5["Send message node: Payment reminder"]
    H -->|VISA_STATUS_AVAILABLE| S6["Send message node: Visa status link"]

    U["Google Sheets Trigger: payment_status changed"] --> V["Update row: VISA_STATUS_AVAILABLE"]
    U --> S7["Send message node: Payment confirmed and visa link"]

    S1 & S2 & S3 & S4 & S5 & S6 & S7 -->|Outbound via Cloud API| B2["Meta WhatsApp Cloud API"]
    B2 -->|Delivered reply| A
```

### Step-by-step flow

1. **Inbound message:** The applicant's WhatsApp message reaches the Meta WhatsApp Cloud API, which delivers it to the n8n WhatsApp Trigger over an HTTPS webhook.
2. **Payload normalisation:** A JavaScript Code node extracts the sender's phone number, name, message text and media ID.
3. **Applicant lookup:** The workflow queries the `Users` sheet. A new applicant is saved with the state `AWAITING_DOCUMENTS` and receives a welcome message requesting the passport.
4. **State routing:** For an existing applicant, a Switch node routes the conversation by the applicant's current state.
5. **Document intake:** In `AWAITING_DOCUMENTS`, if a document is attached, the state moves to `DOCUMENT_PROCESSING` and the applicant is notified. If not, the workflow requests the document again.
6. **Media retrieval:** The workflow resolves the media ID through the Meta Graph API and downloads the passport image with a bearer token.
7. **Document parsing:** The image is uploaded to LlamaParse, which returns a job ID. A Wait node and a status check poll the job until it is `COMPLETED`, then the parsed text is retrieved.
8. **Entity extraction:** A Basic LLM Chain running `gpt-oss-120b` on Groq extracts the passport number as structured JSON.
9. **Case creation:** The passport number is written to the `Cases` sheet with payment status `pending`, and the applicant's state moves to `PAYMENT_PENDING`.
10. **Status replies:** Later messages receive a reply matched to the current state: processing update, payment reminder or visa status link.
11. **Payment confirmation:** When staff update `payment_status` in the `Cases` sheet, a Google Sheets Trigger sends the payment confirmation with the visa status link and sets the state to `VISA_STATUS_AVAILABLE`.

The applicant's progress is kept as a simple state machine in the `Users` sheet:

`AWAITING_DOCUMENTS` -> `DOCUMENT_PROCESSING` -> `PAYMENT_PENDING` -> `VISA_STATUS_AVAILABLE`

## Tech stack

| Part | Tool |
|---|---|
| Workflow engine | n8n (self-hosted with Docker) |
| Messaging | Meta WhatsApp Cloud API (WhatsApp Trigger + WhatsApp nodes) |
| Document parsing | LlamaParse v2 API (HTTP Request nodes) |
| Data extraction | Groq, `openai/gpt-oss-120b`, via n8n Basic LLM Chain |
| Database | Google Sheets (`Users` and `Cases` tabs) |
| Custom logic | JavaScript Code node |
| Local tunnel for testing | ngrok |

## Screenshots

All screenshots are in the [`screenshots`](screenshots) folder. They show each run of the workflow passing in n8n and the full WhatsApp conversation on the applicant's phone.

**1. New customer: first message, saved to the Users sheet, welcome reply**

![New customer run](screenshots/01-new-customer.png)

**2. Document processing: passport downloaded, parsed by LlamaParse, passport number extracted by the LLM, case opened**

![Document processing run](screenshots/02-document-processing.png)

**3. Payment: Google Sheets trigger sends the payment confirmation and visa status link**

![Payment confirmation run](screenshots/03-payment-visa-available.png)

**4. The applicant's side: the full WhatsApp conversation**

![WhatsApp conversation](screenshots/04-whatsapp-chat.jpg)

## Setup

1. **Import the workflow.** In n8n, create a new workflow and import the JSON file from this repo.
2. **Create a Google Sheet** with two tabs:
   - `Users`: columns `name`, `number`, `state`, `media_url`
   - `Cases`: columns `number`, `passport_number`, `payment_status`
3. **Add your credentials in n8n** (none are stored in the JSON):
   - WhatsApp (Meta Cloud API access token, ideally a permanent System User token) for the WhatsApp and HTTP Request nodes
   - WhatsApp Trigger (Meta app ID and secret)
   - Google Sheets and Google Sheets Trigger (OAuth)
   - LlamaParse API key as a Header Auth credential (`Authorization: Bearer <key>`)
   - Groq API key
4. **Replace the placeholders** in the nodes:
   - `YOUR_GOOGLE_SHEET_URL` with your sheet's link
   - `YOUR_PHONE_NUMBER_ID` with your WhatsApp business phone number ID from Meta
   - In the `Cases` append and Google Sheets Trigger nodes, pick your `Cases` tab again from the list
5. **Expose n8n to Meta.** For local testing, run n8n behind a public HTTPS URL (for example ngrok) and set it as the webhook URL in your Meta app.
6. **Activate the workflow** and send "Hi" to your WhatsApp business number.

## Known limitations and next steps

- The `DOCUMENT_PROCESSING` update can finish after the `PAYMENT_PENDING` update and overwrite it. The fix is to chain the two sheet updates in order instead of running them in parallel.
- Retry and error handling for LlamaParse and the LLM step (for example a limit on polling loops and a fallback message).
- Staff approval step before a case moves to payment.
- Cloud hosting instead of a local Docker + ngrok setup.
- Approved WhatsApp message templates for messages sent outside the 24-hour customer service window.

## License

MIT. See [LICENSE](LICENSE).
