# BrightReach Lead Survey & Review Automation — Complete Build Documentation

## 1. Overview

This system takes an existing lead (already in a Google Sheet, with a Booking ID) through
a scheduled feedback request, a custom survey, and an automatic response based on how happy
the customer was — all without adding new scenarios beyond Make's 2-scenario limit.

**The flow:**
1. A lead already exists in the Leads Google Sheet (Booking ID already assigned elsewhere in your system).
2. You set a `Send DateTime` and `Invite Status = Pending` on that row.
3. **Scenario 1** picks it up on schedule, sends an email + SMS containing a personalized survey link, then marks it `Sent`.
4. The customer opens the link → fills out a 4-question survey (`survey.html`).
5. On submit: 4–5★ → thank-you message + **automatic redirect** to your Google Business review page. 1–3★ → apology message shown inline, no redirect.
6. The response is sent to a Make webhook. **Scenario 2** logs it, then routes it:
   - **4–5★:** thank-you email/SMS, invite to book again, mark lead `Responded (Positive)`.
   - **1–3★:** apology email/SMS, log a support ticket in `Chatbot_Tickets` for a human to follow up, mark lead `Responded (Negative)`.
7. `dashboard.html` gives you a live, no-login view of all leads and responses, plus a QR code generator for the survey link.

**Why this design fits a 2-scenario limit:** the star-rating branching happens client-side in
`survey.html` (plain JavaScript), and the Booking-ID matching lives in your Leads sheet — so Make
only ever needs to do two jobs: *send the invite* (Scenario 1) and *react to the response* (Scenario 2).

---

## 2. Why the original Google Forms / Tally approach was replaced

Two form-builder approaches were tried before landing on a custom HTML page:

- **Google Forms:** supports branching between *sections*, but has no way to auto-redirect a
  browser to an external URL conditionally — only a static confirmation screen with a clickable link.
- **Tally.so:** supports named endings and *does* have a "Redirect on completion" setting — but
  it's a single form-wide setting, not conditional per branch. Turning it on would have redirected
  **every** submission (including angry 1-star reviews) straight to the public Google review page.

**The fix:** a custom static HTML page. Since it runs entirely in the customer's own browser, plain
JavaScript can trigger `window.location.href` immediately after submit, conditional on whatever
rating they picked — something no third-party form tool here could safely do per-branch.

---

## 3. Google Sheets structure

### 3.1 Leads sheet (`Chatbot_Leads`)
Existing columns (unchanged) plus four added for this workflow:

| Column | Notes |
|---|---|
| Lead Name, Email, Contact Number, Company, Requirement, Service Interested In, Source, Lead Status, Created At | Existing, untouched |
| **Booking ID** | Already existed — reused as the unique identifier throughout this workflow instead of creating a new Lead ID |
| **Send Date** *(deprecated — see below)* | Originally a separate column |
| **Send Time** *(deprecated — see below)* | Originally a separate column |
| **Send DateTime** | Replaces the two separate columns above. Format: `DD-MM-YYYY hh:mm A`, e.g. `02-08-2026 09:00 AM` |
| **Invite Status** | `Pending` → `Sent` |
| **Survey Status** | blank → `Responded (Positive)` or `Responded (Negative)` |

> ⚠️ **Phone number formatting gotcha:** Contact Number is stored **with country code, no leading
> `+`**, e.g. `923115041955`. Google Sheets was silently dropping a leading `0` when numbers were
> typed as plain numerics with a local format — storing the full country code instead sidesteps
> this entirely. Twilio's "To" field is set as `+{{Contact Number}}` to complete the E.164 format.

### 3.2 Survey_Responses sheet (new)
Created specifically to replace the Google Form's auto-generated response sheet, since a static
HTML page can't create its own spreadsheet. Populated by Scenario 2, one row per submission,
**before** the positive/negative branching happens.

