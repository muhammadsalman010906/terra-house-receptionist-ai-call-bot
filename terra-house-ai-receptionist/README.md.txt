# Terra House — Multilingual AI Voice Receptionist & Real Estate CRM Automation

An end-to-end inbound AI voice receptionist built for **Terra House** (real estate agency operating across Pakistan), designed to answer phone calls 24/7 in **English, Urdu, and Roman Urdu**, qualify property enquiries, check real-time calendar availability, book site visits/office meetings, and sync leads to a CRM with instant team alerts.

## Architecture & Tech Stack
* **Voice AI Engine:** [Vapi](https://vapi.ai) (Multilingual STT via Soniox, GPT-4.1 reasoning, custom API Request tool calling)
* **Workflow Automation:** [n8n](https://n8n.io) (Webhook triggers with Header Authentication, conditional routing, timezone normalization)
* **CRM & Audit Database:** Google Sheets (`Leads` & `Appointments` tabs with phone-number deduplication)
* **Scheduling:** Google Calendar (Real-time availability check + automated event creation in `Asia/Karachi`)
* **Team Notifications:** Gmail (Automated new & returning caller lead summaries)

## Key Features
1. **Multilingual Voice Handling:** Seamless switching between English, Urdu, and Roman Urdu with concise one-question-at-a-time pacing.
2. **Smart Lead Qualification & Deduplication:** Captures buyer, seller, tenant, and investor requirements, formats phone numbers, updates existing rows for repeat callers, and logs new leads without duplicates.
3. **Live Calendar Availability & Booking:** Checks `Asia/Karachi` calendar slots mid-call before confirming and booking site visits or office meetings.
4. **Guardrails & Security:** Strictly avoids inventing property listings, prices, or guaranteed returns; endpoints are secured via custom HTTP Header Authentication (`X-Terra-Secret`).

## Repository Structure
* `n8n/lead-capture-workflow.json` — Webhook -> Deduplication check -> Google Sheets CRM -> Gmail notification
* `n8n/appointments-workflow.json` — Webhook -> Availability vs. Booking router -> Google Calendar -> Google Sheets Appointments log
* `vapi/system-prompt.txt` — Production voice prompt and conversation guardrails
* `vapi/tools-schema.json` — Sanitized Vapi custom tool schemas (`save_lead` & `manage_appointment`)

## Quick Setup (Cloning for a New Agency)
1. Create a Google Sheet with two tabs (`Leads` and `Appointments`) matching the column headers in the n8n nodes.
2. Import both JSON files from `n8n/` into your n8n instance, attach your Google Sheets, Google Calendar, and Gmail OAuth credentials, and set a Header Auth secret.
3. Create `save_lead` and `manage_appointment` in Vapi using `vapi/tools-schema.json`, attach them to your assistant with `vapi/system-prompt.txt`, and connect a SIP trunk or phone number.
