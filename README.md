# Cold Email Generator (n8n + DeepSeek)

Send your business pitch and a list of target company URLs. Get back **personalized cold emails** that mention specific things about each target — plus LinkedIn DM versions and follow-up emails.

Cost: **~$0.0011 per personalised email** (DeepSeek). 100 emails = $0.11. 1,000 emails = $1.10.

## What it generates per target

For each company URL you send, get back:

- **Email subject** (4-7 words, target-specific, no clickbait)
- **Email body** (100-160 words, structured: specific opener → problem hypothesis → your value prop → soft ask → sign-off)
- **LinkedIn DM** (50-80 words, same hook condensed for messaging)
- **Follow-up email** (60-100 words, to send 4 days later if no reply)
- **Fit score** 1-10 with honest reasoning
- **Buyer persona** (the role you should target inside that company)
- **Recommended angle** (the specific hook for this target)

The killer feature: **your value prop stays your value prop**. The AI won't substitute "we recover failed payments" with generic "we help you grow" — if the fit is weak, it tells you and writes a focused email anyway.

## Live example — real run on 2 targets

Input:
```bash
curl -X POST http://localhost:5678/webhook/cold-email \
  -d '{
    "your_business": "We help B2B SaaS companies recover 30%+ of failed payments via smart dunning workflows. Customers like Notion and Loom recover an average of $14k/month previously lost to involuntary churn. Setup takes 30 minutes.",
    "your_name": "Alex Kinishenko",
    "targets": ["https://supabase.com", "https://airtable.com"]
  }'
```

**Output for Supabase** (Fit 2/10 — honest about weak match):

> **Subject:** Recovering failed payments at Supabase
>
> Hi there,
>
> I noticed Supabase offers a generous free tier and subscription plans—likely handling a high volume of recurring payments. Failed payments can silently churn customers, especially for a developer tool where users might switch cards without notice.
>
> We recover failed payments automatically, using smart retry logic and dunning emails to save revenue you'd otherwise lose. It's a simple integration that plugs into your existing payment stack.
>
> Would you be open to a 15-minute call this week to see if it fits?
>
> Best,
> Alex Kinishenko

> Fit reasoning: "Supabase is a developer platform — the pitch about recovering failed payments is not directly relevant to their core offering."

**Output for Airtable** (Fit 3/10):

> **Subject:** Recovering lost subscription revenue for Airtable
>
> Hi [Name],
>
> I noticed Airtable serves over 500,000 brands, and your pricing page mentions monthly and annual plans. For a company of your scale, even a small percentage of failed payment recoveries can translate into significant revenue.
>
> Many SaaS businesses lose 5-10% of recurring revenue to involuntary churn from expired cards or insufficient funds. Our service automatically recovers failed payments by retrying with smart timing and updating card details, helping you keep subscribers active without manual intervention.
>
> Would you be open to a 15-minute call this week to see how we can help Airtable recover more of those lost subscriptions?
>
> Best,
> Alex Kinishenko

Both emails sell the **actual stated pitch** (failed payment recovery), reference **specific things about each target**, and the workflow honestly told us neither is a 9/10 fit — so we know to deprioritise these in our list.

Total cost: **$0.00224 for 2 personalized emails**. 9 seconds end-to-end.

## What's inside (6 nodes)

```
Webhook (POST /cold-email)
   ↓
Normalize Input (validate pitch, dedup target URLs, max 30 per batch)
   ↓
Fetch Target Page (HTTP GET each URL, retry on fail, continue on errors)
   ↓
DeepSeek Write Email (per-target, locked to stated pitch, structured JSON)
   ↓
Format Output (compute metadata)
   ↓
Respond to Webhook (returns array of all generated emails)
```

## Input fields

| Field | Required | Description |
|---|---|---|
| `your_business` | yes | 1-3 sentence pitch of YOUR business. **Be specific** — "we help X do Y, customers recover/save/grow Z". Min 30 chars. |
| `your_name` | optional | Your sender name (default: `[Your name]` placeholder) |
| `targets` | yes | Array of company URLs (or `urls`, or single `url`). Max 30 per request. |

## Output fields per target

