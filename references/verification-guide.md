# Verification guide

Detailed reference for confirming a service's geographic availability. The web check is always the source of truth; everything below is guidance.

## Where vendors publish availability

Check these, roughly in order of reliability:

1. **Pricing / signup page** - country selectors, "not available in your region" notices, and currency options reveal gating fast.
2. **"Supported countries" / "Availability" / "Coverage" docs** - many vendors keep an explicit country list in their help center or docs.
3. **Terms of Service / restricted-countries / prohibited-jurisdictions** - the negative list (where the service is NOT offered).
4. **Onboarding / KYC requirements** - payment and fintech services often require a local bank account, tax ID, or registered business in a supported country.
5. **Community signals (last resort)** - forum/issue threads confirming a country works, when official docs are silent.

## Good search queries

- `<service> supported countries`
- `<service> available in <country>`
- `<service> pricing <country>`
- `site:<vendor-domain> countries`

## Seed list of commonly geo-gated services

Hints only - always web-verify, since availability changes.

| Service | Category | Common gotcha |
|---------|----------|---------------|
| Polar | Payments / merchant-of-record | Limited seller/creator country support; motivating example for this skill |
| Stripe | Payments | Full accounts limited to a specific supported-country list |
| Lemon Squeezy / Paddle | Merchant-of-record billing | Seller onboarding restricted by country |
| PayPal payouts | Money movement | Sending vs receiving support varies by country |
| Plaid | Fintech / bank linking | Coverage concentrated in specific regions |
| Wise / Mercury | Banking | Account eligibility depends on residency/registration |
| Some AI / cloud APIs | AI / cloud | Regional rollout or sanctioned-country blocks |

## Finding in-country alternatives

When a service is unavailable, search for a local equivalent:

- `<category> available in <country>` (e.g. `payment gateway available in Ghana`)
- Prefer providers headquartered in or explicitly supporting the region.
- For payments in Africa, common in-country options include Paystack and Flutterwave - still web-verify for the specific country.
- Present 1-3 alternatives with a one-line note on why each fits the country.
