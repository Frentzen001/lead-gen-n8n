# Workflow Test Guide — Rain Ventures Outreach Engine

All tests use n8n **pinned data** — no real API calls, no emails sent, no Sheets modified.
Run Workflow A first; its Sheets output becomes the input for Workflow B testing.

---

## How to pin data in n8n

1. Open the workflow, click the target node
2. Click **"Edit Output"** in the output panel (or run the node once, then use the output panel)
3. Paste the JSON for that node
4. Click **"Pin"** — pinned nodes turn orange and are skipped on future runs

---

---

# WORKFLOW A — RV: Scrape & Score

## A1. Pin "Extract Results" — 12 leads

Each lead exercises a distinct code path. Keep this order exactly — it determines which Fetch Website response pairs to which lead.

```json
[
  {
    "json": {
      "name": "Alpha Roofing LLC",
      "category": "Roofing contractor",
      "rating": 4.6,
      "reviews": 55,
      "phone": "407-555-0001",
      "site": "",
      "full_address": "100 Oak St, Orlando FL",
      "working_hours": "{\"Monday\":\"8am-5pm\"}",
      "photos_count": 3,
      "price_level": "",
      "email": "owner@alpharoofing.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Beta Roofing Co",
      "category": "Roofing contractor",
      "rating": 4.5,
      "reviews": 50,
      "phone": "407-555-0002",
      "site": "http://betaroofing.test",
      "full_address": "200 Pine Ave, Orlando FL",
      "working_hours": "{\"Monday\":\"9am-5pm\"}",
      "photos_count": 5,
      "price_level": "",
      "email": "info@betaroofing.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Gamma Air HVAC",
      "category": "HVAC contractor",
      "rating": 4.2,
      "reviews": 25,
      "phone": "407-555-0003",
      "site": "http://gammaair.test",
      "full_address": "300 Elm Rd, Orlando FL",
      "working_hours": "{\"Monday\":\"7am-6pm\"}",
      "photos_count": 8,
      "price_level": "",
      "email": "owner@gammaair.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Delta HVAC Solutions",
      "category": "HVAC contractor",
      "rating": 4.0,
      "reviews": 20,
      "phone": "407-555-0004",
      "site": "http://deltahvac.test",
      "full_address": "400 Maple Dr, Orlando FL",
      "working_hours": "{\"Monday\":\"8am-6pm\"}",
      "photos_count": 12,
      "price_level": "",
      "email": "service@deltahvac.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Epsilon Plumbing",
      "category": "Plumber",
      "rating": 4.1,
      "reviews": 30,
      "phone": "407-555-0005",
      "site": "http://epsilonplumbing.test",
      "full_address": "500 Cedar Blvd, Orlando FL",
      "working_hours": "{\"Monday\":\"7am-5pm\"}",
      "photos_count": 15,
      "price_level": "",
      "email": "info@epsilonplumbing.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Zeta Roofing Services",
      "category": "Roofing contractor",
      "rating": 4.5,
      "reviews": 55,
      "phone": "407-555-0006",
      "site": "http://zetaroofing.test",
      "full_address": "600 Birch Ct, Orlando FL",
      "working_hours": "{\"Monday\":\"8am-5pm\"}",
      "photos_count": 3,
      "price_level": "",
      "email": "zeta@zetaroofing.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Eta Electrical",
      "category": "Electrician",
      "rating": 4.3,
      "reviews": 35,
      "phone": "407-555-0007",
      "site": "",
      "full_address": "700 Spruce Way, Orlando FL",
      "working_hours": "{\"Monday\":\"8am-5pm\"}",
      "photos_count": 6,
      "price_level": "",
      "email": null,
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Theta Painting",
      "category": "Painting contractor",
      "rating": 3.8,
      "reviews": 12,
      "phone": "407-555-0008",
      "site": "",
      "full_address": "800 Ash St, Orlando FL",
      "working_hours": "{\"Monday\":\"8am-4pm\"}",
      "photos_count": 20,
      "price_level": "",
      "email": "theta@mailinator.com",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Iota Plumbing",
      "category": "Plumber",
      "rating": 0,
      "reviews": 15,
      "phone": "407-555-0009",
      "site": "",
      "full_address": "900 Walnut Ave, Orlando FL",
      "working_hours": "",
      "photos_count": 0,
      "price_level": "",
      "email": "iota@iotaplumbing.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Kappa HVAC",
      "category": "HVAC contractor",
      "rating": 4.5,
      "reviews": 50,
      "phone": "407-555-0010",
      "site": "http://kappahvac.test",
      "full_address": "1000 Chestnut Blvd, Orlando FL",
      "working_hours": "{\"Monday\":\"8am-5pm\"}",
      "photos_count": 52,
      "price_level": "",
      "email": "kappa@kappahvac.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Lambda HVAC",
      "category": "HVAC contractor",
      "rating": 4.1,
      "reviews": 22,
      "phone": "407-555-0011",
      "site": "http://lambdahvac.test",
      "full_address": "1100 Hickory Rd, Orlando FL",
      "working_hours": "{\"Monday\":\"7am-6pm\"}",
      "photos_count": 5,
      "price_level": "",
      "email": "lambda@lambdahvac.test",
      "campaign_name": "TEST May 2026"
    }
  },
  {
    "json": {
      "name": "Mu HVAC",
      "category": "HVAC contractor",
      "rating": 4.1,
      "reviews": 22,
      "phone": "407-555-0012",
      "site": "http://muhvac.test",
      "full_address": "1200 Magnolia Dr, Orlando FL",
      "working_hours": "{\"Monday\":\"7am-6pm\"}",
      "photos_count": 12,
      "price_level": "",
      "email": "mu@muhvac.test",
      "campaign_name": "TEST May 2026"
    }
  }
]
```

