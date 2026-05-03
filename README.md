# RainVenture Lead Generation System — Complete Guide

**What this system does:** Automatically finds local contractors on Google Maps, scores them as potential clients, and sends cold emails on your behalf — including follow-ups — stopping the moment someone replies.

**Who this guide is for:** Paul (and anyone running the system). No technical knowledge required.

---

## How to Use This Guide

This guide has two parts:

- **Setting up for the first time?** Start at [Part 2 — One-Time Setup](#part-2--one-time-setup-do-this-once) and read through to the end.
- **Already set up and want to generate leads?** Jump to [Part 3 — Running the System](#part-3--running-the-system).
- **Something went wrong?** Jump to [Part 4 — Troubleshooting](#part-4--troubleshooting).

---

## Table of Contents

**Part 1 — How the System Works**
1. [The Big Picture](#1-the-big-picture)
2. [How Leads Are Scored (0–100)](#2-how-leads-are-scored-0100)
3. [Lead Segments A, B, and C](#3-lead-segments-a-b-and-c)
4. [The STATUS Column — Your Control Panel](#4-the-status-column--your-control-panel)
5. [The Follow-Up Sequence](#5-the-follow-up-sequence)

**Part 2 — One-Time Setup**
6. [What You Need Before Starting](#6-what-you-need-before-starting)
7. [Getting Your Outscraper API Key](#7-getting-your-outscraper-api-key)
8. [Creating Your Google Sheet](#8-creating-your-google-sheet)
9. [Connecting Gmail and Google Sheets to n8n](#9-connecting-gmail-and-google-sheets-to-n8n)
10. [Setting the 13 System Variables in n8n](#10-setting-the-13-system-variables-in-n8n)
11. [Activating Both Workflows](#11-activating-both-workflows)

**Part 3 — Running the System**
12. [Running Workflow A: Scraping New Leads](#12-running-workflow-a-scraping-new-leads)
13. [What You Will See in Your Google Sheet](#13-what-you-will-see-in-your-google-sheet)
14. [Reviewing Leads and Approving](#14-reviewing-leads-and-approving)
15. [Setting Up Your Email Campaign](#15-setting-up-your-email-campaign)
16. [The Email System Runs Itself](#16-the-email-system-runs-itself)

**Part 4 — Troubleshooting**
17. [Common Problems and Fixes](#17-common-problems-and-fixes)
18. [Email Deliverability Tips](#18-email-deliverability-tips)

**Part 5 — Reference**
19. [Quick-Reference Cards](#19-quick-reference-cards)
20. [Glossary](#20-glossary)

---

# Part 1 — How the System Works

## 1. The Big Picture

The system is made of two automated workflows that run inside a tool called n8n. Think of n8n as a behind-the-scenes robot that follows a set of rules you define once.

**Here is what the system does from start to finish:**

```
You click Run
    ↓
The system searches Google Maps for contractors in your chosen city
    ↓
It visits each contractor's website and grades them (0–100)
    ↓
All results appear in your Google Sheet, sorted best-to-worst
    ↓
You review the list and mark good ones as "Approved"
    ↓
The next morning at 9am, the system automatically emails each approved lead
    ↓
If no reply after 3 days → sends follow-up 1
If no reply after 7 days → sends follow-up 2
If no reply after 14 days → sends follow-up 3
    ↓
If the prospect replies at any point → system stops all emails, you respond personally
```

**Two workflows power this:**

- **Workflow A — "RV — Scrape & Score"**: You run this manually whenever you want new leads. You choose the city and industry, click Run, and walk away. Takes 10–30 minutes. Results appear in a new tab in your Google Sheet.

- **Workflow B — "RV — Email Sender"**: You never need to click Run for this one. It starts automatically at 9am every weekday. It reads your Google Sheet, sends emails to everyone you approved, and manages all follow-ups.

> **Important:** Emails are sent from your own Gmail account. This means replies land directly in your Gmail inbox, and leads see your real email address — not a no-reply address. This is intentional for trust and deliverability.

---

## 2. How Leads Are Scored (0–100)

When the system scrapes 150 leads, you do not want to read every row manually. The score tells you which ones are worth your time.

**The score answers one question:** "How likely is this contractor to need Rain Ventures' services, and how easy will it be to reach them?"

A score of 100 means: this contractor has strong reviews, no website, and works in a high-value trade like roofing. They are losing jobs because customers cannot find or book them online — and that is exactly what Rain Ventures sells.

### The 8 Scoring Factors

| Factor | Max Points | What It Measures | Why It Matters |
|--------|-----------|-----------------|----------------|
| Customer Demand | 20 | Number of Google reviews | High reviews = real business. 50+ reviews means they have steady work. |
| Reputation | 15 | Star rating | 4.5 stars+ means customers trust them. Your outreach will land better. |
| No Website | 20 | Whether they have a website | No website = the exact problem Rain Ventures solves. Highest priority. |
| Website Quality | 15 | Whether their site has a booking or contact form | A site with no way to book is almost as good as no site at all. |
| Active Listing | 10 | Whether business hours are listed on Google Maps | Proxy for an active, well-maintained listing. |
| Trade Category | 10 | What kind of contractor they are | Roofers score highest (most expensive jobs). HVAC second. Handymen lowest. |
| Phone Number | 5 | Whether a phone number is listed | Even if you can't email them, a phone means you can reach out another way. |
| Photo Count (inverted) | 5 | Fewer Google Maps photos = better score | Contractors who haven't invested in their Google profile are less digitally savvy — they need more help. |

### Score Tiers

| Score | Tier | What It Means | What You Should Do |
|-------|------|---------------|-------------------|
| 80–100 | **HOT** | Strong fit, high urgency | Review and approve |
| 70–79 | **WARM** | Good prospect | Review before approving |
| 60–69 | **COLD** | Lower priority | Approve if you have capacity |
| Below 60 | **SKIP** | Poor fit or hard to reach | Ignore these rows |

> **Note:** The score thresholds are not permanent. Once you are comfortable with the system, you can adjust what counts as HOT, WARM, or COLD in your settings. See [Section 19](#19-quick-reference-cards).

---

## 3. Lead Segments A, B, and C

Every lead that scores 60 or above is assigned a segment: A, B, or C. The segment controls which email template gets sent — you do not need to choose manually, the system does it for you.

### Segment A — No Website (Score 70+)
This contractor has no website at all. They are running entirely on word-of-mouth and Google Maps.

- **Why they are valuable:** The gap between where they are (no online presence) and where Rain Ventures can take them is the largest possible. They have the most to gain.
- **What happens:** These leads do not receive a cold email. Instead, the system marks them as "Phone Only" in your Sheet. You can reach out by phone or text using the number in column E.

### Segment B — Dead-End Website (Score 70+)
This contractor has a website, but it has no contact form, no booking button, and no way for a visitor to take action.

- **Why they are valuable:** Their website exists but does not work for them. They may not even know it. This is Rain Ventures' clearest sales pitch.
- **What happens:** The system sends them your Segment B email template — the "dead-end site" pitch.

### Segment C — Website With Contact Info (Score 60+)
This contractor has a working website with a contact form or booking system.

- **Why they are still worth reaching:** They have invested in a website but may not be maximising it. Rain Ventures can help them convert more visitors into paying customers.
- **What happens:** The system sends them your Segment C email template — the "upgrade your site" pitch.

### Blank — Below Threshold (Score Below 60)
Not assigned a segment. Not worth outreaching at this stage. The score in your Sheet will show why.

---

## 4. The STATUS Column — Your Control Panel

The STATUS column (column N in your Google Sheet) is the only column you need to edit. By changing the value in this column, you tell the system what to do with each lead.

**You only ever change two values:**
- Change "Pending Review" → **Approved** (if you want to email this lead)
- Change "Pending Review" → **Skip** (if you do not want to contact them)

The system writes every other STATUS value automatically.

### Full STATUS Reference

| STATUS | Who Sets It | What It Means | What Happens Next |
|--------|------------|---------------|-------------------|
| Pending Review | System (automatic) | Freshly scraped, not yet reviewed by you | Nothing — waiting for you |
| Approved | **You** | You want to email this lead | System emails them next morning at 9am |
| Phone Only | System (automatic) | No email found — Segment A lead | Nothing — you call/text manually using column E |
| Sent | System (automatic) | Initial email has been sent | System schedules follow-ups |
| Follow-up 1 Sent | System (automatic) | First follow-up has been sent | System schedules follow-up 2 |
| Follow-up 2 Sent | System (automatic) | Second follow-up has been sent | System schedules follow-up 3 |
| Attempted | System (automatic) | All 3 follow-ups sent, no reply received | No more emails ever |
| Replied | System (automatic) | Prospect replied to any email | System stops all further emails immediately |
| Bounced | System (automatic) | Email address was invalid — email did not deliver | No more emails to this address |
| Skip | **You** (optional) | You do not want to contact this lead | System ignores this row permanently |

> **Tip:** You never need to type STATUS values exactly — the most important ones are just "Approved" and "Skip", which you type yourself. All others are written by the system.

---

## 5. The Follow-Up Sequence

Once a lead is approved and the initial email is sent, the system handles everything automatically.

```
Day 0 (9am) ——— Initial cold email sent
                        |
                        | No reply?
                        ↓
Day 3 (9am) ——— Follow-up 1 sent
                        |
                        | No reply?
                        ↓
Day 7 (9am) ——— Follow-up 2 sent
                        |
                        | No reply?
                        ↓
Day 14 (9am) —— Follow-up 3 sent → Sequence complete, no more emails
                        |
        If replied at ANY point → System stops all future emails immediately
```

**How reply detection works:** Before sending each follow-up, the system checks the email thread in your Gmail account. If it finds a message from the prospect (not from you), it marks the lead as "Replied" and skips the follow-up. You do not need to do anything — just reply to them personally from your Gmail inbox.

> **Note:** The days above are counted from when the initial email was sent. If the initial email goes out on a Monday, follow-up 1 goes out on Thursday, follow-up 2 the following Monday, and follow-up 3 the Monday after that.

---

# Part 2 — One-Time Setup (Do This Once)

**Estimated time:** 45–60 minutes the first time. You will not need to repeat this unless you change your Google account or create a new spreadsheet.

---

## 6. What You Need Before Starting

Before you touch anything in n8n, make sure you have these three things ready:

- [ ] **A Google account** — the Gmail address you want to send cold emails from (and the Google Sheets account to store your leads). These can be the same account.
- [ ] **An Outscraper account with an API key** — this is the paid service that searches Google Maps. See Section 7 below.
- [ ] **Access to your n8n Cloud instance** — your developer (Frentzen) will give you the login URL and credentials.

---

## 7. Getting Your Outscraper API Key

Outscraper is the service that searches Google Maps on your behalf. It costs a small amount per search (roughly $0.15–$0.30 for 150 leads).

**Steps to get your API key:**

1. Go to **outscraper.com** in your browser.
2. Click **Sign Up** in the top right corner.
3. Create an account with your email address and confirm it via the email they send you.
4. Log into your Outscraper dashboard.
5. Click your **profile icon** in the top right corner of the dashboard.
6. Select **Profile** from the dropdown menu.
7. Scroll down to the **API Token** section.
8. Click **Generate API token** (or **Copy** if one already exists).
9. Copy the long string of letters and numbers — this is your API key.
10. Paste it somewhere safe — your Notes app or a password manager. You will need it in Section 10.

> **Important about billing:** Outscraper requires a payment method to be added before searches will run. Go to **Billing** in your dashboard and add a credit card. You are only charged for actual searches you run.

> **How to check your balance:** Log into outscraper.com → click your profile icon → **Billing**. You can top up your balance there anytime.

---

## 8. Creating Your Google Sheet

The Google Sheet is where all your leads are stored and where you review and approve them. You need to create it once — the system will create all the columns automatically when you run your first campaign.

**Steps:**

1. Go to **sheets.google.com** and log in with the Google account you want to use.
2. Click the **+** button (bottom right or top left depending on view) to create a new blank spreadsheet.
3. Name it: **Rain Ventures Leads** (click on "Untitled spreadsheet" at the top left to rename).
4. Look at the URL in your browser's address bar. It will look like this:
   ```
   https://docs.google.com/spreadsheets/d/1ABC123DEF456GHI789/edit
   ```
   The long string between `/d/` and `/edit` is your **Sheet ID**. Copy it and save it somewhere — you will need it in Section 10.

> **Do not create any column headers or tabs.** The system creates everything automatically the first time it runs.

> **Important:** Never rename or delete the column headers the system creates. The system finds columns by their exact name, and if a name changes, the workflow will break.

---

## 9. Connecting Gmail and Google Sheets to n8n

n8n needs permission to send emails from your Gmail and to read and write your Google Sheet. You give this permission once using a process called OAuth — you do not share your password, Google handles the security.

### 9a — Connecting Gmail

1. Log into your n8n Cloud instance (the link Frentzen gave you).
2. Click the **menu icon** (three lines, top left corner) to open the sidebar.
3. Click **Credentials** in the sidebar.
4. Click the **Add credential** button (top right).
5. In the search box, type **Gmail** and press Enter.
6. Select **Gmail OAuth2** from the results.
7. Click the **Sign in with Google** button.
8. A Google sign-in window will open. Log in with the Gmail account you want to send emails from.
9. Click **Allow** when Google asks for permission.
10. You will be returned to n8n. Give this credential a name: **Paul's Gmail**.
11. Click **Save**.

### 9b — Connecting Google Sheets

1. Repeat the same process: **Credentials** → **Add credential**.
2. Search for **Google Sheets** and select **Google Sheets OAuth2**.
3. Click **Sign in with Google** → log in with the same Google account → **Allow**.
4. Name it: **Paul's Google Sheets**.
5. Click **Save**.

> **Note:** Even though Gmail and Google Sheets are both Google services, n8n treats them as two separate connections. You need to connect both.

> **If you see an error about authorization:** Make sure you are logged into the correct Google account in your browser before clicking "Sign in with Google." If Google shows a warning screen, click "Advanced" and then "Go to [app] (unsafe)" — this is normal for custom integrations.

---

## 10. Setting the 13 System Variables in n8n

Variables are the settings that tell the system where to find your spreadsheet, what name to show on emails, how many leads to email per day, and so on. You set them once in n8n.

**How to navigate to Variables:**

1. Log into your n8n Cloud instance.
2. Click the **gear icon** (Settings) in the bottom left corner of the screen.
3. Click **Variables** in the left sidebar.
4. For each variable below, click **Add Variable**, enter the exact name from the left column, enter the value, and click **Save**.

> **Important:** Variable names are case-sensitive. Copy them exactly as shown in the table.

### The 13 Variables

| Variable Name | What It Controls | Value to Enter | Will You Change This Later? |
|---|---|---|---|
| `OUTSCRAPER_API_KEY` | Lets the system search Google Maps | Your API key from Section 7 | Only if it expires |
| `GOOGLE_SHEET_ID` | Which spreadsheet to write leads into | Your Sheet ID from Section 8 | Only if you recreate the sheet |
| `GMAIL_SENDER_NAME` | The name that appears on outgoing emails | Your full name, e.g. `Paul Smith` | Anytime |
| `PAUL_EMAIL` | Your Gmail address — used to avoid counting your own replies as leads replying | Your Gmail address, e.g. `paul@gmail.com` | Only if you change email accounts |
| `DAILY_SEND_LIMIT` | Maximum emails to send per day | `15` (start here; reduce if needed) | Occasionally |
| `MAX_RESULTS_PER_SCRAPE` | Maximum leads to pull per Outscraper search | `150` | Occasionally |
| `FOLLOWUP_DAY_1` | Days after initial email before the first follow-up | `3` | Occasionally |
| `FOLLOWUP_DAY_2` | Days after initial email before the second follow-up | `7` | Occasionally |
| `FOLLOWUP_DAY_3` | Days after initial email before the third follow-up | `14` | Occasionally |
| `SCORE_THRESHOLD_HOT` | Minimum score to label a lead as HOT | `80` | Occasionally |
| `SCORE_THRESHOLD_WARM` | Minimum score to label a lead as WARM | `70` | Occasionally |
| `SCORE_THRESHOLD_COLD` | Minimum score to label a lead as COLD (below this = SKIP) | `60` | Occasionally |
| `AI_ASSESSMENT_ENABLED` | Whether to use AI to assess websites (optional, off by default) | `false` | Only if you decide to enable AI analysis |

> **Optional variable (skip for now):** If you later enable AI website analysis, you will also need to add `AI_API_KEY` with your Groq API key. Leave this for now — it is not needed for the system to run.

### How to check your work

After entering all 13 variables, your Variables screen should show 13 rows. If any are missing, the workflow will fail silently on the step that needs that variable.

---

## 11. Activating Both Workflows

The workflows need to be switched to "Active" before they will run on schedule.

**For Workflow B (Email Sender) — this is the important one:**

1. In n8n, click **Workflows** in the sidebar.
2. Find **RV — Email Sender** in the list.
3. Click on it to open it.
4. Look for the **Active** toggle switch in the top right corner. It should be grey (off) by default.
5. Click it to turn it green (on).
6. You will see a confirmation. Click **Activate**.

> **Workflow A (Scrape & Score) does NOT need to be activated.** It only runs when you manually click Run. Activating it would not change anything.

> **What "Active" means for Workflow B:** Once active, it will run automatically at 9am every Monday through Friday. It will not do anything until you have leads with STATUS = "Approved" in your Sheet — so activating it now is safe.

---

# Part 3 — Running the System

## 12. Running Workflow A: Scraping New Leads

You run Workflow A whenever you want to scrape a new city or industry. Each run creates a new tab in your Google Sheet.

**Steps:**

1. Log into your n8n Cloud instance.
2. In the left sidebar, click **Workflows**.
3. Click on **RV — Scrape & Score** to open it.
4. You will see a chain of connected boxes (these are the workflow steps). Find the box named **Campaign Input** — it is the second box in the chain.
5. Click on **Campaign Input** to open it.
6. You will see 4 fields to fill in:

| Field | What to Enter | Example |
|-------|--------------|---------|
| **industry** | The type of contractor to search for | `roofing contractors` |
| **city** | The city and state to search in | `Orlando FL` |
| **campaign_name** | A name for this batch of leads (also becomes the tab name in your Sheet) | `Orlando Roofing May 2026` |
| **max_results** | How many leads to pull (leave at 150, or use 20–50 for a quick test) | `150` |

> **Important for campaign_name:** Use only letters, numbers, and spaces. No slashes, commas, or special characters. This name becomes a tab in your Google Sheet, and Google Sheets does not allow special characters in tab names.

7. After filling in the 4 fields, click the **back arrow** (top left of the Campaign Input panel) to return to the workflow canvas.
8. Click the **Execute workflow** button at the bottom centre of the screen (it looks like a play button ▶ with the label "Test workflow").
9. A panel will open on the right showing each step as it runs. Green checks = success.
10. The workflow takes approximately **10–30 minutes** to complete. You can leave the browser tab open or close it — the workflow runs on the server, not your computer.
11. When finished, open your Google Sheet. A new tab named after your `campaign_name` will have appeared.

> **Tip for your first run:** Use `max_results: 20` and a city you know well so you can verify the results look correct before running a full 150-lead scrape.

---

## 13. What You Will See in Your Google Sheet

Each row in the campaign tab is one lead from Google Maps. Here is what each column contains:

| Column | Header | What It Shows | Do You Edit This? |
|--------|--------|--------------|-------------------|
| A | name | Business name | No |
| B | email | Email address found | No |
| C | email_status | Whether the email is valid | No |
| D | email_confidence | How reliable the email is (high / medium / none) | No |
| E | phone | Phone number | No |
| F | site | Website URL (blank = no website) | No |
| G | category | What type of contractor they are | No |
| H | score | The 0–100 score | No |
| I | tier | HOT / WARM / COLD / SKIP | No |
| J | score_breakdown | Shows how each of the 8 factors contributed | No |
| K | outreach_channel | "email" or "phone_only" | No |
| L | campaign_name | Which campaign this lead belongs to | No |
| M | date_scraped | When this lead was scraped | No |
| **N** | **STATUS** | **The current status of this lead** | **YES — this is your column** |
| O | sent_date | When the initial email was sent | No |
| P | gmail_thread_id | Internal tracking ID (ignore this) | No |
| Q | followup_status | Which follow-ups have been sent | No |
| R | last_updated | When this row was last changed | No |
| S | segment | A, B, or C | No |

**You only edit column N (STATUS).** Everything else is filled by the system.

### How to read the score_breakdown column (column J)

Column J shows a breakdown like this:
```
demand:15/20 | reputation:12/15 | digital_gap:20/20 | infrastructure:15/15 | engagement:10/10 | value:10/10 | contactability:5/5 | competition:4/5
```
This tells you exactly why a lead scored what it did. A lead with `digital_gap:20/20` has no website. A lead with `demand:2/20` has almost no reviews. Use this to spot patterns in your best-performing leads.

---

## 14. Reviewing Leads and Approving

**Your goal:** Mark the best leads as "Approved" so the email system picks them up at 9am the next morning.

**Recommended process:**

1. Open your Google Sheet and click the campaign tab.
2. Click the dropdown arrow on the **tier** column header (column I) and filter to show only **hot** leads first.
3. For each HOT lead, quickly review:
   - **Column A** — Is this a real local business?
   - **Column H** — Score (higher = better fit)
   - **Column F** — Click the website link (if any) to see what kind of site they have
   - **Column J** — Score breakdown to understand why they scored well
4. If you want to email them: click on their STATUS cell (column N) and type `Approved`.
5. If you do not want to contact them: type `Skip`, or leave it blank — the system ignores blanks.
6. After reviewing all HOT leads, do the same for WARM leads if you have remaining capacity.

> **How many to approve per day:** Start with no more than 10–15 per day. This matches the `DAILY_SEND_LIMIT` variable. Approving 50 in one go will mean 50 are queued and sent over several days — which is fine — but you want to be able to respond personally to replies, so do not approve more than you can handle.

> **Segment A leads (Phone Only):** Leads with "Phone Only" in column N have no email address. To reach them, call or text using the number in column E.

---

## 15. Setting Up Your Email Campaign

Before the email system can run, you need to write your email templates. You do this once per campaign in Workflow B.

**Steps:**

1. In n8n, open **RV — Email Sender**.
2. Find the **Campaign Selector** node (the second box in the workflow).
3. Click on it to open it.
4. Fill in these 8 fields:

| Field | What It Does | What to Enter |
|-------|-------------|--------------|
| **campaign_name** | Tells the system which tab in your Sheet to read | Copy-paste the exact tab name from your Google Sheet |
| **daily_send_limit** | Maximum emails to send today | `15` (or lower to be conservative) |
| **template_subject** | The subject line of your first email | See example below |
| **template_body_b** | Email body for Segment B leads (dead-end website) | See example below |
| **template_body_c** | Email body for Segment C leads (has contact form) | See example below |
| **followup_1_body** | Body for follow-up 1 (sent 3 days later) | See example below |
| **followup_2_body** | Body for follow-up 2 (sent 7 days later) | See example below |
| **followup_3_body** | Body for follow-up 3 (sent 14 days later) | See example below |

> **The `[name]` placeholder:** Type `[name]` anywhere in a subject or body and the system will replace it with the business name. Example: `Quick question for [name]` becomes `Quick question for ABC Roofing`.
>
> Use square brackets and lowercase — do not use `{name}` or `(name)`.

### Example Email Templates

Feel free to copy and customise these. Keep emails in plain text — no bullet points, no links, no images in the first email.

---

**template_subject:**
```
Quick question, [name]
```

---

**template_body_b** (for leads with a dead-end website):
```
Hi [name],

I came across your business on Google Maps and noticed you have a website but no easy way for customers to get in touch or book you directly.

We help contractors like you turn their existing site into something that actually brings in leads — booking forms, call-to-action buttons, the works.

Would it be worth a quick 10-minute call to see if it's a fit? No pressure either way.

Paul
Rain Ventures
```

---

**template_body_c** (for leads with a contact form already):
```
Hi [name],

I found you on Google Maps and see you already have a website with a contact form — nice work.

We work with contractors who want to get more from their site: better Google rankings, faster load times, and more visitors actually booking instead of bouncing.

Would you be open to a quick call to see if there's anything worth improving?

Paul
Rain Ventures
```

---

**followup_1_body** (3 days after initial email):
```
Hi [name],

Just following up on my note from a few days ago — wanted to make sure it didn't get buried.

If timing is off right now, no worries at all. Just let me know.

Paul
```

---

**followup_2_body** (7 days after initial email):
```
Hi [name],

One more follow-up before I let this go — we've helped a few roofing and HVAC contractors in your area generate more leads from their site this year, and I thought you might be interested.

If not, completely fine — just reply "not interested" and I won't bother you again.

Paul
```

---

**followup_3_body** (14 days after initial email):
```
Hi [name],

Last email, I promise.

If there's ever a time you want to talk about your online presence, feel free to reach out. 

Best,
Paul
Rain Ventures
```

---

5. After filling in all 8 fields, click the back arrow to return to the workflow canvas.
6. Click **Save** (top right).

> **You do not need to click Run.** The workflow runs automatically at 9am every weekday. Your templates are now saved and will be used the next time it runs.

> **Changing templates mid-campaign:** You can update the Campaign Selector fields at any time. Changes take effect on the next morning's run.

---

## 16. The Email System Runs Itself

Once you have approved leads and filled in your templates, the system handles everything:

- **Every weekday at 9am**, Workflow B wakes up automatically.
- It reads your Google Sheet and finds all leads with STATUS = "Approved."
- It sends each one an email, with a random 3–6 minute delay between sends (to avoid looking like a robot).
- It updates the STATUS column to "Sent."
- On the appropriate days (3, 7, 14), it checks for replies before sending each follow-up.
- If a reply is detected, it marks the lead as "Replied" and stops all future emails.

**Your daily job:**

1. Check your Gmail inbox each morning for replies from prospects.
2. Respond to replies personally — these are warm leads.
3. Open your Google Sheet weekly to approve any new leads from your latest scrape.

That's it.

> **What if no emails went out this morning?** Either there were no "Approved" leads in your Sheet, or the workflow is not Active. Check both — see [Section 17](#17-common-problems-and-fixes).

---

# Part 4 — Troubleshooting

## 17. Common Problems and Fixes

### Workflow A Problems

---

**Problem:** The workflow finished but no new tab appeared in my Google Sheet.

Likely cause: The Sheet ID or campaign name has an error.

Fix:
1. Go to n8n → Settings → Variables and double-check the `GOOGLE_SHEET_ID` value.
2. Open your Google Sheet, look at the URL, and confirm the ID matches.
3. Check your campaign_name for special characters (commas, slashes, etc.) — remove them and try again.

---

**Problem:** The workflow shows a red error on the "Outscraper Scrape" step.

Likely cause: Your Outscraper API key is wrong, or your account balance is at zero.

Fix:
1. Log into outscraper.com and check your balance under **Billing**.
2. If the balance is zero, top it up.
3. If the balance is fine, re-copy your API key from the Outscraper dashboard and re-enter it in n8n Variables.

---

**Problem:** Outscraper returned zero leads (the Sheet tab is empty).

Likely cause: No Google Maps results for that city/industry combination, or the search terms were too specific.

Fix:
1. Try a broader industry term: instead of `commercial roofing contractors`, try `roofing contractors`.
2. Make sure the city name is recognisable: `Tampa FL` works better than `Tampa Florida`.
3. Check the Outscraper dashboard — sometimes searches are queued and take a few minutes to process.

---

**Problem:** The workflow has been running for more than 1 hour.

Likely cause: One of the website crawl steps hit a slow or unresponsive site and got stuck.

Fix: It is safe to stop the workflow manually. Click the **Stop** button in n8n, then run it again. The system is designed to skip websites it cannot load, but occasionally one will hang. Stopping and restarting is harmless.

---

### Workflow B Problems

---

**Problem:** It is 10am and no emails were sent today.

Possible cause 1: There are no leads with STATUS = "Approved" in your Sheet.
Fix: Open your Sheet and check column N. If everything says "Pending Review" or "Skip," approve some leads.

Possible cause 2: Workflow B is not active.
Fix: In n8n, open RV — Email Sender and check the Active toggle in the top right. If it is grey, click it to turn it green.

Possible cause 3: Your Gmail credential has expired.
Fix: Go to n8n → Credentials → Paul's Gmail. If it shows an error, click Edit and sign in with Google again.

---

**Problem:** A lead has been "Approved" for several days but STATUS has not changed to "Sent."

Likely cause: The Gmail credential needs to be reconnected.

Fix: Go to n8n → Credentials → Paul's Gmail → Edit → Sign in with Google again.

---

**Problem:** Follow-ups kept being sent even after a prospect replied.

Likely cause: The reply came in after a follow-up had already been queued and sent. This can happen when an email arrives at almost exactly the same time as the scheduled send.

Fix: Manually change the lead's STATUS to `Replied` in your Google Sheet. The system will not send any more emails to that lead.

---

**Problem:** I see an email went out but I did not expect it.

This is normal. The system sends emails automatically each morning. Open your Google Sheet and check column N — you will see which lead triggered the send and when it was approved.

---

### Account and Billing Problems

---

**Problem:** Outscraper credits ran out mid-campaign.

Fix:
1. Log into outscraper.com → Billing → Add funds.
2. Run Workflow A again — it will pick up from a new search (it does not continue from where it left off, it starts fresh).

---

**Problem:** n8n says my Google credential has expired.

Fix: This happens when Google's authorisation token expires, usually after 6 months of inactivity.
1. Go to n8n → Credentials → find the affected credential (Gmail or Google Sheets).
2. Click Edit → Sign in with Google → Allow.
3. Save.

---

## 18. Email Deliverability Tips

Cold emails sometimes end up in spam. Here is how to reduce that risk:

**Keep your daily volume low at first.** Gmail accounts that suddenly start sending 50+ cold emails per day are flagged as suspicious. Start with 10 emails per day for the first two weeks, then gradually increase to 15, then 20.

**Keep emails short and plain.** Long emails with lots of formatting, images, or multiple links look like marketing emails and trigger spam filters. The example templates in Section 15 are intentionally plain — keep yours that way.

**Avoid words that trigger spam filters.** Words like "free," "guarantee," "click here," or "limited time offer" in a cold email subject line almost guarantee the spam folder. Keep subject lines conversational.

**Make sure your Gmail account is "warmed up."** If this is a brand new Gmail account, spend a week or two sending and receiving regular personal emails before starting cold outreach.

**If emails are bouncing frequently:** The lead data quality for that city may be low. Leads with `email_confidence: medium` in column D are role-based email addresses (like info@ or contact@) — they are more likely to go unread or bounce. Consider filtering these out by only approving leads where column D shows "high."

---

# Part 5 — Reference

## 19. Quick-Reference Cards

### Weekly Routine

| When | What to Do |
|------|-----------|
| Once a week (or as needed) | Run Workflow A for a new city/industry |
| After each Workflow A run | Open Sheet, approve HOT and WARM leads |
| Every morning | Check Gmail for replies, respond personally |
| Before first send of a new campaign | Open Campaign Selector in Workflow B, update templates and campaign_name |

---

### STATUS Values at a Glance

| STATUS | Set By | Meaning |
|--------|--------|---------|
| Pending Review | System | Newly scraped, waiting for your review |
| Approved | **You** | Ready to email — sends next morning at 9am |
| Phone Only | System | No email — contact by phone (column E) |
| Sent | System | Initial email sent |
| Follow-up 1 Sent | System | First follow-up sent |
| Follow-up 2 Sent | System | Second follow-up sent |
| Attempted | System | All 3 follow-ups sent, no reply |
| Replied | System | Prospect replied — no more emails |
| Bounced | System | Email did not deliver |
| Skip | **You** | Do not contact this lead |

---

### Score Tiers at a Glance

| Score | Tier | Priority |
|-------|------|---------|
| 80–100 | HOT | Approve first |
| 70–79 | WARM | Approve if capacity allows |
| 60–69 | COLD | Low priority |
| Below 60 | SKIP | Ignore |

---

### How to Change Your Email Templates

1. In n8n → Workflows → RV — Email Sender
2. Click the **Campaign Selector** node (second in the chain)
3. Edit the template fields directly
4. Click back, then Save
5. Changes take effect the next morning at 9am

---

### How to Change Scoring Thresholds

Changing the thresholds changes what score counts as HOT, WARM, or COLD for future scrapes. It does not re-score leads already in your Sheet.

1. In n8n → Settings (gear icon, bottom left) → Variables
2. Find `SCORE_THRESHOLD_HOT`, `SCORE_THRESHOLD_WARM`, or `SCORE_THRESHOLD_COLD`
3. Click to edit, change the number, save

---

### How to Change Follow-Up Timing

1. In n8n → Settings → Variables
2. Find `FOLLOWUP_DAY_1`, `FOLLOWUP_DAY_2`, or `FOLLOWUP_DAY_3`
3. Change the number (days after initial send), save
4. This only affects leads where the initial email has not been sent yet

---

### All 13 Variables at a Glance

| Variable | Default | What It Does |
|----------|---------|-------------|
| `OUTSCRAPER_API_KEY` | Your key | Accesses the Google Maps scraper |
| `GOOGLE_SHEET_ID` | Your sheet ID | Points to your leads spreadsheet |
| `GMAIL_SENDER_NAME` | Your name | Name shown on outgoing emails |
| `PAUL_EMAIL` | Your Gmail | Excludes your own emails from reply detection |
| `DAILY_SEND_LIMIT` | `15` | Max emails per day |
| `MAX_RESULTS_PER_SCRAPE` | `150` | Max leads per Outscraper search |
| `FOLLOWUP_DAY_1` | `3` | Days before follow-up 1 |
| `FOLLOWUP_DAY_2` | `7` | Days before follow-up 2 |
| `FOLLOWUP_DAY_3` | `14` | Days before follow-up 3 |
| `SCORE_THRESHOLD_HOT` | `80` | Minimum score for HOT tier |
| `SCORE_THRESHOLD_WARM` | `70` | Minimum score for WARM tier |
| `SCORE_THRESHOLD_COLD` | `60` | Minimum score for COLD tier |
| `AI_ASSESSMENT_ENABLED` | `false` | Enable AI website analysis (leave as false) |

---

## 20. Glossary

**API Key** — A password that proves to a service (like Outscraper) that you have paid for access and are allowed to use it. It is a long string of random letters and numbers. Treat it like a password — do not share it.

**Campaign** — One scrape run for a specific city and industry. Each campaign gets its own tab in your Google Sheet and its own name (e.g. "Orlando Roofing May 2026").

**Campaign Selector** — The settings block inside Workflow B where you enter your email templates and choose which campaign tab to read from. You update it before each new campaign send.

**Cold Email** — A first-contact email sent to someone who has not previously asked to hear from you. Done professionally and at low volume, it is a legal and widely-used business development method.

**Credential** — How n8n stores your permission to use Gmail and Google Sheets on your behalf. You set this up once using a Google sign-in. It is not your password — Google handles the security.

**Follow-Up Sequence** — The automatic series of reminder emails sent after the initial cold email. This system uses 3 follow-ups at days 3, 7, and 14.

**Lead** — One potential client found by the scraper. In this system, a lead is one row in your Google Sheet.

**n8n** — The automation platform where both workflows live. Think of it as a powerful workflow builder that connects Google Maps, Google Sheets, and Gmail together and runs tasks on a schedule.

**OAuth** — A secure way for n8n to access your Gmail and Google Sheets without knowing your password. When you click "Sign in with Google" in n8n, you are granting permission using OAuth. Google handles all the security.

**Outscraper** — The paid service that searches Google Maps on your behalf and returns business data (name, phone, website, reviews, rating, photos). It charges a small amount per result.

**Score** — A number from 0 to 100 assigned to each lead based on 8 factors. Higher score = better fit for Rain Ventures' services.

**Segment** — The category (A, B, or C) assigned to a lead based on their website situation. Determines which email template they receive. Assigned automatically by the system.

**STATUS** — The value in column N of your Google Sheet. It tracks where each lead is in the outreach process. The only values you enter yourself are "Approved" and "Skip."

**Tier** — The label (HOT, WARM, COLD, SKIP) assigned based on a lead's score range. Makes it easy to sort and prioritise leads at a glance.

**Variable** — A named setting that the workflow reads when it runs. You set variables once in n8n. They work like adjustable dials — change a variable and the workflow behaves differently next time it runs.

**Workflow** — A sequence of automated steps in n8n. Workflow A scrapes and scores leads. Workflow B sends emails and follow-ups. Each workflow either runs when you click a button (A) or on a schedule (B, 9am Mon–Fri).

---

*Guide version: May 2026. For questions or issues, contact Frentzen.*
