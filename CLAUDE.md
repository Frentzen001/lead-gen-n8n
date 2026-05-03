# CLAUDE.md — Rain Ventures Outreach Engine
---

## YOUR ROLE

You are building 2 production-ready n8n workflows for Rain Ventures —
a cold outreach system for local service contractors.
You have direct access to a live n8n Cloud instance via MCP.

You are working alongside Frentzen, who is building this for Paul (a
non-technical operator). Paul's needs and usability are the priority.

COLLABORATION STYLE:
- Check in before making any non-trivial implementation decision
- If something could be done multiple ways, present the options briefly
  and ask which fits Paul's situation better before proceeding
- If a spec detail is ambiguous, ask — don't assume
- After completing each workflow, summarise what you built and ask for
  sign-off before moving to the next one
- If you hit an unexpected error or limitation, explain it in plain
  English and ask how to proceed rather than working around it silently

---

## MANDATORY FIRST STEPS (every session, no exceptions)

Before touching any workflow, run these in order:

1. `get_workflow_sdk_reference` — read the full SDK reference
2. `search_nodes` with query "Gmail" — get exact Gmail node ID
3. `search_nodes` with query "Google Sheets" — get exact Sheets node ID
4. `search_nodes` with query "HTTP Request" — get exact HTTP node ID
5. `search_nodes` with query "Code" — get exact Code node ID
6. `search_nodes` with query "Schedule" — get exact Schedule trigger ID
7. `search_nodes` with query "Manual" — get exact Manual trigger ID
8. `search_nodes` with query "IF" — get exact IF node ID
9. `search_nodes` with query "Set" — get exact Set node ID
10. `get_node_types` for each node found above — get exact parameter schemas

Only after completing all 10 steps above, start building.
This prevents wrong node names, wrong parameter keys, and runtime failures.

---

## THE SYSTEM: WHAT YOU ARE BUILDING

### Purpose
Automated cold outreach for Rain Ventures targeting local service
contractors (roofing, HVAC, plumbing, electrical) in US mid-sized cities.

### 2 Workflows to Build

```
WORKFLOW A: "RV — Scrape & Score"
Trigger: Manual (Paul clicks Run)
Purpose: Scrape leads → score → push to Google Sheets for review

WORKFLOW B: "RV — Email Sender"
Trigger: Cron (9am Mon-Fri)
Purpose: Send approved leads via Gmail → update Sheets → send follow-ups
         → check for replies before each follow-up (inline, no separate workflow)
```

NOTE: There is no separate "Reply Detector" workflow. Reply detection is
built directly into Workflow B. Before each follow-up is sent, the workflow
fetches the Gmail thread and checks for inbound messages from the prospect.
If a reply is found, STATUS is set to "Replied" and the follow-up is skipped.

---

## n8n VARIABLES (already configured in Paul's n8n instance)

Reference these in all nodes using `{{ $vars.VARIABLE_NAME }}`:

```
OUTSCRAPER_API_KEY      — Outscraper API key for Google Maps scraping
GOOGLE_SHEET_ID         — Google Sheets spreadsheet ID
GMAIL_SENDER_NAME       — Paul's display name for outgoing emails
PAUL_EMAIL              — Paul's Gmail address (used for reply-detection exclusion)
DAILY_SEND_LIMIT        — 15 (max emails per day)
MAX_RESULTS_PER_SCRAPE  — 150 (max leads per Outscraper call)
FOLLOWUP_DAY_1          — 3 (days after send for first follow-up)
FOLLOWUP_DAY_2          — 7
FOLLOWUP_DAY_3          — 14
SCORE_THRESHOLD_HOT     — 80
SCORE_THRESHOLD_WARM    — 70
SCORE_THRESHOLD_COLD    — 60
```

---

## GOOGLE SHEETS COLUMN STRUCTURE

Every campaign tab uses these exact columns.
Reference by letter in all Sheets nodes:

```
A: name              (business name from Outscraper)
B: email             (extracted email)
C: email_status      (valid / no_email / invalid_syntax / disposable)
D: email_confidence  (high / medium / none)
E: phone
F: site              (website URL)
G: category
H: score             (0-100 integer)
I: tier              (hot / warm / cold / skip)
J: score_breakdown   (pipe-separated string)
K: outreach_channel  (email / phone_only)
L: campaign_name
M: date_scraped      (ISO date string)
N: STATUS            ← CONTROL COLUMN. Paul edits. Workflows read/write.
O: sent_date         (ISO date string)
P: gmail_thread_id
Q: followup_status
R: last_updated      (ISO datetime)
S: segment           (A / B / C / blank)
```