---

## A2. Pin "Fetch Website" — 8 responses

Only leads with a non-empty `site` field reach this node. They arrive in the same order they appear in Extract Results above: Beta (2), Gamma (3), Delta (4), Epsilon (5), Zeta (6), Kappa (10), Lambda (11), Mu (12).

**Item order matters** — index 0 pairs with Beta, index 1 with Gamma, etc.

```json
[
  {
    "json": {
      "statusCode": 200,
      "body": "<html><head><title>Beta Roofing Co | Orlando</title></head><body><header><h1>Beta Roofing Co</h1><p>Orlando Roofing Specialists</p></header><section><h2>Our Services</h2><ul><li>Residential roof installation</li><li>Roof repair and patching</li><li>Storm damage restoration</li><li>Commercial flat roofing</li></ul></section><section><h2>About Us</h2><p>Family-owned roofing company serving Orlando and surrounding areas since 2008. Fully licensed, bonded and insured. Over 500 projects completed using GAF and Owens Corning materials.</p></section><footer><p>Phone: 407-555-0002 | Orlando FL 32801</p></footer></body></html>"
    }
  },
  {
    "json": {
      "statusCode": 200,
      "body": "<html><head><title>Gamma Air HVAC | Orlando AC</title></head><body><h1>Gamma Air HVAC</h1><p>Professional heating and cooling solutions for Orlando homes and businesses.</p><h2>Contact Us</h2><p>Fill out the form below and a technician will be in touch within 24 hours.</p><form action='/submit'><input type='text' name='name' placeholder='Your Name'><input type='email' name='email' placeholder='Email Address'><input type='tel' name='phone' placeholder='Phone Number'><textarea name='message' placeholder='Describe your issue'></textarea><button type='submit'>Submit</button></form></body></html>"
    }
  },
  {
    "json": {
      "statusCode": 200,
      "body": "<html><head><title>Delta HVAC Solutions | Central Florida</title></head><body><h1>Delta HVAC Solutions</h1><p>Reliable heating and air conditioning services in Orlando. We handle residential and commercial HVAC systems of all brands including Carrier, Trane, Lennox, and Rheem.</p><p>Licensed HVAC contractor since 2011, serving all of Central Florida. Fully insured and bonded. Experienced technicians available Monday through Friday.</p><p>Call 407-555-0004 during business hours 8am to 6pm for more information on our services and maintenance plans.</p></body></html>"
    }
  },
  {
    "json": {
      "statusCode": 200,
      "body": "<p>Site unavailable.</p>"
    }
  },
  {
    "json": {
      "statusCode": 200,
      "body": "<html><head><title>Zeta Roofing Services | Orlando</title></head><body><header><h1>Zeta Roofing Services</h1><p>Orlando Premier Roofing Company</p></header><section><h2>Expert Roofing</h2><p>Full-service roofing contractor providing installation, repair, and maintenance for residential and commercial properties throughout Orlando.</p></section><section><h2>Schedule Your Inspection</h2><p>Ready to protect your home? Book Now and get started today.</p><a href='/booking' class='cta'>Book Now</a><p>Or call us at 407-555-0006.</p></section></body></html>"
    }
  },
  {
    "json": {
      "statusCode": 200,
      "body": "<html><head><title>Kappa HVAC Services | Orlando</title></head><body><header><h1>Kappa HVAC Services</h1><p>Heating and Cooling Specialists</p></header><main><h2>Professional HVAC Installation and Repair</h2><p>Serving residential and commercial customers throughout the greater Orlando metro area. Expert technicians, competitive pricing, quality workmanship guaranteed on every job.</p><h2>Our Services</h2><ul><li>Central air conditioning installation</li><li>Furnace and heat pump repair</li><li>Indoor air quality solutions</li><li>Preventive maintenance programs</li></ul><p>Licensed, bonded, and insured. 24-hour emergency service available.</p></main><footer><p>Kappa HVAC | Orlando FL | 407-555-0010</p></footer></body></html>"
    }
  },
  {
    "json": {
      "statusCode": 200,
      "body": "<html><head><title>Lambda HVAC</title></head><body><h1>Lambda HVAC Services</h1><p>Professional heating and cooling solutions for Orlando homes and businesses. Fast response times and quality repairs at fair prices.</p><h2>Contact Us</h2><p>Have a question or need service? Send us a message and we will get back to you shortly.</p><form action='/submit'><input type='text' name='name' placeholder='Name'><input type='email' name='email' placeholder='Email'><input type='tel' name='phone' placeholder='Phone'><textarea name='message'></textarea><button type='submit'>Submit</button></form></body></html>"
    }
  },
  {
    "json": {
      "statusCode": 200,
      "body": "<html><head><title>Mu HVAC Contractors</title></head><body><h1>Mu HVAC Contractors</h1><p>Trusted air conditioning and heating services throughout Central Florida. We specialise in residential systems, emergency repairs, and annual maintenance agreements for homes and small businesses.</p><h2>Get In Touch</h2><p>Fill out the form and a technician will follow up within one business day.</p><form method='post' action='/contact'><input type='text' name='fullname' placeholder='Full Name'><input type='email' name='email' placeholder='Email Address'><input type='tel' name='phone'><button type='submit'>Send Message</button></form></body></html>"
    }
  }
]
```

