# BrightReach Feedback — Local Setup

Two files, no build tools, no hosting required:

- **survey.html** — the customer-facing survey. Auto-redirects to your Google review page for 4–5★ ratings; shows an apology message for 1–3★ (no redirect).
- **dashboard.html** — your internal view of leads + survey responses, plus a QR code generator.

## 1. Run it locally

Don't just double-click the HTML files (opening via `file://` can silently break the CSV fetch and webhook calls in some browsers). Instead, serve them with a tiny local server:

```bash
cd path/to/this/folder
python3 -m http.server 8000
```

Then open:
- `http://localhost:8000/survey.html`
- `http://localhost:8000/dashboard.html`

Keep this terminal window open while you're using either page.

## 2. Configure survey.html

Open the file, find the `CONFIG` block near the top, and fill in:

```js
const CONFIG = {
  MAKE_WEBHOOK_URL: "...",     // Your Make.com Custom Webhook URL
  GOOGLE_REVIEW_URL: "...",    // Your Google Business review link
  BUSINESS_NAME: "BrightReach"
};
```

**Getting the webhook URL:** in Make, create (or reuse) Scenario 2, set its trigger to **Webhooks → Custom webhook**, click "Add," and copy the URL it gives you. Downstream in that scenario, the payload arriving looks like:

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
Map these fields directly — e.g. `{{1.bookingId}}`, `{{1.rating}}` — into your Google Sheets "Add a Row" module to log responses, and into your routing Filter (`rating >= 4` vs `<= 3`).

## 3. Configure dashboard.html

Open the file, find its `CONFIG` block, and fill in:

```js
const CONFIG = {
  LEADS_CSV_URL: "...",
  RESPONSES_CSV_URL: "...",
  SURVEY_FORM_BASE_URL: "http://localhost:8000/survey.html",
  BUSINESS_NAME: "BrightReach"
};
```

**Getting a CSV URL** for each sheet tab (Leads, and wherever Make logs survey responses):
1. Open the sheet in Google Sheets.
2. File → Share → **Publish to web**.
3. Under "Link," select the correct tab, and choose **CSV** as the format.
4. Click Publish, copy the URL.

This makes that tab readable by anyone with the link (read-only) — fine for an internal dashboard, but don't publish a tab containing anything you wouldn't want possibly discoverable if the link leaked.

## 4. QR codes for real-world use

Scanning a QR code needs a URL a phone can actually reach — `localhost` only works on the same machine. To test on your own phone:
1. Make sure your phone is on the same Wi-Fi network as your computer.
2. Find your computer's local IP (e.g. `192.168.1.42`) — `ipconfig` (Windows) or `ifconfig`/`ip a` (Mac/Linux).
3. Set `SURVEY_FORM_BASE_URL` in dashboard.html to `http://192.168.1.42:8000/survey.html` instead of `localhost`.
4. Generate the QR — it'll now open correctly from a phone on the same network.

For QR codes customers can scan from anywhere (not just your Wi-Fi), the survey page needs real hosting — free static hosts like Netlify Drop or GitHub Pages work fine for a plain HTML file like this whenever you're ready for that step.

## Notes

- Booking ID is passed via URL: `survey.html?bid=BK-XXXXXXX`. Scenario 1 (the invite sender) should build this link the same way it did for Google Forms — just swap the old `entry.XXXXXXX=` Google Forms URL for this one.
- The dashboard is read-only and has no login, per your request — anyone with the file/URL can view it.
- If the QR code doesn't render, double check your internet connection can reach `cdnjs.cloudflare.com` (both libraries load from there).