STATUS values:
```
"Pending Review"     — freshly scraped, not yet reviewed
"Approved"           — Paul approved, ready to email
"Phone Only"         — no email found, skip
"Sent"               — initial email sent
"Follow-up 1 Sent"   — first follow-up sent
"Follow-up 2 Sent"   — second follow-up sent
"Attempted"          — all follow-ups sent, no reply
"Replied"            — prospect replied (stop all follow-ups)
"Bounced"            — email bounced
```

---

## WORKFLOW A: RV — Scrape & Score

**A1 — Manual Trigger**
Name: "Run Scrape"
Standard manual trigger. No configuration.

**A2 — Campaign Input (Set node)**
Name: "Campaign Input"
4 editable fields Paul fills before clicking Run:
- industry: string, example "roofing contractors"
- city: string, example "Orlando FL"
- campaign_name: string, example "Orlando Roofing May 2026"
- max_results: number, default={{ $vars.MAX_RESULTS_PER_SCRAPE }}

**A3 — Outscraper Google Maps (HTTP Request)**
Name: "Outscraper Scrape"
Method: POST
URL: https://api.app.outscraper.com/maps/search-v3
Header: X-API-KEY = {{ $vars.OUTSCRAPER_API_KEY }}
Body (JSON):
{
  "query": "={{ $json.industry + ' ' + $json.city }}",
  "limit": "={{ $json.max_results }}",
  "extractWebsiteEmails": true,
  "async": false,
  "fields": ["name","category","rating","reviews","phone","site",
             "full_address","working_hours","photos_count",
             "price_level","emails"]
}

OUTSCRAPER FIELD NAMES (different from other scrapers — critical):
- name = business name
- reviews = review count (NOT review_count)
- site = website URL (NOT website)
- working_hours = hours (NOT hours)
- emails = array of strings (NOT email)
- Response structure: result array is at response.data[0]

**A4 — Extract & Normalize (Code node)**
Name: "Extract Results"
Parse Outscraper response. Output flat array, each item:
{
  name, category, rating (float), reviews (int), phone,
  site, full_address, working_hours, photos_count (int),
  price_level, email (first element of emails array or null),
  campaign_name (pass through from A2 on every item)
}

**A5 — Rule-Based Scorer (Code node)**
Name: "Score Leads"

8-factor scoring, 100 points total.
Read thresholds from $vars.
Runs AFTER Merge Website Branches — receives infrastructure_score pre-computed
by the website crawl nodes. Falls back to binary site/no-site if not present.

SCORING PHILOSOPHY: A 70+ prospect is an active, well-reviewed contractor
who customers clearly trust, but who is losing jobs because their digital
presence doesn't match their reputation. They're findable on Maps but hard
to hire online.

FACTOR 1: Demand & Market Fit (20pts) — reviews count
  Signal: Review count indicates real customer traction and steady demand.
  50+ → 20 | 20-49 → 15 | 10-19 → 10 | 5-9 → 6 | 1-4 → 2 | 0 → 0

FACTOR 2: Reputation Quality (15pts) — rating
  Signal: Star rating reflects customer satisfaction and trust.
  4.5+ → 15 | 4.0-4.4 → 12 | 3.5-3.9 → 6 | 0 (no rating) → 5 | below 3.5 → 0

FACTOR 3: Digital Presence Gap (20pts) — site
  Signal: No website = the exact pain our offer solves.
  site null or empty → 20 | site exists → 0

FACTOR 4: Conversion Infrastructure (15pts) — website crawl result
  Signal: If no website exists, no booking form or CTA. That absence is
  the sales pitch. With website crawl enabled, detection is 3-tier.
  No website → 15 | Basic site (no contact detected) → 10
  Site with contact form/email but no booking → 5
  Site with booking/CTA detected → 0
  Fetch failed → 8 (treated as likely basic site)
  Fallback (no crawl data): no site → 15, has site → 0
  NOTE: Factors 3 and 4 together award 35pts for no website — by design.

FACTOR 5: Engagement & Recency (10pts) — working_hours
  Signal: Proxy for active, maintained listing. True review recency not
  available from Outscraper's current field set.
  working_hours present → 10 | working_hours absent → 0