**Why each HTML was crafted this way:**

| Item | Lead | HTML intent | infrastructure_score |
|---|---|---|---|
| 0 | Beta | No contact/booking keywords anywhere | **10** |
| 1 | Gamma | `Contact Us` h2 + `type='email'` + `type='tel'` inputs | **5** |
| 2 | Delta | No contact/booking keywords | **10** |
| 3 | Epsilon | 24 chars — below 200-char isFailed threshold | **8** |
| 4 | Zeta | `Book Now` text appears twice | **0** |
| 5 | Kappa | No contact/booking keywords | **10** |
| 6 | Lambda | `Contact Us` h2 + contact form | **5** |
| 7 | Mu | `Get In Touch` h2 + contact form | **5** |

Beta/Delta/Kappa use identical infrastructure logic (score=10) but different leads — Delta's lower other-factor scores push it into Segment C instead of B. This deliberately tests that **segment is driven by total score, not infrastructure_score alone**.

---

## A3. Expected output at "Assess Infrastructure"

Only the 8 site-having leads appear here.

| Lead | isFailed | hasBooking | hasContact | infrastructure_score |
|---|---|---|---|---|
| Beta Roofing | false | false | false | 10 |
| Gamma HVAC | false | false | true | 5 |
| Delta HVAC | false | false | false | 10 |
| Epsilon Plumbing | true | — | — | 8 |
| Zeta Roofing | false | true | false | 0 |
| Kappa HVAC | false | false | false | 10 |
| Lambda HVAC | false | false | true | 5 |
| Mu HVAC | false | false | true | 5 |

---

## A4. Expected output at "Score Leads" — full breakdown

