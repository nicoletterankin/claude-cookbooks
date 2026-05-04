# Subscription Audit — May 4, 2026

**For:** Nicolette Rankin (`nicoletterankin@gmail.com`)
**Auditor:** Claude (via Gmail MCP + Vercel MCP)
**Method:** Read-only audit of Gmail billing trail (last 365 days for named vendors, last 60–90 days for everything else) + direct Vercel API check. **No bank access** — see "What I could not check" below.

---

## TL;DR

| Vendor | You said | Reality | Bleeding now? |
|---|---|---|---|
| **Unity Pro** | "cancelled" | **NOT cancelled.** Billed every month Dec → Apr despite 3 support tickets | **YES — $X/mo, last invoice Apr 21** |
| **HeyGen** | "cancelled" | Cancelled + $148 wrong-charge refunded Apr 23 (verify refund posted) | Mostly resolved, see action |
| **Vercel** | "cancelled" | **NOT cancelled.** Two teams still being billed; payments failing daily as of today | **YES — ~$45/mo across 2 teams** |
| **Google AI** | "cancelled" | **VERY ACTIVE.** You upgraded to AI Ultra **YESTERDAY** ($249.99/mo). Plus a duplicate AI Pro plan still attached | **YES — $270+/mo from AI alone** |

**Estimated active monthly burn from these 4 alone: ~$340+/month** (Unity invoice amount unverified — see "what I couldn't open").

Plus other items I found you didn't mention: Hedra ($?/mo recurring), AppleCare+ Theft & Loss (renews monthly), Google Workspace Business Plus for curiouskelly.com (currently failing), and a $40 duplicate-day charge from PropertyRecord.com that looks like an accident.

---

## 1. Unity Pro — STILL ACTIVE ✗

**Org:** `curiouskelly_com` · **Customer ID:** 11864503 · **Plan:** Unity Pro

### Timeline (from Gmail evidence)

| Date | Event |
|---|---|
| 2025-11-20 | Started 30-day Unity Pro free trial |
| 2025-12-19 | "Free trial expires in 1 day" warning — *no action taken* |
| 2025-12-20 | Trial converted: **"Your Unity Pro subscription is successfully renewed"** |
| 2025-12-21 | Invoice INZ02565966 |
| 2026-01-21 | Invoice INZ02614571 |
| 2026-02-21 | Invoice INZ02706179 |
| **2026-03-01** | **You emailed billing+support to cancel** → ticket #3058398 (note: `billing@unity3d.com` bounced — address dead) |
| 2026-03-07 | Ticket #3058398 marked "resolved" by Bruce — but no cancellation confirmation issued |
| 2026-03-21 | **Invoice INZ02756908** — billed anyway |
| **2026-04-12** | **You escalated** with new ticket #3191525 marked URGENT |
| 2026-04-14 | You opened a 3rd ticket #3217691 to confirm ownership of `hello@curiouskelly.com` |
| 2026-04-20 | Ticket #3191525 marked "resolved" by Azrael |
| **2026-04-21** | **Invoice INZ02773956** — billed AGAIN, 1 day after ticket "resolved" |

### Verdict
Unity has billed you 5 consecutive months and has not provided a cancellation confirmation despite 3 support tickets. The "resolved" status on the tickets is meaningless — they closed the ticket, not the account.

### What you must do
1. **Open Unity dashboard yourself**: https://id.unity.com/account/edit → Organization `curiouskelly_com` → Subscriptions → confirm subscription is gone
2. If it's still listed, click **Cancel/Downgrade to Personal** there (NOT through support email — that's clearly not working)
3. **Dispute the April 21 charge** with your card issuer (Visa ending in whichever card Unity uses) on grounds that you have written cancellation requests dating back to March 1
4. **Open the actual invoice PDFs** for INZ02773956 to see the dollar amount — I can read email metadata but not PDF attachments. You should also know the seat count being billed (the org shows you assigning a seat to yourself on Nov 20)

---

## 2. HeyGen — CANCELLED + REFUNDED ✓ (verify refund landed)

### Timeline

| Date | Event |
|---|---|
| 2026-04-04 | "Your HeyGen Subscription cancellation confirmed" — account active until Apr 28 |
| 2026-04-22 | **Wrongly charged $148.00** (LiveAvatar Essential $99 + Custom Avatar $49), receipt #2411-5636 |
| 2026-04-23 | You emailed support → support replied **"We've issued your refund ($148) and immediate cancelation"** within 30 minutes |
| 2026-04-24 → 04-29 | Daily "Your video is ready!" emails continue (likely free-tier access OR a second account on `hello@ilearn.how` — the HeyGen Hackathon promo went to both addresses) |

### Verdict
Subscription itself is confirmed cancelled twice. The refund was promised but takes 5–10 business days to post to your bank.

### What you must do
1. **Check your bank statement** for a $148.00 credit from HeyGen / Stripe between April 24 and May 7. If it's not there by May 7, reply to that thread and follow up.
2. **Investigate the second HeyGen account** at `hello@ilearn.how` — the Apr 29 hackathon email went to both your addresses, suggesting two separate HeyGen accounts. Log into HeyGen with `hello@ilearn.how` and verify it has no paid plan.