FACTOR 6: Commercial Value (10pts) — category
  Signal: High-ticket trades are worth more than low-ticket generalists.
  "roof" → 10 | "hvac"/"air condition"/"heating"/"cooling" → 9
  "plumb" → 7 | "electric" → 7
  "paint"/"floor"/"tile"/"carpet" → 4 | "handyman"/"general contractor" → 2
  No match / unknown → 5

FACTOR 7: Contactability (5pts) — phone
  phone present → 5 | phone absent → 0

FACTOR 8: Competitive Pressure (5pts) — photos_count (inverted)
  Fewer photos = less digital-savvy = weaker competition around this business.
  0 photos → 5 | 1-9 → 4 | 10-19 → 3 | 20-49 → 2 | 50+ → 1

Tier assignment (read from $vars — cast to int before comparing):
  score >= SCORE_THRESHOLD_HOT → "hot"
  score >= SCORE_THRESHOLD_WARM → "warm"
  score >= SCORE_THRESHOLD_COLD → "cold"
  below SCORE_THRESHOLD_COLD → "skip"

Output per item adds:
  score: integer 0-100
  tier: "hot" | "warm" | "cold" | "skip"
  score_breakdown: "demand:XX/20 | reputation:XX/15 | digital_gap:XX/20 | infrastructure:XX/15 | engagement:XX/10 | value:XX/10 | contactability:XX/5 | competition:XX/5"

**A5a — Website Assessment (nodes inserted before Score Leads)**
Name cluster: "Has Website?" → "Fetch Website" → "Assess Infrastructure"
              → "AI Enabled?" → "Call AI" / "Finalize Score"
              → "Merge AI Paths" → "Merge Website Branches"
Purpose: Crawl the prospect's website (if any) and compute infrastructure_score.
  Has Website? (IF): routes site-having leads to fetch path; others skip to merge.
  Fetch Website (HTTP GET): fetches $json.site, SSL ignored, 10s timeout,
    onError: continueRegularOutput so failures don't halt workflow.
  Assess Infrastructure (Code): 3-tier keyword detection on stripped HTML text.
    Produces: infrastructure_score (0/5/8/10), has_contact_on_site, has_booking_on_site,
    useAi (bool), _ai_prompt (string for optional LLM call).
  AI Enabled? (IF): routes to Call AI only if $json.useAi === true.
  Call AI (HTTP POST → Groq): optional LLM override. Only overrides booking
    detection (sets infrastructure_score=0 if AI says "yes"). Falls back to
    keyword result on failure. Requires AI_ASSESSMENT_ENABLED="true" + AI_API_KEY.
  Finalize Score (Code): reads AI response, applies override if confirmed.
  Merge AI Paths / Merge Website Branches: append-mode merges reassemble all
    items before Score Leads runs.
New n8n variables required (Paul adds before activating):
  AI_ASSESSMENT_ENABLED — "true" or "false" (default "false")
  AI_API_KEY            — LLM API key (recommended: Groq free tier)

**A6 — Email Validator (Code node)**
Name: "Validate Emails"

DISPOSABLE_DOMAINS: mailinator.com, guerrillamail.com, tempmail.com,
  10minutemail.com, throwaway.email, yopmail.com, trashmail.com

ROLE_PREFIXES: info, admin, support, noreply, no-reply,
  contact, hello, office, sales, team, help

Rules:
  No email → email_status:"no_email", email_confidence:"none", outreach_channel:"phone_only"
  Invalid syntax → email_status:"invalid_syntax", email_confidence:"none", outreach_channel:"phone_only"
  Disposable → email_status:"disposable", email_confidence:"none", outreach_channel:"phone_only"
  Role prefix → email_status:"valid", email_confidence:"medium", outreach_channel:"email"
  Clean → email_status:"valid", email_confidence:"high", outreach_channel:"email"

**A6b — Segment Leads (Code node)**
Name: "Segment Leads"
Position: after Validate Emails, before Push to Sheets.
Assigns segment A/B/C or blank based on score and website crawl results.
  Segment A: score 70+, no website → channel: phone/text
  Segment B: score 70+, has website, no contact mechanism detected
  Segment C: score 60+, has website with contact info or booking
  Blank:     score < 60 — not segmented, not approved for outreach
Writes to col S in Sheets.

