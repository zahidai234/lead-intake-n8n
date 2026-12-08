# Lead Intake & Instant Follow-up (n8n)

An n8n workflow that captures leads from a website contact form, validates them, stores them in Google Sheets, alerts the business owner by email, and replies to the customer instantly.

> Built and tested with test data only. No real customer data is included in this repository.

## The problem

Small businesses lose customers because leads arrive in different places and get answered late. A message sits in an inbox for hours, nobody notices a typo in a phone number, and the customer has already contacted a competitor.

## The solution

A single workflow that handles every incoming lead the same way, within seconds:

1. The website form sends the lead to an n8n webhook.
2. The workflow checks that `name`, `contact` and `message` are present.
3. A valid lead is appended to a Google Sheet with a timestamp and the status `new`.
4. The owner receives an email alert for the new lead.
5. The customer immediately gets a confirmation response.
6. An incomplete lead is rejected with a clear `400` error and is **not** saved.

## How it works

```mermaid
flowchart LR
    A[Website form] -->|POST JSON| B[Webhook]
    B --> C{Validate Lead}
    C -->|valid| D[Save to Google Sheet]
    D --> E[Email owner]
    E --> F[Respond 200: success]
    C -->|invalid| G[Respond 400: error]
```

| Node | Type | What it does |
|---|---|---|
| Webhook | Webhook (POST `/lead-intake`) | Receives the lead as JSON. Response is sent later by a Respond to Webhook node. |
| Validate Lead | If | Passes only when `name`, `contact` and `message` are all non-empty. |
| Save to Sheet | Google Sheets (append row) | Writes Time, Name, Contact, Message and Status (`new`). |
| Email owner | Gmail (send message) | Sends the owner a "New Lead" email with the lead details. |
| Respond Success | Respond to Webhook | Returns HTTP 200 with a thank-you message. |
| Respond Error | Respond to Webhook | Returns HTTP 400 with an error message. |

## API contract

**Request**

```http
POST /webhook/lead-intake
Content-Type: application/json

{
  "name": "Sara Ahmed",
  "contact": "03111234567",
  "message": "I would like to book an appointment for next week."
}
```

**Success: `200`**

```json
{ "status": "success", "message": "Thank you! Your message has been received. We will contact you soon." }
```

**Invalid input: `400`**

```json
{ "status": "error", "message": "Name, contact and message are required." }
```

Returning a real status code (instead of `200` with an error text) lets any form or application tell success from failure without parsing the message.

## Setup

**Requirements:** an n8n instance (self-hosted or cloud), a Google account, and a Google Cloud OAuth client for Google Sheets and Gmail.

1. **Create the Google Sheet** with these headers in row 1: `Time`, `Name`, `Contact`, `Message`, `Status`.
2. **Import the workflow:** in n8n choose *Import from file* and select `workflow/lead-intake-instant-follow-up.json`.
3. **Connect credentials** (they are intentionally not included in the file):
   - *Save to Sheet*: create a Google Sheets OAuth2 credential, then select your sheet.
   - *Email owner*: create a Gmail OAuth2 credential and set the `To` address (the file uses `owner@example.com`).
4. **Activate** the workflow. Use the *Production* webhook URL (`/webhook/lead-intake`); the *Test* URL (`/webhook-test/...`) only listens once after you click *Test workflow*.
5. **Try it** with the demo form or the commands below.

### Test with curl

```bash
# valid lead -> 200, row added, email sent
curl -X POST http://localhost:5678/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{"name":"Sara Ahmed","contact":"03111234567","message":"Appointment request"}'

# missing name -> 400, nothing saved
curl -X POST http://localhost:5678/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{"name":"","contact":"03111234567","message":"Hello"}'
```

### Demo form

`demo/demo-form.html` is a small contact form that posts to `http://localhost:5678/webhook/lead-intake`. Open it in a browser while the workflow is active. The Webhook node allows cross-origin requests (`*`) so the form can call it from a local file.

## Design decisions

- **Validate before any side effect.** Bad input never reaches the sheet or the owner's inbox.
- **Explicit HTTP status codes.** `200` for success, `400` for invalid input.
- **Raw cell format in Google Sheets.** Phone numbers keep their leading zero (`03111234567`); with automatic formatting Sheets turns them into numbers and drops the `0`.
- **Confirmation to the customer happens in the webhook response**, so it works even when the contact field holds a phone number instead of an email.

## Limitations and next steps

- The webhook has no authentication and allows any origin (`*`) for the demo. For production, restrict the allowed origin and add a secret header or token.
- It runs on a local n8n instance. A public website needs an always-on n8n host.
- No duplicate-lead detection yet (the same person can be saved twice).
- No retry or error alert if Google Sheets or Gmail is temporarily unavailable.
- The owner alert is email only. The notification node can be swapped for Telegram or another channel.

## Tech

n8n (Docker), Google Sheets API (OAuth2), Gmail API (OAuth2), HTTP webhooks and JSON, vanilla HTML/JS for the demo form.

## Author

Zahid, AI Automation & Integration (n8n, Python, APIs).