---

## 3. Vercel — NOT CANCELLED ✗ (two teams, both bleeding)

I queried Vercel directly via API. You have **two teams**, both being billed:

### Team A: `curiouskelly` (team_5qyhUOWPq0DFwOyZKhmimDBm)
- **Projects: 0** — verified directly via Vercel API
- Still being billed **$20.00/month** (Pro plan)
- Card ending 2017 has been declined daily since **April 21, 2026**
- Most recent failure: **today, May 4, 2026 at 12:55 UTC**
- This is pure waste — paying for a Pro tier that hosts nothing

### Team B: `Lotd` (team_UllshnsdJY8EDLsiuEGTOAfC)
- **Projects: 10** (mostly v0-generated): `v0-the-dl`, `will-app`, `v0-mac-os-simulator`, `v0-curious-kelly-app`, `vercel-ai-gateway-embeddings-demo`, `v0-brillance-saa-s-landing-page`, `vercel-ai-gateway-demo`, `curious-kelly`, `daily-lesson-marketing`, `curiouskelly`
- Being billed **$25.41/month** for the Supabase integration on this team
- Same card declined since **April 24, 2026**

### Last successful Vercel charges (before declines started)
Receipts #2776-6164 (Apr 1), #2603-9357 (Mar 24), #2153-6323 (Mar 20), and ~25 other small charges in February — pattern suggests usage-based billing on top of the monthly subscriptions.

### Verdict
"Letting payments fail" is **not** the same as cancelling. Vercel will eventually suspend service and may send the unpaid balance to collections. The subscription itself is still on the books.

### What you must do
1. **Cancel `curiouskelly` team's Pro plan immediately** — it has zero projects: https://vercel.com/teams/curiouskelly/~/settings/billing → "Downgrade to Hobby" or delete the team
2. **Decide on `Lotd` team's Supabase integration** — review the 10 projects: https://vercel.com/dashboard?teamSlug=lotd. If you don't actively use any of them, delete the team. If you do, at minimum disconnect the Supabase integration: https://vercel.com/teams/lotd/~/integrations
3. **Update billing card or downgrade** so Vercel stops sending daily failure emails

---

## 4. Google AI — VERY ACTIVE (you upgraded yesterday) ✗

This is the most expensive misunderstanding. You have **stacked Google AI subscriptions**, not a cancellation:

### A. Google AI Ultra (most expensive — currently full price)
| Date | Event |
|---|---|
| 2026-01-17 | Subscribed at intro price **$124.99/mo** for 3 months, then **$249.99/mo** from Apr 18 |
| 2026-04-11 | "Intro price ends Apr 18" reminder |
| 2026-04-18 | First full-price charge: **$249.99** |
| **2026-05-03 (yesterday)** | "You updated your subscription to Google LLC" + "Explore your new Google AI Ultra plan" — **you changed the plan yesterday, didn't cancel it** |

### B. Google AI Pro / Premium 2 TB (duplicate)
| Date | Event |
|---|---|
| 2026-01-17 | Subscribed at $9.99/mo for 2 months, then $19.99/mo from Mar 18 |
| 2026-04-03 | Google warning: **"You need to cancel your Premium 2 TB plan — Avoid being charged twice. Cancel by 05/18/2026"** |

You have **two weeks** to kill the duplicate.

### C. Google Cloud / Gemini API (variable usage billing)
Charges to Visa ending 2017:
- Dec 17: $100.00
- Jan 1: $18.51
- Feb 1: $59.68 + $42.19 = $101.87
- Mar 1: $40.04 + $2.63 = $42.67
- Plus Apr 1 onwards (small cents-level Cloud usage, ongoing)