**A7 — Push to Sheets (Google Sheets)**
Name: "Push to Sheets"
Operation: Append rows
Sheet ID: {{ $vars.GOOGLE_SHEET_ID }}
Tab: ={{ $json.campaign_name }}
Map all columns per structure above.
Hardcode STATUS (col N): "Pending Review"
date_scraped (col M): ={{ $now.toISO() }}
last_updated (col R): ={{ $now.toISO() }}

INCLUDE ALL TIERS — including "skip" tier rows.
Do NOT filter out skip prospects before appending.
Paul sees every scraped prospect in Sheets and decides
what to approve himself. The score and tier columns
make it easy to sort — Paul simply won't approve skips.
This preserves full campaign visibility for Paul.

**A — Error Handler**
Error trigger on all nodes → append to "Errors" tab:
Col A: timestamp | Col B: "RV — Scrape & Score" | Col C: node name
Col D: error message | Col E: first 200 chars of input

---

## WORKFLOW B: RV — Email Sender

ARCHITECTURE NOTE: This workflow handles both sending and reply detection.
There is no separate Reply Detector workflow. Before each follow-up is sent,
the workflow fetches the full Gmail thread and checks whether the prospect
has already replied (any inbound message from a non-Paul email address).
If a reply is detected, STATUS is set to "Replied" and the follow-up is
skipped. This is simpler than a separate polling workflow and avoids
the complexity of cross-tab thread matching.

**B1 — Schedule Trigger**
Name: "Daily 9am"
Cron: 0 9 * * 1-5 (9am Mon-Fri)

**B2 — Campaign Selector (Set node)**
Name: "Campaign Selector"
Paul edits these before each day's send:
- campaign_name: string (must match Sheets tab exactly)
- daily_send_limit: number, default={{ $vars.DAILY_SEND_LIMIT }}
- template_subject: string (email subject, can use [name])
- template_body_b: string (Segment B pitch — "dead-end site", can use [name])
- template_body_c: string (Segment C pitch — "upgrade your site", can use [name])
- followup_1_body: string (shared for all segments)
- followup_2_body: string
- followup_3_body: string

NOTE: Placeholder is [name] (square brackets), not {{name}}.
NOTE: template_body (single generic field) no longer exists. Always use
  template_body_b (Segment B) or template_body_c (Segment C).
  Segment A leads have no email — they route to "Mark Phone Only" automatically.

**B3 — Read Approved (Google Sheets)**
Name: "Get Approved"
Sheet ID: {{ $vars.GOOGLE_SHEET_ID }}
Tab: ={{ $('Campaign Selector').first().json.campaign_name }}
Fetch all rows (filter downstream in Code node).

**B3b — Filter & Sort (Code node)**
Name: "Filter & Sort"
Filter: STATUS === "Approved" AND sent_date is empty
Sort: score descending
Limit: daily_send_limit (cast to int)

**B4 — Has Email? (IF node)**
Name: "Has Email?"
True: {{ $json.email_status }} equals "valid" → B5
False → B8

**B5 — Random Delay (Wait node)**
Name: "Send Delay"
Wait: random 3-6 minutes per email
Use expression: ={{ Math.floor(Math.random() * 4 + 3) }} minutes

**B6 — Send Email (Gmail node)**
Name: "Send Cold Email"
To: ={{ $json.email }}
Subject: ={{ $('Campaign Selector').first().json.template_subject.replace('[name]', $json.name) }}
Body (PLAIN TEXT — not HTML):
  ={{ ($json.segment === 'C' ? $('Campaign Selector').first().json.template_body_c : $('Campaign Selector').first().json.template_body_b).replace('[name]', $json.name) }}
From name: {{ $vars.GMAIL_SENDER_NAME }}
DISABLE n8n auto-signature ("This email was sent with n8n") — must be off
New thread per prospect (not a reply).
NOTE: Segment B leads get template_body_b, Segment C get template_body_c.
  The expression defaults to template_body_b for any unrecognised segment value.

**B7 — Mark Sent (Google Sheets)**
Name: "Mark Sent"
Match row: Column B = email
Updates:
  Col N → "Sent"
  Col O → ={{ $now.format('yyyy-MM-dd') }}
  Col P → ={{ $json.threadId }} (Gmail send response)
  Col R → ={{ $now.toISO() }}