| Column | Source (from webhook payload) |
|---|---|
| Booking ID | `{{bookingId}}` |
| Rating | `{{rating}}` |
| Communication | `{{communication}}` |
| Use Again | `{{useAgain}}` |
| Recommend | `{{recommend}}` |
| Comments | `{{comments}}` |
| Submitted At | `{{submittedAt}}` |

This sheet is published to the web as CSV (Google Sheets → File → Share → Publish to web → this
tab → CSV format) so `dashboard.html` can read it with no backend.

### 3.3 Chatbot_Tickets sheet (existing, reused)
Bad reviews (1–3★) are logged here instead of a separate "Needs Follow-Up" tab, so they show up
alongside the business's other support tickets.

| Column | Value for a negative survey response |
|---|---|
| Ticket ID | Generated in Make: `"TKT-" + upper(substring(replace(uuid; "-"; ""); 1; 8))` |
| Category | `General Complaint` |
| Subcategory | `negative_survey_response` |
| Priority | `Medium` |
| Status | `Open` |
| Lead Name / Email / Contact Number | From the Leads-sheet lookup by Booking ID |
| Description | `"Rating: " + {{rating}} + "/5. Comment: " + {{comments}}` |
| Related Booking ID | `{{bookingId}}` |
| Chat Summary | left blank (not applicable here) |
| Escalated To Human | `No` |
| Escalation Reason | left blank |
| Resolution Notes | left blank |
| Created At / Updated At | `formatDate(now; "DD-MM-YYYY hh:mm A")` |

---

## 4. survey.html (customer-facing survey)

A single self-contained HTML file — no build tools, no external backend beyond the webhook call.

### Config block (top of file)
```js
const CONFIG = {
  MAKE_WEBHOOK_URL: "https://hook.us1.make.com/REPLACE_WITH_YOUR_WEBHOOK_ID",
  GOOGLE_REVIEW_URL: "https://search.google.com/local/writereview?placeid=REPLACE_WITH_YOUR_PLACE_ID",
  BUSINESS_NAME: "BrightReach"
};
```

