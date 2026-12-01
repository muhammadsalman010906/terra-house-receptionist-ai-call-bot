# Terra House — Multilingual AI Voice Receptionist & Real Estate CRM Automation

An end-to-end inbound AI voice receptionist built for **Terra House** (real estate agency operating across Pakistan), engineered to answer inbound phone calls 24/7 in **English, Urdu, and Roman Urdu**, qualify property enquiries, check real-time calendar availability, book site visits/office meetings, and sync leads to a CRM with instant team alerts.

## System Architecture
```mermaid
flowchart LR
    Caller([Inbound Caller<br/>EN / UR / Roman Urdu]) --> Vapi[Vapi AI Voice Receptionist]
    Vapi -->|POST + Header Auth| WH1[n8n: Lead Capture Webhook]
    Vapi -->|POST + Header Auth| WH2[n8n: Appointments Webhook]
    WH1 --> Dedupe{Existing Phone?}
    Dedupe -->|Yes| Update[Google Sheets: Update Lead]
    Dedupe -->|No| Append[Google Sheets: Append Lead]
    Update & Append --> Gmail[Gmail: Team Lead Alert]
    WH2 --> Action{Action Type}
    Action -->|check_availability| CalCheck[Google Calendar: Free/Busy]
    Action -->|book_appointment| CalBook[Google Calendar: Create Event]
    CalBook --> SheetApt[Google Sheets: Log Appointment]
    CalCheck & SheetApt -->|JSON Response| Vapi
```

## Tech Stack
* **Voice AI Engine:** Vapi (Multilingual STT via Soniox, GPT-4.1 reasoning, custom API Request tool calling)
* **Workflow Automation:** n8n (Webhook triggers with Header Authentication, conditional routing, `Asia/Karachi` timezone normalization)
* **CRM & Audit Database:** Google Sheets (`Leads` & `Appointments` tabs with phone-number deduplication)
* **Scheduling:** Google Calendar (Real-time availability check + automated event creation)
* **Team Notifications:** Gmail (Automated new & returning caller lead alerts)

## Repository Structure
* `n8n/lead-capture-workflow.json` — Webhook -> Deduplication check -> Google Sheets CRM -> Gmail notification
* `n8n/appointments-workflow.json` — Webhook -> Availability vs. Booking router -> Google Calendar -> Google Sheets Appointments log
* `vapi/system-prompt.txt` — Production voice prompt and conversation guardrails
* `vapi/tools-schema.json` — Sanitized Vapi custom tool schemas (`save_lead` & `manage_appointment`)
* `docs/crm-schema.md` — Google Sheets column structure and deduplication rules

## Quick Setup (Deploying for Any Real Estate Agency)
1. Create a Google Sheet with two tabs (`Leads` and `Appointments`) using the column headers in `docs/crm-schema.md`.
2. Import both JSON files from `n8n/` into your n8n instance, attach your Google Sheets, Google Calendar, and Gmail OAuth credentials, and configure a Header Auth secret.
3. Create `save_lead` and `manage_appointment` in Vapi using `vapi/tools-schema.json`, paste `vapi/system-prompt.txt` into your assistant, and bind a phone number or SIP trunk.