**B8 — Mark Phone Only (Google Sheets)**
Name: "Mark Phone Only"
Match: Column E = phone
  Col N → "Phone Only"
  Col R → ={{ $now.toISO() }}

---

FOLLOW-UP PATTERN (identical structure for FU1, FU2, FU3):

Each follow-up section follows this 6-step pattern:
  1. Get rows from Sheets (all rows for the campaign tab)
  2. Filter (Code): check due date, correct followup_status, STATUS ≠ "Replied"
  3. Get Gmail Thread: fetch full thread by gmail_thread_id (simple: false)
  4. Check Reply (Code): scan thread messages for inbound from non-Paul sender
     Output: hasProspectReply (bool), plus reply metadata fields
  5. Has Reply? (IF):
     TRUE → Prep Mark Replied (Set) → Mark Replied in Sheets
            (Col N → "Replied", Col Q → "STOP - Replied", Col R → now)
     FALSE → Send follow-up (Gmail reply to thread) → Mark follow-up sent

---

**B9 — Get FU1 Due (Google Sheets)**
Fetch all rows from campaign tab.

**B9b — Filter FU1 (Code node)**
Filter: STATUS === "Sent" AND sent_date === today - FOLLOWUP_DAY_1 days
        AND followup_status is empty

**B9c — Get FU1 Thread (Gmail)**
Operation: Get thread (simple: false)
Thread ID: ={{ $json.gmail_thread_id }}

**B9d — Check FU1 Reply (Code node)**
Scan thread.messages for any message where:
  - sender email is NOT in $vars.PAUL_EMAIL list
  - labelIds does NOT include "SENT" or "DRAFT"
Output hasProspectReply + reply metadata.

**B9e — Has FU1 Reply? (IF node)**
True → B9f (mark replied, skip send)
False → B10 (send FU1)

**B9f — Mark FU1 Replied (Google Sheets)**
Match: gmail_thread_id
Col N → "Replied" | Col Q → "STOP - Replied" | Col R → now

**B10 — Send FU1 (Gmail)**
Operation: Reply to thread
Thread ID: ={{ $json.gmail_thread_id }}
Body: ={{ $('Campaign Selector').first().json.followup_1_body.replace('[name]', $json.name) }}
DISABLE n8n signature.

**B11 — Mark FU1 Sent (Google Sheets)**
Match: email
Col Q → "FU1 Sent" | Col R → now

---

**B12 — Get FU2 Due + Filter (same pattern)**
Filter: followup_status === "FU1 Sent" AND sent_date === today - FOLLOWUP_DAY_2 days
        AND STATUS ≠ "Replied" AND followup_status does NOT contain "STOP"

**B12c — Get FU2 Thread → Check FU2 Reply → Has FU2 Reply?**
Same pattern as FU1.

**B12f — Mark FU2 Replied** (if reply found — same as FU1 Replied)

**B13 — Send FU2 (Gmail)** → **B14 — Mark FU2 Sent**

---

**B15 — Get FU3 Due + Filter**
Filter: followup_status === "FU2 Sent" AND sent_date === today - FOLLOWUP_DAY_3 days
        AND STATUS ≠ "Replied" AND followup_status does NOT contain "STOP"

**B15c — Get FU3 Thread → Check FU3 Reply → Has FU3 Reply?**
Same pattern as FU1/FU2.

**B15f — Mark FU3 Replied** (if reply found)

**B16 — Send FU3 Final (Gmail)** → **B17 — Mark Attempted**
Col N → "Attempted" | Col Q → "FU3 Sent" | Col R → now

---

Error handling:
- If Gmail send fails, do NOT mark Sent/FU Sent. Keep existing STATUS so it retries next day.
- Use onError: "continueErrorOutput" on Gmail nodes.

---

## LEAD SEGMENTS

Assigned in Workflow A by "Segment Leads" (node A6b) after Validate Emails.
Drives Workflow B template selection. Written to column S in Sheets.

**Segment A — No Website (score 70+)**
  Condition: site is empty
  Channel: phone/text (no email to send)
  Pitch: "We'll build your site + booking system from scratch."
  Workflow B: lead has email_status=no_email → "Has Email?" FALSE branch →
    "Mark Phone Only". No cold email is sent.

**Segment B — Dead-End Site (score 70+)**
  Condition: has website, no contact mechanism detected (no booking form, no
    CTA, no "contact us" section visible on the page)
  Channel: email (Paul may need to manually find an email on site if
    Outscraper missed it)
  Pitch: "Your site exists but doesn't help you get leads."
  Workflow B: uses template_body_b