### Behavior
- Reads `?bid=BK-XXXXXXXX` from the URL and stores it as the Booking ID for this session.
- 5-star rating control, plus 3 multiple-choice question groups (Communication, Use Again, Recommend), plus an optional comment box.
- On submit:
  - POSTs a JSON payload to `MAKE_WEBHOOK_URL` (fire-and-forget — a slow/failed webhook doesn't block the UI).
  - If rating ≥ 4 → shows a thank-you screen, then **auto-redirects** to `GOOGLE_REVIEW_URL` after ~1.8 seconds via `window.location.href`.
  - If rating ≤ 3 → shows an apology message inline. No redirect.

### Payload sent to the webhook
```json
{
  "bookingId": "BK-DD72C058",
  "rating": 5,
  "communication": "Excellent",
  "useAgain": "Yes",
  "recommend": "Yes",
  "comments": "Great service!",
  "submittedAt": "2026-08-03T10:15:00.000Z"
}
```

### Personalized link format
Built by Scenario 1 and used in the invite email/SMS:
```
http://localhost:8000/survey.html?bid=BK-DD72C058
```

> ⚠️ **`localhost` only works on the same machine running the local server.** It's fine for your
> own testing, but a real customer's phone/computer cannot reach `http://localhost:8000` — that
> address always means "this computer" to whatever device opens it. For it to work for actual
> customers, `survey.html` needs to be reachable from their device: either your computer's local IP
> over shared Wi-Fi (e.g. `http://192.168.1.42:8000/survey.html`, for same-network testing), or real
> hosting (e.g. Netlify Drop, GitHub Pages) once ready to go beyond local testing.

---

## 5. dashboard.html (internal, no login)

Reads two published Google Sheets (as CSV) directly in the browser — no backend, no auth, per
explicit request to keep this open and simple.

### Config block
```js
const CONFIG = {
  LEADS_CSV_URL: "REPLACE_WITH_YOUR_PUBLISHED_LEADS_SHEET_CSV_URL",
  RESPONSES_CSV_URL: "REPLACE_WITH_YOUR_PUBLISHED_RESPONSES_SHEET_CSV_URL",
  SURVEY_FORM_BASE_URL: "http://localhost:8000/survey.html",
  BUSINESS_NAME: "BrightReach"
};
```

### What it shows
- Stat cards: Total Leads, Invites Sent, Responses, Positive (4–5★), Needs Follow-up.
- Leads table: Name, Email, Booking ID, Invite Status, Survey Status (with colored status pills).
- Survey Responses table: Booking ID, Rating (★ badge, green/red by score), Comment.
- QR code generator: enter a Booking ID → builds the personalized survey link → renders a scannable QR code client-side (via the `qrcodejs` library).

> ⚠️ **Publish-to-web caching:** Google's published CSV doesn't update instantly — it refreshes
> every few minutes. Immediately after a test submission, the dashboard may briefly show stale
> data even though the row already exists in the sheet.

> ⚠️ **QR codes and `localhost`:** same limitation as the survey link — a QR pointing to
> `localhost` only opens correctly on the same machine. To test on your own phone, use your
> computer's local IP address instead (same Wi-Fi network required), and set
> `SURVEY_FORM_BASE_URL` accordingly before generating the QR.

---

## 6. Scenario 1 — "Send Survey Invite"

**Trigger:** Schedule (not Watch Rows — the Leads sheet contains *existing* rows, not newly
appended ones, so Watch Rows would never fire).

| # | Module | Configuration |
|---|---|---|
| 1 | Google Sheets → **Search Rows** | Leads sheet, filtered: `Invite Status = Pending` |
| 2 | Tools → **Set multiple variables** | See timestamp formula below |
| 3 | **Filter** | `scheduledTimestamp ≤ nowTimestamp` (Numeric operator — see gotcha below) |
| 4 | Tools → **Set variable** | Build `surveyLink` |
| 5 | Gmail → **Send an Email** | Invite email with survey link |
| 6 | Twilio → **Send an SMS** | Invite SMS with survey link |
| 7 | Google Sheets → **Update a Row** | `Invite Status = Sent` |

Scenario schedule: runs every 15 minutes (clock icon, bottom-left of the scenario editor).

### Timestamp comparison formula (the tricky part)
Google Sheets stores `Send DateTime` as plain text (e.g. `02-08-2026 09:00 AM`). Comparing this
directly against `now` failed repeatedly due to two separate issues, both resolved:

**Issue A — timezone drift:** `parseDate()` defaults to UTC unless a timezone is explicitly
passed, while `now` reflects the scenario's configured timezone. This can shift a comparison by
several hours.

**Issue B — operator category:** Make's Filter defaults to a "Datetime operators" category, which
tries to re-interpret an already-numeric Unix timestamp *as if it were a date string* — this
throws an error, since a raw number like `"1785661200"` isn't a valid date on its own.

**Working formula**, combining parse + timezone + numeric conversion in one step so nothing gets
silently downgraded to plain text in between:

```
Variable: scheduledTimestamp
Formula:  formatDate(parseDate({{Send DateTime}}; "DD-MM-YYYY hh:mm A"; "Asia/Karachi"); "X")

Variable: nowTimestamp
Formula:  formatDate(now; "X")
```

Filter condition:
```
{{scheduledTimestamp}}   Numeric operators: Less than or equal to   {{nowTimestamp}}
```

(`"X"` = Unix timestamp format token — comparing two plain numbers sidesteps both the timezone
display confusion and the datetime-operator misfire entirely.)

### Survey link formula
```
http://localhost:8000/survey.html?bid={{Booking ID}}
```
(`{{Booking ID}}` mapped from the Search Rows output.)

### Twilio "To" field
```
+{{Contact Number}}
```
(Contact Number already includes country code without a `+`, e.g. `923115041955` → `+923115041955`.)

---

## 7. Scenario 2 — "Handle Survey Response"

**Trigger:** Webhooks → **Custom webhook** (not Watch Rows on a Form response sheet — the custom
survey has no Google Form behind it, so it POSTs directly to Make instead).

| # | Module | Configuration |
|---|---|---|
| 1 | Webhooks → **Custom webhook** | Generates the URL pasted into `survey.html`'s `MAKE_WEBHOOK_URL` |
| 2 | Google Sheets → **Add a Row** | Logs every response into `Survey_Responses`, before any branching |
| 3 | **Router** | Splits into two routes below |

### Route A — Positive (rating ≥ 4)
| # | Module | Configuration |
|---|---|---|
| A1 | **Filter** | `parseNumber({{rating}}) >= 4` |
| A2 | Google Sheets → **Search Rows** | Leads sheet, filtered: `Booking ID = {{bookingId}}` |
| A3 | Gmail → **Send an Email** | Thank-you + invite to book again |
| A4 | Twilio → **Send an SMS** | Short thank-you + rebooking nudge |
| A5 | Google Sheets → **Update a Row** | `Survey Status = Responded (Positive)` |

### Route B — Negative (rating ≤ 3)
| # | Module | Configuration |
|---|---|---|
| B1 | **Filter** | `parseNumber({{rating}}) <= 3` |
| B2 | Google Sheets → **Search Rows** | Leads sheet, filtered: `Booking ID = {{bookingId}}` |
| B3 | Gmail → **Send an Email** | Apologetic, says a team member will reach out |
| B4 | Twilio → **Send an SMS** | Short apology version |
| B5 | Google Sheets → **Add a Row** | Logs a ticket into `Chatbot_Tickets` (see §3.3 for exact field mapping) |
| B6 | Google Sheets → **Update a Row** | `Survey Status = Responded (Negative)` |

### Webhook payload fields available for mapping throughout
```
{{bookingId}}, {{rating}}, {{communication}}, {{useAgain}}, {{recommend}}, {{comments}}, {{submittedAt}}
```

### Ticket ID generation formula (used in B5)
```
"TKT-" + upper(substring(replace(uuid; "-"; ""); 1; 8))
```

---

## 8. Twilio setup checklist

1. Sign up at twilio.com, buy an SMS-capable number in your country.
2. Console → Account → copy **Account SID** and **Auth Token** (or generate a restricted API Key/Secret — more secure than using the main Auth Token directly).
3. In Make: search "Twilio" → add a connection → paste SID + Token.
4. Test with your own number before using real leads.
5. For volume/international sending, check Twilio's local registration requirements (e.g. US A2P 10DLC) — unregistered numbers risk being filtered as spam.

---

## 9. Running everything locally

```bash
cd path/to/survey-and-dashboard-folder
python3 -m http.server 8000
```

Then open:
- `http://localhost:8000/survey.html`
- `http://localhost:8000/dashboard.html`

Keep the terminal running while testing either page. Opening the HTML files directly via
double-click (`file://`) can silently break the CSV fetch and webhook POST in some browsers — the
local server avoids that.

---

## 10. Known limitations / next steps

- **`localhost` links only work on the machine running the server.** For real customers to open
  the survey (via email/SMS link or QR code), `survey.html` needs to be reachable from their
  device — same-Wi-Fi local IP for limited testing, or real static hosting (Netlify Drop, GitHub
  Pages, etc.) for actual production use.
- **Google Sheets "Publish to web" is read-only and not instant** — there's a refresh delay of a
  few minutes, and anyone with the CSV link can view that sheet's data. Don't publish a tab
  containing anything sensitive beyond what's already acceptable for an open, no-login dashboard.
- **Dashboard has no authentication**, per explicit choice to keep it simple — anyone with the file
  or a shared link can view it.
- **Scenario limit:** this design deliberately fits inside 2 Make scenarios. If more automation is
  needed later (e.g. a 3-day reminder for non-responders, or pulling actual Google review text back
  in via the Google Business Profile API), that would require either upgrading the scenario limit
  or consolidating further.