| # | Name | demand | rep | gap | infra | engage | value | contact | compete | **score** | tier |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Alpha Roofing | 20 | 15 | 20 | 15 | 10 | 10 | 5 | 4 | **99** | hot |
| 2 | Beta Roofing | 20 | 15 | 0 | 10 | 10 | 10 | 5 | 4 | **74** | warm |
| 3 | Gamma HVAC | 15 | 12 | 0 | 5 | 10 | 9 | 5 | 4 | **60** | cold |
| 4 | Delta HVAC | 15 | 12 | 0 | 10 | 10 | 9 | 5 | 3 | **64** | cold |
| 5 | Epsilon Plumbing | 15 | 12 | 0 | 8 | 10 | 7 | 5 | 3 | **60** | cold |
| 6 | Zeta Roofing | 20 | 15 | 0 | 0 | 10 | 10 | 5 | 4 | **64** | cold |
| 7 | Eta Electrical | 15 | 12 | 20 | 15 | 10 | 7 | 5 | 4 | **88** | hot |
| 8 | Theta Painting | 10 | 6 | 20 | 15 | 10 | 4 | 5 | 2 | **72** | warm |
| 9 | Iota Plumbing | 10 | 5 | 20 | 15 | 0 | 7 | 5 | 5 | **67** | cold |
| 10 | Kappa HVAC | 20 | 15 | 0 | 10 | 10 | 9 | 5 | 1 | **70** | warm |
| 11 | Lambda HVAC | 15 | 12 | 0 | 5 | 10 | 9 | 5 | 4 | **60** | cold |
| 12 | Mu HVAC | 15 | 12 | 0 | 5 | 10 | 9 | 5 | 3 | **59** | skip |

**Factor derivation notes:**
- Alpha infra=15: no site → binary fallback, `infrastructure_score` is null → `hasSite ? 0 : 15`
- Iota rep=5: `rating === 0` matches `!d.rating || d.rating === 0` → 5 points (not 0)
- Iota engage=0: `working_hours` is empty string → `!!''` is false
- Zeta infra=0: `Book Now` detected → `hasBooking = true` → score 0
- Kappa compete=1: `photos_count=52 >= 50` → competition tier 1
- Mu: identical rating/reviews to Lambda but `photos_count=12` → compete=3 → score 59 not 60

---

## A5. Expected output at "Validate Emails"

| Lead | email input | email_status | email_confidence | outreach_channel | reason |
|---|---|---|---|---|---|
| Alpha | owner@alpharoofing.test | valid | high | email | clean prefix, non-disposable domain |
| Beta | info@betaroofing.test | valid | **medium** | email | `info` is a ROLE_PREFIX |
| Gamma | owner@gammaair.test | valid | high | email | clean |
| Delta | service@deltahvac.test | valid | high | email | `service` not in ROLE_PREFIXES list |
| Epsilon | info@epsilonplumbing.test | valid | **medium** | email | `info` role prefix |
| Zeta | zeta@zetaroofing.test | valid | high | email | clean |
| Eta | null | **no_email** | none | **phone_only** | no email from Outscraper |
| Theta | theta@mailinator.com | **disposable** | none | **phone_only** | mailinator.com in DISPOSABLE_DOMAINS |
| Iota | iota@iotaplumbing.test | valid | high | email | clean |
| Kappa | kappa@kappahvac.test | valid | high | email | clean |
| Lambda | lambda@lambdahvac.test | valid | high | email | clean |
| Mu | mu@muhvac.test | valid | high | email | clean |

---

## A6. Expected output at "Segment Leads"

| # | Name | score | hasSite | has_contact | segment | why |
|---|---|---|---|---|---|---|
| 1 | Alpha Roofing | 99 | no | — | **A** | ≥70, no website |
| 2 | Beta Roofing | 74 | yes | no | **B** | ≥70, site with no contact mechanism |
| 3 | Gamma HVAC | 60 | yes | yes | **C** | ≥60, site with contact detected |
| 4 | Delta HVAC | 64 | yes | no | **C** | 60–69 with site → score-based fallback; infra=10 same as Beta but score too low for B |
| 5 | Epsilon Plumbing | 60 | yes | no | **C** | 60–69, hasSite true; fetch failed, no contact flags |
| 6 | Zeta Roofing | 64 | yes | yes (booking) | **C** | 60–69, hasSite true; has_booking_on_site=true → hasContact=true |
| 7 | Eta Electrical | 88 | no | — | **A** | ≥70, no website |
| 8 | Theta Painting | 72 | no | — | **A** | ≥70, no website |
| 9 | Iota Plumbing | 67 | no | — | **(blank)** | 60–69 but no site → C condition needs hasSite; not ≥70 for A |
| 10 | Kappa HVAC | 70 | yes | no | **B** | exactly 70 = WARM threshold; site + no contact → B |
| 11 | Lambda HVAC | 60 | yes | yes | **C** | exactly 60 = COLD threshold; site + contact → C |
| 12 | Mu HVAC | 59 | yes | yes | **(blank)** | exactly 59 < 60; below COLD threshold entirely |

