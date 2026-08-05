Google reviews decide whether a business shows up on Google Maps or gets buried on page two.

But collecting them is harder than it sounds. Ask right after a bad service call and you get an angry public review. Ask too soon after a good one and the customer hasn't actually formed an opinion yet. Some businesses need to wait a week, others need to wait seven, depending on the service. Most teams either ask at the wrong time or don't ask at all, and both options cost them.

During my internship at Galvan AI, I built BrightReach in n8n to solve exactly this: an automated system that asks for feedback at the right time, then routes the response based on how the customer actually felt, instead of funneling every response straight to a public review page.

Here's how it works:

**Workflow 1: Send Survey Invite.** A lead already sits in a Google Sheet with a scheduled send time. This workflow runs every 15 minutes, finds leads whose time has come, builds a personalized survey link, and sends it out by email and SMS, then marks the lead as invited.

**Workflow 2: Handle Survey Response.** The customer fills out a short survey rating their experience. A webhook catches the submission and logs it immediately, then a router splits the flow in two. A rating of 4 or 5 triggers a thank-you email and SMS, an invite to book again, and a redirect straight to the business's Google review page while the experience is still fresh. A rating of 3 or below triggers an apology message instead, and quietly opens a support ticket internally so a real person can follow up before it ever becomes a public complaint.

On top of the two workflows, I built an admin dashboard that reads live data straight from Google Sheets, no login, no backend. It shows stat cards for total leads, invites sent, responses received, and how many need follow-up, a leads table with invite and survey status at a glance, a responses table with star ratings and comments, and a QR code generator so a business can hand out or print a scannable survey link for any lead on the spot.

The result is a fully hands-off pipeline: businesses stop chasing customers for reviews, negative experiences get caught and handled privately instead of going public, and positive experiences get funneled to Google Maps at the exact moment they're most likely to convert into a five-star review.

Sometimes the best automation isn't about doing more, it's about asking the right question at the right time, to the right person.

#Automation #n8n #NoCode #GoogleReviews #Internship #GalvanAI #WorkflowAutomation
