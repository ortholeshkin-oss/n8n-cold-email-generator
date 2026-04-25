# Setup Guide — Cold Email Generator

## Prerequisites

- n8n + DeepSeek API key
- (For sending) Gmail OAuth, Lemlist, Smartlead, or Instantly account

## Step 1 — DeepSeek credential
Same as in other demos. Create `Header Auth` credential `DeepSeek API` with `Authorization: Bearer sk-...`

## Step 2 — Import workflow
- Workflows → Import from File → `workflow.json`
- Open `DeepSeek Write Email` → set credential → Save
- Toggle Active

Webhook live at: `http://localhost:5678/webhook/cold-email`

## Step 3 — Test
```bash
curl -X POST http://localhost:5678/webhook/cold-email \
  -H "Content-Type: application/json" \
  -d '{
    "your_business": "We help B2B SaaS companies recover failed payments via dunning workflows. Customers recover $14k/month average.",
    "your_name": "Alex",
    "targets": ["https://stripe.com", "https://notion.so"]
  }'
```

Or open `test.html` for the visual UI.

## Step 4 — Pipe into your email sender

### Gmail drafts (review-before-send, recommended for warm starting out)

Add **Gmail** node after Format Output:
- Operation: `Create Draft`
- To: `={{ $json.contact_email_guess || "review@yourdomain.com" }}` (you'll fill in real contact)
- Subject: `={{ $json.email_subject }}`
- Body: `={{ $json.email_body }}`

Result: every email lands in your Gmail Drafts folder. You review, fill in correct contact, hit Send. Compliance-friendly.

### Lemlist / Smartlead / Instantly (automated sequence)

Add **HTTP Request** node:
- URL: their API (e.g. Lemlist `https://api.lemlist.com/api/campaigns/.../leads`)
- Auth: their API key
- Body: map `email_subject`, `email_body`, `followup_email_body`, target email

Now every batch you send populates a campaign with personalised first-touch + day-4 follow-up.

### LinkedIn outreach (Phantombuster / La Growth Machine / Expandi)

Use the `linkedin_first_message` field (50-80 words, formatted for LinkedIn). Phantombuster's "LinkedIn Message Sender" Phantom takes a CSV with columns `linkedin_url, message`.

## Step 5 — Stack with my Lead Enrichment Pipeline (richest output)

For the absolute best targeting, chain two workflows:

1. **Lead Enrichment Pipeline** ([repo](https://github.com/ortholeshkin-oss/n8n-lead-enrichment-pipeline)) — takes URLs, returns fit_score, buyer_persona, key_signals, contact_emails
2. **This workflow** — takes those signals + your pitch, writes the email

Pseudocode:
```
list of URLs
   ↓
Enrich (workflow 1) → fit_score >= 7 only
   ↓
Cold-email (this workflow) with enrichment as additional context in your_business
   ↓
Send to Lemlist / Gmail drafts
```

For each target, you get:
- Verified industry + size + buyer persona (from enrichment)
- Target-specific cold email (this workflow)
- High-fit-only filter (skip Apollo's "10,000 random emails")

## Tuning the pitch input for best results

The `your_business` field is the most important variable. Good pitches:

✅ **"We help B2B SaaS companies recover 30%+ of failed payments via smart dunning. Customers like Notion recover $14k/month."**
- Specific outcome (30%, $14k)
- Named customers (social proof)
- Clear ICP (B2B SaaS)

❌ **"We are a leading SaaS solution for businesses to grow."**
- Vague (what does "grow" mean?)
- No specific outcome
- Could apply to anything → AI writes generic emails

✅ **"We are a fractional CFO service for $5M-50M ARR SaaS companies. We close monthly books in 3 days vs the industry average of 14 days, and we save customers an average of $80k/year on tax and audit prep."**
- Specific ICP, specific deliverable, specific outcome

❌ **"Software solutions"**
- AI will hallucinate value props

## Troubleshooting

### Email sounds generic / off-pitch
Make your `your_business` more specific. Include numbers, named customers, and concrete deliverables.

### Fit score is too low for everything
Check your target list — they may genuinely not match your ICP. Use my Lead Enrichment Pipeline first to filter to good fits before generating emails.

### Target HTML is empty (single-page app)
Some sites (Vercel, modern Next.js apps) render content client-side and the HTML is mostly empty. Solutions:
- Use a target's `/about`, `/pricing`, or `/blog` URL instead of homepage
- Route through ScraperAPI ($15-50/mo) which renders JS

### Reply rates lower than expected
Personalisation alone doesn't guarantee replies. Other factors:
- **Domain reputation**: don't blast 1,000 emails from a cold domain
- **Sender reputation**: warm up new domains for 2-4 weeks before sending volume
- **Send timing**: Tuesday-Thursday 7-10am local time has highest open rates
- **Subject line**: this workflow generates good ones, but A/B test if uncertain
- **Follow-up cadence**: 1 follow-up after 4 days converts ~30% of replies; 3+ follow-ups can damage reputation

## Going further

- **Per-segment pitches**: route different industries to different `your_business` variants (e.g. saas vs e-commerce vs agencies)
- **Reply detection + auto-routing**: integrate with Gmail/Outlook trigger, when a positive reply lands, alert sales rep + auto-create CRM contact
- **Auto-A/B subject lines**: generate 3 subject variants, randomly assign to thirds of your batch, learn which converts
- **Sentiment-aware variant**: detect if the target's recent blog/news has been positive (good news = likely receptive) or negative (layoffs = back off) and adjust tone

Custom builds on Fiverr: $100-400 depending on integrations.