**Critical distinctions this batch verifies:**
- **Delta vs Beta**: same infrastructure_score (10), different segment (C vs B) — score threshold is the gate, not infra alone
- **Iota**: score 67 but no site → blank (not A because <70, not C because no site)
- **Kappa**: score exactly 70 → Segment B (boundary inclusive)
- **Lambda**: score exactly 60 → Segment C (boundary inclusive)
- **Mu**: score 59 → blank (boundary exclusive — 59 < 60 fails the cold check)
- **Zeta**: booking detected → infra=0, still Segment C via score fallback

---

---

# WORKFLOW B — RV: Email Sender

## B1. Pin "Get Approved" (node B3)

Simulates reading the campaign Sheets tab. Includes both leads that should be processed and leads that Filter & Sort must discard.

```json
[
  {
    "json": {
      "name": "Alpha Roofing LLC",
      "email": null,
      "email_status": "no_email",
      "email_confidence": "none",
      "phone": "407-555-0001",
      "site": "",
      "category": "Roofing contractor",
      "score": "99",
      "tier": "hot",
      "score_breakdown": "demand:20/20 | reputation:15/15 | digital_gap:20/20 | infrastructure:15/15 | engagement:10/10 | value:10/10 | contactability:5/5 | competition:4/5",
      "outreach_channel": "phone_only",
      "campaign_name": "TEST May 2026",
      "date_scraped": "2026-05-02T09:00:00.000Z",
      "STATUS": "Approved",
      "sent_date": "",
      "gmail_thread_id": "",
      "followup_status": "",
      "last_updated": "2026-05-02T09:00:00.000Z",
      "segment": "A"
    }
  },
  {
    "json": {
      "name": "Beta Roofing Co",
      "email": "info@betaroofing.test",
      "email_status": "valid",
      "email_confidence": "medium",
      "phone": "407-555-0002",
      "site": "http://betaroofing.test",
      "category": "Roofing contractor",
      "score": "74",
      "tier": "warm",
      "score_breakdown": "demand:20/20 | reputation:15/15 | digital_gap:0/20 | infrastructure:10/15 | engagement:10/10 | value:10/10 | contactability:5/5 | competition:4/5",
      "outreach_channel": "email",
      "campaign_name": "TEST May 2026",
      "date_scraped": "2026-05-02T09:00:00.000Z",
      "STATUS": "Approved",
      "sent_date": "",
      "gmail_thread_id": "",
      "followup_status": "",
      "last_updated": "2026-05-02T09:00:00.000Z",
      "segment": "B"
    }
  },
  {
    "json": {
      "name": "Gamma Air HVAC",
      "email": "owner@gammaair.test",
      "email_status": "valid",
      "email_confidence": "high",
      "phone": "407-555-0003",
      "site": "http://gammaair.test",
      "category": "HVAC contractor",
      "score": "60",
      "tier": "cold",
      "score_breakdown": "demand:15/20 | reputation:12/15 | digital_gap:0/20 | infrastructure:5/15 | engagement:10/10 | value:9/10 | contactability:5/5 | competition:4/5",
      "outreach_channel": "email",
      "campaign_name": "TEST May 2026",
      "date_scraped": "2026-05-02T09:00:00.000Z",
      "STATUS": "Approved",
      "sent_date": "",
      "gmail_thread_id": "",
      "followup_status": "",
      "last_updated": "2026-05-02T09:00:00.000Z",
      "segment": "C"
    }
  },
  {
    "json": {
      "name": "Already Sent Lead",
      "email": "sent@somecompany.test",
      "email_status": "valid",
      "email_confidence": "high",
      "phone": "407-555-0099",
      "site": "http://sent.test",
      "score": "75",
      "tier": "warm",
      "campaign_name": "TEST May 2026",
      "STATUS": "Sent",
      "sent_date": "2026-04-30",
      "gmail_thread_id": "thread_already_sent",
      "followup_status": "",
      "segment": "B"
    }
  },
  {
    "json": {
      "name": "Approved But Has sent_date",
      "email": "old@somecompany.test",
      "email_status": "valid",
      "email_confidence": "high",
      "phone": "407-555-0098",
      "site": "",
      "score": "80",
      "tier": "hot",
      "campaign_name": "TEST May 2026",
      "STATUS": "Approved",
      "sent_date": "2026-04-28",
      "gmail_thread_id": "",
      "followup_status": "",
      "segment": "A"
    }
  }
]
```