### D. Google Workspace Business Plus for `curiouskelly.com`
- 2026-05-01: **"Payment failure: Google Workspace Business Plus"** — same problem as Vercel, failing-payments-but-not-cancelled. (Note: Business **Standard** was suspended Sep 2025 and auto-cancelled Nov 27, 2025 — but you appear to have a separate Business **Plus** plan that's now failing.)

### Verdict
You haven't cancelled Google AI — you literally upgraded yesterday. Combined Google AI commitment is **~$270/month** before Cloud usage.

### What you must do (in priority order)
1. **Before May 18**: cancel duplicate AI Pro/Premium 2 TB plan: https://one.google.com/u/0/settings (or via Google Play → Subscriptions on iOS, since both purchases came through Google Play)
2. **Decide on AI Ultra**: do you actually use $249.99/mo of Gemini features? If no, cancel: same URL. (Cancelling stops auto-renewal; you keep access through end of paid period.)
3. **Cancel Google Workspace Business Plus for curiouskelly.com**: https://admin.google.com → Billing → Subscriptions → cancel before they suspend it (avoids a re-activation fee later)
4. **Review Google Cloud project**: payment ID `4619-8451-6956`. Open https://console.cloud.google.com/billing → identify which project is generating the charges → if it's nothing important, delete the project to stop usage billing

---

## 5. Other recurring spend you did not mention

### PropertyRecord.com — likely accidental duplicate ⚠️
On Visa ending 2017:
- **Apr 19, 2026** at 03:49 UTC: $7 + $18 + $15 = **$40.00** (PDF Reports + Deeds + Comprehensive Report upgrade)
- **Apr 20, 2026** at 06:44 UTC: $7 + $18 + $15 = **$40.00 — same exact items, ~27 hours later**

Looks like a double-charge or accidental re-purchase. Property report was for `20771 Big Rock Drive, Malibu, CA 90265`. Recommend disputing the second $40 charge or contacting PropertyRecord.com support for a refund. They send daily marketing emails — may also be an active "membership" account, check https://www.propertyrecord.com/account.

### Hedra Inc. — undisclosed monthly recurring
- Receipt 2026-03-21 #2564-4115
- Receipt 2026-04-21 #2476-3670
Same Stripe account, same monthly cadence. This is another AI video-generation tool (similar to HeyGen). You didn't mention it — recommend you decide whether to keep. Manage at: https://www.hedra.com/account/billing

### Apple — multiple recurring
- AppleCare+ with Theft & Loss renewing 2026-04-29 (visible in receipt subject)
- iCloud storage (receipt 2026-04-25)
- Various App Store purchases (Minecraft, etc. on Apr 25)
Manage subscriptions on iPhone: Settings → [your name] → Subscriptions, or https://apps.apple.com/account/subscriptions

### Anthropic API — usage-based, not subscription
~30 small receipts on Apr 9, 2026 alone. This is pay-as-you-go API usage from your own apps, not a subscription. Only "cancellable" by stopping whatever app is making the API calls. Worth checking your https://console.anthropic.com usage dashboard if you don't recognize the activity.

### GFiber — failed payment Apr 15
$100/month home internet on Visa ending **3522** (different card than the Visa 2017 used everywhere else). Apr 15 had a payment failure. You should resolve that before they cut service — but this isn't a "cancel" target.

### Verizon Wireless — standard mobile bill (Apr 28)
Not a target for cancellation.

---

## 6. What I could NOT check (and what to do about it)

| Item | Why I can't | How you (or a follow-up) can |
|---|---|---|
| Your bank account | No banking MCP exists in this environment, and banks don't expose "let an AI log in for me" APIs | Export the last 90 days of transactions from your bank as CSV, drop the file in this repo, and I'll parse it. Recurring debits that don't show up in email above will surface there. |
| Click "cancel" buttons at Unity / HeyGen / Vercel / Google | These vendors don't expose subscription-cancellation APIs to third parties; the cancel button lives behind your login + 2FA | The action lists in §1–§4 above tell you exactly which URL to click |
| Verify the HeyGen $148 refund posted | I can read your email but not your bank statement | Check the Visa 2017 statement after May 7 |
| Open invoice PDFs to see exact dollar amounts | The Gmail tool returns email body text, not PDF attachments | Open the invoices in Gmail directly; the relevant invoice numbers are listed in §1 |
| Two cards involved | Visa **2017** (Vercel, Google, Unity, Hedra, HeyGen, PropertyRecord, AppleCare) and Visa **3522** (GFiber). I can see the last-4 from receipts but not which physical card these are on your end | When disputing/cancelling, you may need both card numbers — bank app is fastest |

---

## 7. Recommended action order (by money saved per minute spent)

1. **5 min — Cancel duplicate Google AI Pro / Premium 2 TB** (saves $19.99/mo, hard deadline May 18)
2. **5 min — Cancel `curiouskelly` Vercel team** (saves $20/mo, zero downside since 0 projects)
3. **10 min — Cancel Google Workspace Business Plus for curiouskelly.com** (avoid suspension fee)
4. **15 min — Phone Unity** (escalate cancellation; also dispute Apr 21 charge with Visa — you have 60-day window)
5. **15 min — Decide on Google AI Ultra** ($249.99/mo — biggest single line item; if you don't use $250 of value, cancel)
6. **10 min — Decide on Vercel `Lotd` Supabase integration** (review the 10 projects, kill what you don't use; saves ~$25/mo if disconnected)
7. **5 min — Dispute PropertyRecord.com duplicate $40 charge**
8. **5 min — Verify HeyGen $148 refund posted by May 7**
9. **5 min — Resolve GFiber payment failure** (not a cancel — just a card update)
10. **10 min — Decide on Hedra subscription** (review your usage at hedra.com)

**Estimated savings if you do all of #1, #2, #3, #5, #6: ~$315/month = $3,780/year**, plus whatever Unity is charging (likely $50–$100/month = another $600–$1,200/year recoverable via dispute).

---

## 8. How to verify this audit later

After you cancel things, re-run the same Gmail searches I used. They're documented at the top of `/root/.claude/plans/i-need-you-to-synchronous-bunny.md`. A "successfully cancelled" subscription will show:
- A cancellation confirmation email from the vendor, AND
- No further renewal/receipt emails after that date

If you re-run this audit in 30 days and an item still shows new charges, the cancellation didn't take — escalate (phone or chargeback) before letting another month go by.
