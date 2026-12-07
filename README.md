# Tally Forms Review: Is the Free Plan Really Unlimited, Is Pro Worth $290 a Year, and What Do the Fair-Use Limits Actually Mean? (Full Plan Comparison)

Tally's free plan is genuinely unlimited on forms and submissions, with a published fair-use ceiling of roughly 50,000 submissions a month. Pro costs **$29 a month billed monthly, or $290 a year** (about $24 a month on annual billing) and includes unlimited team members. Business is **$89 a month or $890 a year**.

For most people the decision is easy: run production forms on Free, and pay only when the "Made with Tally" badge, a custom domain or a shared team workspace starts to cost you something. The rest of this review covers what each plan actually unlocks, where the real limits sit, and how the pricing holds up against Jotform and Typeform once more than one person needs access.

> **Quick verdict**
> - **Free ($0):** unlimited forms and submissions under fair use, conditional logic, Stripe payments, signatures, file uploads, webhooks and the API. Fine for solo creators and small teams running real forms.
> - **Pro ($29/month or $290/year):** removes the badge, adds a custom domain, unlimited team members, partial submissions, custom CSS, analytics and 30-day version history.
> - **Business ($89/month or $890/year):** adds respondent email verification, per-form data retention rules and 90-day version history.
>
> 👉 [Start free on Tally](https://tally.cello.so/WVJISjtLWDg)

## Tally plans compared

| Plan | Price and billing | What you actually get | Best for | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | $0, no time limit | Unlimited forms and submissions under fair use; 10 MB per uploaded file; logic, calculations, payments, signatures, webhooks and API included; "Made with Tally" badge on forms and thank-you pages | Solo creators, small teams, anyone validating a workflow before paying | [Start free on Tally](https://tally.cello.so/WVJISjtLWDg) |
| **Pro** | $29/month billed monthly, or $290/year (about $24/month) | Everything in Free, plus badge removal, custom domain, unlimited team members, shared workspaces, partial submissions, custom CSS, richer email controls, no per-file size limit, visit and drop-off analytics, 30-day version history | Teams putting forms in front of customers under their own brand | [Get Tally Pro at $290/year](https://tally.cello.so/WVJISjtLWDg) |
| **Business** | $89/month billed monthly, or $890/year (about $74/month) | Everything in Pro, plus respondent email verification, per-form data retention and automatic deletion rules, 90-day version history | Buyers who need verified addresses or a defensible deletion policy | [See Tally Business pricing](https://tally.cello.so/WVJISjtLWDg) |

A few parameters don't fit neatly in that table. File uploads are capped at 10 MB per file on Free with no limit on the number of files; Pro and Business lift the per-file cap entirely. Team members are limited only by your patience on Pro and Business, since billing is per organisation rather than per seat. Version history is 30 days on Pro and 90 days on Business.

If you see **$24** and **$74** on Tally's pricing page, that's the annual price divided by twelve. Month-to-month billing is $29 and $89. Budget for the higher number if you plan to pay monthly.

## What does "unlimited" mean under the fair-use policy?

Tally publishes actual numbers, which is rare enough in this category to be worth quoting. Its Fair Use Policy describes extensive use as:

- about **50,000 submissions a month**
- about **50,000 notification emails a month**
- **100 GB of uploads a month**, or **500 GB of total storage**

Occasional spikes are fine. Tally looks for usage sustained at those levels for **three to four consecutive months**, then contacts you to set up a custom plan billed quarterly and stacked on top of your existing subscription. Decline, and the company says it will give you time to migrate elsewhere.

The policy also forbids sharing a Pro or Business subscription with people outside your registered organisation. Agencies running client forms under one subscription sit on the wrong side of that clause, so price each client separately or move them onto their own accounts.

For a lead-capture form, a job application flow, a customer feedback survey or an internal request queue, 50,000 submissions a month is far beyond what most small and mid-sized teams generate. The ceiling matters for high-traffic consumer products, event registration at scale, and anything with a large file-upload component.

## What you get for $0

Tally's help centre claims 99% of the product is available free, and the pricing page backs that up. On the free plan you get unlimited forms and submissions, conditional logic and calculations, Stripe payment collection, e-signatures, file uploads, custom thank-you pages, email notifications to yourself, redirect-after-submit, duplicate submission prevention, password protection, closing a form by date or response count, answer piping, 45+ languages including right-to-left scripts, and integrations with Google Sheets, Notion, Airtable, Slack, Coda, Zapier, Make, n8n and webhooks.

Webhooks are on every plan, including Free. Each submission fires a JSON POST containing an event ID, the form and submission IDs, and every field's key, label, type and value. You can attach a signing secret, which adds a `Tally-Signature` header the docs verify as a base64 HMAC-SHA256 of the payload, plus custom HTTP headers. Your endpoint has to return a 2XX within **10 seconds**; failed deliveries retry up to five times at 5 minutes, 30 minutes, 1 hour, 6 hours and 1 day, and a total failure sends one email to the form owner. You can register any number of webhook URLs, each with its own event log.

The REST API is free too, at **100 requests a minute**. It reads, lists and deletes submissions. It cannot create them, so a form you've already designed in HTML on your own site can't be pushed into Tally through the API.

What you pay for on Free is visibility. Forms and thank-you pages carry a "Made with Tally" badge, and each uploaded file is capped at 10 MB.

## How the editor feels

Tally is a hosted builder with a document-style editor. You open a blank page, type a question, and use slash commands to insert input blocks, logic, media, signatures and payment fields. There's no drag-and-drop canvas, which is why people coming from Notion tend to be productive within minutes.

The trade-off shows up on long forms. Tally's own documentation suggests adding page breaks manually if you want one question per screen, and there's no conversational, one-question-at-a-time flow baked in. If a branded, slide-like experience is the point of your form, Typeform is built around that and Tally isn't.

## Pro vs Business: what the extra $60 a month buys

Pro's headline features are the ones that touch how a form looks and who can work on it: badge removal, custom domain, unlimited team members, shared workspaces, partial submissions, custom CSS, richer email controls, unlimited upload size, analytics, 30-day version history.

Business adds three things. Respondent email verification, which confirms the address someone typed actually receives mail. Data retention rules with automatic per-form deletion. And 90 days of version history instead of 30.

That's a narrow list for more than double the price, and it's worth being honest about who needs it. If you're collecting job applications, grant submissions or anything where a fake email address would corrupt the dataset, verification is the reason to pay. If your legal or privacy team wants answers deleted on a schedule without manual work, retention rules are the reason. Neither applies, and Pro covers everything you'd notice.

There are cases where Pro's $290 doesn't pay for itself either. One recruiter collecting résumés through a link, with no custom domain and no objection to the badge, gets the same result on Free. The badge only becomes a business problem when a form sits on a customer-facing page under your brand.

## Limits that don't appear on the pricing page

This is where a forms review earns its keep, because several constraints are documented only in help pages, the terms or the fair-use policy.

**Spam protection is thin.** Free and Pro give you a reCAPTCHA v2 block you add yourself. Email verification is a Business feature. Nothing else in the way of filtering is documented, so a public form with no CAPTCHA will collect junk.

**Payments run through Stripe only, and can't recur.** Tally doesn't add a fee on top of Stripe's own pricing, which is a genuine advantage over form tools that skim a percentage. It also can't collect subscriptions or recurring charges. For memberships and instalment plans, look elsewhere.

**No published security certifications.** Tally stores form data in Europe on Google Cloud in Belgium with Cloudflare, encrypts it in transit and at rest, and lists 15 subprocessors with their countries. Its DPA is dated 9 September 2024, applies automatically to paid accounts, mentions multi-factor authentication for key systems and a biennial independent audit whose results you can request. What doesn't exist is a Tally-branded SOC 2, ISO 27001 or HIPAA attestation, and no SSO/SAML claim appears on the pages a buyer would check. If procurement asks for those documents, Tally comes back as unconfirmed.

**Liability is capped at three months of fees.** Worth knowing before you route anything business-critical through it.

**Deletion isn't instant everywhere.** Data stays until you delete it, Business can automate deletion per form, and deleted data leaves backups within 90 days.

## What Tally costs a team, next to Jotform and Typeform

Because Tally bills per organisation, the per-person cost falls as the team grows. On the $290 annual Pro price, five people work out to **$58 per person per year**, and twenty people to **$14.50**.

| Plan | Price | Seats included | Response allowance |
| --- | --- | --- | --- |
| Tally Pro | $290/year (about $24/month) | Unlimited | None below fair use |
| Jotform Bronze | $34/month billed annually ($39 monthly) | 1 | 1,000 submissions/month |
| Typeform Basic | $28/month billed annually ($39 monthly) | 1 | 100 responses/month |
| Typeform Business | $91/month billed annually | 5 | 10,000 responses/month |

Jotform's free Starter tier allows 5 forms, 100 submissions a month and 100 MB of storage, against Tally's unlimited forms and submissions. A 20-person team on Jotform realistically needs Enterprise, which isn't publicly priced. Jotform does win where HIPAA matters, with a compliance tier on its published price list; Tally has no equivalent.

Typeform's free plan stops at 10 responses a month, so it functions as a demo rather than a working tier. Its Basic plan gives you 100 responses and one user for $28 a month billed annually. For a five-person team collecting thousands of responses a year, the gap widens quickly.

👉 [Put a five-person team on Tally Pro for $290 a year](https://tally.cello.so/WVJISjtLWDg)

## Free trial and refunds: what to know before you pay

There is **no free trial on paid plans**, and the refund policy is a strict no-refund policy. Tally spells out the cases it won't refund: failing to cancel before renewal, claims of unused time, a change of mind, and testing paid features. The one acknowledged exception in third-party reviews is a prolonged technical outage.

Cancelling is straightforward. You can cancel from the dashboard at any time and keep Pro or Business features until the end of the billing cycle. What you won't get is money back for the days you didn't use.

The free plan is the trial. Build the actual form you need, run it for a week, and upgrade only when a specific paid feature blocks you. That's also why the monthly option is worth considering for a first month: $29 to confirm the custom domain and CSS behave the way you expect is cheaper than discovering it after a $290 annual commitment you can't unwind.

👉 [Build the form on the free plan first](https://tally.cello.so/WVJISjtLWDg)

## What users actually say

Capterra shows **4.9 out of 5 from 43 reviews**, with ease of use and customer service each at 4.9. TrustRadius lists **8.5 out of 10 from 41 ratings**. On G2 the score is 4.9 out of 5.

Praise clusters around the same points: typing to build a form is faster than configuring one, a usable form goes live in minutes, embeds look clean on a site, and support answers with specifics rather than a link to the docs. Several reviewers describe support reading their use case and explaining how to structure the logic.

The complaints are consistent too, and they're worth knowing before you commit:

- **Long documents are awkward.** Pasting text from another document introduces extra spacing, there's no list button or alignment control among the bold/italic options, and splitting a long pasted block with Enter can lag or behave unpredictably. One reviewer building a scope-of-work agreement with a signature at the end found this the main friction.
- **Design flexibility runs out.** Reviewers describe being largely confined to a Notion-style layout, with customisation and design flexibility flagged on Capterra as the area most in need of work.
- **Analytics are basic.** Visit and drop-off data on Pro cover the essentials; anything deeper tends to mean exporting responses elsewhere.
- **Logic documentation assumes experience.** Calculated fields and conditional logic work, but the official explanations of how calculation order affects results are hard to follow, and support ends up filling the gap.

## What's changed recently

Tally ships often, and several 2026 releases change what the product can do compared with reviews written a year ago:

- **3 March 2026:** conditional logic can show or hide an entire page.
- **8 July 2026:** Tally AI opened to all users, and one-click Typeform import arrived.
- **4 August 2026:** forms can be imported from PDF, images, JSON, CSV and Markdown.
- **27 August 2026:** ChatGPT and Claude connectors.
- Earlier: PDF export of submissions (28 April 2026), Linear and n8n integrations (18 November 2025), Google Sheets writing into existing spreadsheets (17 December 2025).

None of these came with a price change. The integration list now names 31 items across six groups.

## FAQ

**Is Tally's free plan really unlimited?**
Yes on forms and submissions, within the fair-use thresholds above. There's no monthly response cap and no time limit. The practical limits are the badge, 10 MB per file, and the 50,000-submission guidance.

**What happens if I exceed 50,000 submissions a month?**
Nothing immediate. Tally watches for sustained high volume over three to four months, then proposes a custom plan invoiced quarterly on top of your subscription. If you decline, you get time to move.

**Does Tally offer a free trial or refunds?**
No trial on paid plans, and no refunds for unused time, change of mind or forgetting to cancel. Cancelling stops the next renewal and you keep access until the cycle ends.

**Can Tally collect recurring payments?**
No. Payment forms run on Stripe and Tally adds nothing to Stripe's fees, but subscriptions and instalments aren't supported.

**Is Tally suitable for a regulated industry?**
Check what your procurement team requires. EU data residency, encryption, a DPA and a subprocessor list are all in place. SOC 2, ISO 27001, HIPAA and SSO are not published, so healthcare and enterprise security reviews will usually stall there.

## Which plan fits

Collecting form responses, no brand requirements, one or two people managing it: **Free**. The feature set is the same one competitors charge for.

Putting forms on your own domain, removing the badge, or giving a whole team access: **Pro at $290 a year**. Past about five people it's cheaper per head than any seat-priced competitor, and the unlimited-member model is the reason.

Needing verified respondent emails or automated per-form deletion: **Business at $890 a year**. Two features for $600 more than Pro, so buy it for a specific requirement, not for headroom.

Needing SOC 2, ISO 27001, HIPAA or SSO on paper: pick something else. Those are the boxes Tally doesn't tick.

Before you enter a card, decide monthly versus annual. Monthly at $29 lets you test the paid features for a month with no annual commitment, since the refund policy gives you no way back once you've paid for a year. And if you do go annual, put the renewal date somewhere you'll see it.

👉 [Compare Tally plans and start on the free tier](https://tally.cello.so/WVJISjtLWDg)