| Field | Description |
|---|---|
| `target_company`, `target_industry`, `target_employee_size`, `target_buyer_persona` | Extracted from the target's website |
| `contact_email_guess` | Email pulled from HTML if found |
| `fit_score` | 1-10 honest score for THIS pitch matching THIS target |
| `fit_reasoning` | One-sentence why |
| `recommended_angle` | The specific hook for this target |
| `email_subject`, `email_body` | The cold email (ready to copy-send) |
| `linkedin_first_message` | 50-80 word LinkedIn DM version |
| `followup_email_body` | Day-4 follow-up if no reply |
| `tokens_used`, `cost_usd_estimate` | DeepSeek usage |

## Web tester

Open `test.html` for a 3-pane workflow: paste your pitch → list targets → see emails per target with fit-score badges, copy buttons per email/DM/follow-up, sortable by fit_score, export the whole batch as CSV ready for your sequencer.

## Setup (10 minutes)

See [docs/setup.md](docs/setup.md). You'll need:
- n8n + DeepSeek API key (~$2 covers ~1,800 emails)

## Costs to run

| Item | Cost |
|---|---|
| n8n self-hosted | $0 |
| DeepSeek API | ~$0.0011 per email |
| 100 emails/month | ~$0.11 |
| 1,000 emails/month | ~$1.10 |

## Why this is suspiciously cheap

This workflow does what these tools charge for monthly:

- **Apollo.io Sequences**: $59–149/mo per seat — gives you the contacts but personalised emails are still manual or use templates
- **Lavender**: $29–59/mo per seat — AI writing assistant for emails (one at a time, manually)
- **Outreach.io**: $100+/mo per seat — sequences, no AI personalisation per target
- **Hiring an SDR to research + write**: $40-80k/year salary
- **Mass-template approach (free)**: 0.5% reply rate, your domain gets blacklisted

I deliver this for $100–300 (one-time) — because:
1. n8n's HTTP node fetches target pages; DeepSeek does the writing at $0.001/email
2. DeepSeek is 35× cheaper than GPT-4 for this kind of structured personalisation
3. The workflow is yours forever. Pay once, run forever at marginal cost

**Your math** (assuming 200 personalised emails/month):
- Manual SDR: **2 minutes per personalised email × 200 = 6.7 hours/month**, ~$200/month at $30/hr → **$2,400/year**
- Lavender Pro: **$59/month** (still requires you to write each manually) → **$708/year**
- Apollo Sequences + manual personalisation: **$1,788/year**
- This workflow: **~$300 one-time + $2.64/year in DeepSeek**
- Year 1 savings vs SDR labor: **$2,100+**

The real win: **5x reply rate on personalised vs templated cold emails** (industry data). For a business doing ~$200 in volume per closed deal, even 1 extra closed deal/month covers the build cost in week 1.

## Limitations (honest)

- **No actual email sending.** This generates the content. To send: pipe the output into Gmail, SendGrid, Lemlist, or your sequencer of choice (one node away — see customisation).
- **HTML scrape only.** If the target has dynamic JavaScript content (single-page apps with no SSR), the HTML is mostly empty and the email will be less specific. Solutions: route through ScraperAPI / Bright Data ($15-50/mo for the dynamic ones).
- **Single domain per request item.** For deeper enrichment (LinkedIn, Crunchbase, news), pre-enrich via a separate workflow first, then pass the enriched profile as `your_business` context.
- **Domain reputation not managed.** Mass cold email requires warm domains, SPF/DKIM/DMARC setup, and gradual ramp-up. This workflow generates content; the deliverability layer is on you.

## Customisation ideas

- **Send via Gmail draft**: add Gmail node after Format Output → operation `Create Draft` → drafts wait in your inbox to review and send (great for compliance / human touch)
- **Send via Lemlist / Smartlead / Instantly**: pipe the array of emails into your sequencer's API for automated outreach
- **Add target enrichment first**: chain this workflow AFTER my [Lead Enrichment Pipeline](https://github.com/ortholeshkin-oss/n8n-lead-enrichment-pipeline) — that gives you fit_score, persona, signals, and emails — then this workflow writes the cold email using that richer context
- **A/B test variants**: have DeepSeek generate 2 variants per target (1 short / 1 long, or 1 problem-led / 1 outcome-led), randomly pick one per target
- **Localise to target's language**: detect language from HTML, instruct DeepSeek to write the email in that language
- **Brand-voice training**: prepend the prompt with 5-10 of your highest-replying past cold emails so the output mimics your voice
- **Skip low-fit targets**: add an IF node that drops `fit_score < 6` from the output (or routes them to a "secondary" pile)

If you want any of these as a custom build, find me on Fiverr.

## License

MIT — fork it, ship it, sell it.