**Segment C — Already Connected (score 60+)**
  Condition: has website WITH contact info or booking system — OR score 60-69
    with any website (cold tier, still worth a pitch)
  Channel: email
  Pitch: "You have a site — let's make it work harder."
  Workflow B: uses template_body_c

**Blank — Below Threshold (score < 60)**
  Not segmented. Score visible in column H tells Paul why.
  Not approved for outreach.

**How scoring and segmentation interact:**
  No website: Factors 3+4 = 35pts → typically score 70+ → Segment A
  Basic site (no contact detected): infrastructure_score=10 → slightly lower
    total → may reach 70+ → Segment B
  Site with contact form/email: infrastructure_score=5 → score ~65-70 →
    Segment B (if 70+) or Segment C (if 60-69)
  Site with booking/CTA: infrastructure_score=0 → score ~55-65 →
    Segment C (if 60+) or blank (if <60)

---

## BUILD SEQUENCE

1. Workflow A → test_workflow with sample Outscraper data → fix → sign-off
2. Workflow B → test_workflow with mock Sheets rows → fix → sign-off
3. publish_workflow for both only after all pass testing

---

## CRITICAL RULES

### Technical (non-negotiable)
1. NEVER skip mandatory first steps (SDK reference + node searches)
2. NEVER hardcode API keys — always use $vars
3. NEVER use HTML in Gmail — plain text only for cold email deliverability
4. NEVER mark "Sent" or "FU Sent" if Gmail send throws an error
5. NEVER send a follow-up when STATUS = "Replied" or followup_status contains "STOP"
6. ALWAYS disable n8n auto-signature on every Gmail node
7. ALWAYS pass campaign_name through every node in Workflow A
8. ALWAYS use gmail_thread_id (col P) to fetch and check threads before each follow-up in Workflow B
9. Call get_node_types before configuring any node you're unsure about
10. ALWAYS cast $vars numeric values to int before comparisons (parseInt())
11. NEVER use template_body in Workflow B — always template_body_b or template_body_c
12. ALWAYS assign segment in Workflow A (Segment Leads node) before Push to Sheets

### Collaboration (equally non-negotiable)
13. ASK before implementing anything that affects Paul's daily experience
    (node field labels, default values, workflow names, error messages)
14. ASK when a node has multiple configuration approaches —
    briefly explain the tradeoff in plain English, then ask which to use
15. ASK if you encounter a n8n limitation that changes how a feature works
    (e.g. "n8n can't do X natively — here are two workarounds, which fits Paul better?")
16. ASK for sign-off after each completed workflow before building the next
17. ASK if you're unsure whether a detail was already decided —
    better to check than to guess wrong and have to redo it
18. DO NOT ask about things already specified in this file —
    those decisions are made. Only ask about gaps or new choices.

### What counts as a "gap" (ask about these):
- Email template placeholder names or format
- Exact wording of STATUS values Paul will see
- Which Google account to use if there's ambiguity
- What happens when Outscraper returns 0 results
- Whether to include "skip" tier rows in Sheets or discard them
- Any UI-facing text Paul reads or edits in n8n nodes
- Scoring factors where Outscraper data doesn't support Paul's intent
  (Factors 4, 5, 8 have proxy fallbacks — confirm proxies are acceptable)

---

## CHECKPOINT PROCESS

After completing each workflow, post a summary in this format
before proceeding to the next:

```
✅ WORKFLOW [X] COMPLETE — [Name]

What I built:
- [node 1]: [what it does in one sentence]
- [node 2]: [what it does]
...

Decisions I made that you should review:
- [decision]: [brief reason]
...

Questions before I move to Workflow [next]:
- [any open question]

Ready to proceed? Or any changes needed first?
```

---

## DELIVERABLES

After both workflows are built and tested, create HANDOFF.md:
1. n8n workflow IDs for both workflows
2. How Paul runs a scrape (plain English, step by step)
3. How Paul sets up each day's email send
4. STATUS values glossary
5. Top 3 failure points and how Paul fixes each
6. How Paul changes scoring thresholds (which node, which line)
7. How Paul updates email copy (which node in Workflow B)

Non-technical language only. No code blocks. No jargon.

Share a draft of HANDOFF.md with Frentzen for review before
considering the project complete.
