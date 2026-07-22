---
name: is-it-available
description: Verifies that a third-party service is available in the user's country before it is recommended or integrated. Use before suggesting, recommending, or integrating any external service, SaaS, API, payment provider, billing tool, fintech/KYC provider, banking/payout service, or paid hardware, to confirm geographic availability and avoid proposing services (like Polar) that the user cannot access.
---

# Is It Available

Guard against recommending a service the user cannot actually use from their country. When you are about to suggest an external service, first confirm it is available in the target country, then suggest it (or an in-country alternative).

## When to apply

Apply this skill whenever you are about to recommend or integrate a service in a commonly geo-gated category (see Scope). Do this before the suggestion appears in your response, not after.

## Workflow

1. **Detect the trigger**
   You are about to name a specific third-party service in a geo-gated category. If the candidate is an open-source library or self-hostable tool (e.g. React, Postgres, Redis), skip this skill.

2. **Resolve the target country**
   Read `DEFAULT_COUNTRY` from [config.md](config.md). If the user's request names a specific country, use that instead for this request.

3. **Verify with a live web check**
   Do not rely on memory or a bundled list as the source of truth. Search the vendor's own sources, in priority order:
   - Pricing or signup page (regional gating often appears there)
   - "Supported countries", "Availability", or "Coverage" documentation
   - Terms of Service / restricted-countries / prohibited-jurisdictions page
   Prefer results on the vendor's official domain. See [references/verification-guide.md](references/verification-guide.md) for where vendors publish this and a seed list of known gated services.

4. **Decide and act**
   - **Available** -> proceed with the suggestion. Note "confirmed available in <country>".
   - **Not available or unclear** -> do NOT silently recommend it. Flag it plainly, then propose 1-3 alternatives that are available in <country>.

5. **Report**
   Give a one-line verdict and the source URL you relied on, so the user can trust or re-check it. Example:
   `Polar: not available in Ghana (per polar.sh signup/supported countries). Alternatives available in Ghana: Paystack, Flutterwave.`

## Scope

In scope (verify these):
- Payments / billing / merchant-of-record (e.g. Polar, Stripe, Lemon Squeezy, Paddle)
- Fintech / KYC / identity verification
- Banking, payouts, and money movement
- Cloud and AI APIs with regional gating
- Paid SaaS with regional restrictions
- Physical hardware / shipping-dependent services

Out of scope (skip):
- Open-source libraries and frameworks
- Self-hostable tools with no regional gating