**Expected Filter & Sort output:** 3 items — Alpha (score 99), Beta (score 74), Gamma (score 60), sorted descending by score. Leads 4 and 5 are discarded (wrong STATUS, non-empty sent_date).

**Expected routing after "Has Email?":**

| Lead | email_status | route | outcome |
|---|---|---|---|
| Alpha | no_email | FALSE → Mark Phone Only | col N = "Phone Only" |
| Beta | valid | TRUE → Send Cold Email | uses `template_body_b` (segment B) |
| Gamma | valid | TRUE → Send Cold Email | uses `template_body_c` (segment C) |

**Verify the template expression fires correctly:**
In "Send Cold Email", the body expression is:
```
={{ ($json.segment === 'C' ? $('Campaign Selector').first().json.template_body_c : $('Campaign Selector').first().json.template_body_b).replace('[name]', $json.name) }}
```
- Beta: `segment="B"` → condition false → `template_body_b` with `[name]` replaced by `Beta Roofing Co`
- Gamma: `segment="C"` → condition true → `template_body_c` with `[name]` replaced by `Gamma Air HVAC`

---

## B2. Pin "Get FU1 Due" (node B9)

Tests follow-up 1 filtering. Today = 2026-05-02. `FOLLOWUP_DAY_1 = 3` → FU1 due for sent_date = 2026-04-29.

```json
[
  {
    "json": {
      "name": "FU1 Due Lead",
      "email": "fu1due@deltaroofing.test",
      "email_status": "valid",
      "phone": "407-555-0020",
      "score": "74",
      "STATUS": "Sent",
      "sent_date": "2026-04-29",
      "gmail_thread_id": "thread_fu1_due_noreply",
      "followup_status": "",
      "campaign_name": "TEST May 2026",
      "segment": "B"
    }
  },
  {
    "json": {
      "name": "Sent Too Recently",
      "email": "recent@company.test",
      "email_status": "valid",
      "phone": "407-555-0021",
      "score": "70",
      "STATUS": "Sent",
      "sent_date": "2026-05-01",
      "gmail_thread_id": "thread_recent",
      "followup_status": "",
      "campaign_name": "TEST May 2026",
      "segment": "B"
    }
  },
  {
    "json": {
      "name": "FU1 Already Done",
      "email": "fu1done@company.test",
      "email_status": "valid",
      "phone": "407-555-0022",
      "score": "72",
      "STATUS": "Follow-up 1 Sent",
      "sent_date": "2026-04-28",
      "gmail_thread_id": "thread_fu1_done",
      "followup_status": "FU1 Sent",
      "campaign_name": "TEST May 2026",
      "segment": "B"
    }
  },
  {
    "json": {
      "name": "Replied Prospect",
      "email": "replied@company.test",
      "email_status": "valid",
      "phone": "407-555-0023",
      "score": "88",
      "STATUS": "Replied",
      "sent_date": "2026-04-29",
      "gmail_thread_id": "thread_replied",
      "followup_status": "STOP - Replied",
      "campaign_name": "TEST May 2026",
      "segment": "A"
    }
  }
]
```

**Expected Filter FU1 output:** 1 item — "FU1 Due Lead" only.
- Lead 2: filtered because `sent_date 2026-05-01 ≠ today - 3 days`
- Lead 3: filtered because `followup_status = "FU1 Sent"` (not empty)
- Lead 4: filtered because `STATUS = "Replied"`

---

## B3. Pin "Get FU1 Thread" (node B9c) — scenario: no reply

Use this to verify FU1 is sent when the thread has only outbound messages.

```json
[
  {
    "json": {
      "id": "thread_fu1_due_noreply",
      "messages": [
        {
          "id": "msg_outbound_001",
          "labelIds": ["SENT"],
          "payload": {
            "headers": [
              { "name": "From", "value": "Paul from Sheer Demand <stableindex1@gmail.com>" },
              { "name": "To", "value": "fu1due@deltaroofing.test" },
              { "name": "Subject", "value": "Quick question about your business" }
            ]
          }
        }
      ]
    }
  }
]
```

**Expected Check FU1 Reply output:** `hasProspectReply = false`
**Expected route:** FALSE branch → Send FU1 → Mark FU1 Sent → `followup_status = "FU1 Sent"`

---

## B4. Pin "Get FU1 Thread" (node B9c) — scenario: reply exists

Run this as a separate test pass to verify reply detection fires correctly.
Change "Get FU1 Due" pinned data to have only the replied lead (remove others),
then pin "Get FU1 Thread" with this:

```json
[
  {
    "json": {
      "id": "thread_with_prospect_reply",
      "messages": [
        {
          "id": "msg_outbound_001",
          "labelIds": ["SENT"],
          "payload": {
            "headers": [
              { "name": "From", "value": "Paul from Sheer Demand <stableindex1@gmail.com>" },
              { "name": "To", "value": "prospect@theircompany.test>" },
              { "name": "Subject", "value": "Quick question about your business" }
            ]
          }
        },
        {
          "id": "msg_inbound_002",
          "labelIds": ["INBOX"],
          "payload": {
            "headers": [
              { "name": "From", "value": "John Smith <prospect@theircompany.test>" },
              { "name": "To", "value": "paul@rainventures.test" },
              { "name": "Subject", "value": "Re: Quick question about your business" }
            ]
          }
        }
      ]
    }
  }
]
```

**Expected Check FU1 Reply output:** `hasProspectReply = true`
**Expected route:** TRUE branch → Mark FU1 Replied → `STATUS = "Replied"`, `followup_status = "STOP - Replied"`. FU1 email is NOT sent.

---

## B5. Daily send limit test

Set `daily_send_limit = 2` in Campaign Selector.
Use the Get Approved pinned data from B1 (3 valid leads: Alpha, Beta, Gamma).

**Expected Filter & Sort output:** 2 items only (Alpha and Beta, sorted by score desc).
Gamma (score 60) is cut off by the limit.

**Verify:** Only 2 leads appear downstream. Gamma never reaches "Has Email?".

---

## Summary: what each test proves

| Test | What it verifies |
|---|---|
| Lead 1 (Alpha) — Segment A | No-site leads score maximum from factors 3+4; segment=A route works end-to-end |
| Lead 2 (Beta) — Segment B | Basic site + no contact = infra 10; role-prefix email → medium confidence |
| Lead 3 (Gamma) — Segment C via contact | Contact form detection → infra 5; score exactly at cold boundary |
| Lead 4 (Delta) — Segment C fallback | Same infra as Beta (10) but lower score → C not B; score threshold gates segment |
| Lead 5 (Epsilon) — fetch fail | Tiny HTML → isFailed → infra 8; still routes to Segment C at 60 |
| Lead 6 (Zeta) — booking detected | "Book Now" → infra 0; has_booking_on_site sets hasContact for segment logic |
| Lead 7 (Eta) — null email | email_status=no_email → phone_only channel; segment A still assigned correctly |
| Lead 8 (Theta) — disposable email | mailinator domain caught; channel overridden to phone_only even though segment=A |
| Lead 9 (Iota) — zero rating | rating=0 → rep=5 (not 0); score 60–69 with no site → blank (not A, not C) |
| Lead 10 (Kappa) — score exactly 70 | Boundary inclusive: exactly 70 qualifies for Segment B |
| Lead 11 (Lambda) — score exactly 60 | Boundary inclusive: exactly 60 qualifies for Segment C |
| Lead 12 (Mu) — score exactly 59 | Boundary exclusive: 59 < 60 → skip tier → blank segment despite having site |
| B1 filter test | STATUS≠Approved and non-empty sent_date are both correctly discarded |
| B1 template routing | Segment B → template_body_b; Segment C → template_body_c; no_email → Mark Phone Only |
| B2 FU1 filter | Only correct due-date + empty followup_status + non-Replied rows pass |
| B3 no-reply thread | hasProspectReply=false → FU1 sent; thread correctly identified as outbound-only |
| B4 reply thread | hasProspectReply=true → FU1 skipped; STATUS marked Replied |
| B5 daily limit | Leads sorted by score; limit caps output count before any sends |
