
# DesiGram Feature Plan

## Phase 1 — UI foundation
- Home feed, story circles, post card and bottom navigation
- Search, create, reels and profile starter screens
- User-supplied logo asset

## Phase 2 — Accounts and social graph
- Firebase Authentication (phone/email/Google as configured)
- User profiles, follow requests/follows, blocks and reports
- Firestore-backed posts, comments, likes and saved posts

## Phase 3 — Media
- Firebase Storage or object storage
- Upload validation, size limits, thumbnails and transcoding
- Video player, adaptive streaming and CDN

## Phase 4 — Trust and safety
- Report queues and human review
- Age-appropriate policies, spam controls and rate limiting
- Copyright ownership declaration and rights-holder takedown process
- Automated matching only through a properly licensed provider

## Phase 5 — Business features
- Ads through an approved ad network
- Creator eligibility based on server-verified metrics and policy checks
- Referral rewards only with a funded budget and anti-fraud controls
- Payout provider integration after legal/compliance review

## Phase 6 — Launch
- Privacy policy, terms, community guidelines, support channel
- Penetration/security review, load testing, backups and monitoring
- Closed testing, staged rollout and store review


## Monetization UI added to source (not production-enabled)
- Creator Dashboard screen with transparent eligibility targets (1,000 followers, 10 public videos, 1,000 valid views). These are proposed targets only and do not guarantee earnings.
- Starter storage allowance displayed as 2 GB. Actual usage tracking and upload enforcement must be implemented server-side; the app does not currently enforce this quota.
- Ads, creator earnings/payouts and referral rewards are shown as not configured. No fake balances or guaranteed rewards are displayed.

## Required before real monetization
- Integrate an approved ad provider and follow its age, consent, privacy and app-store rules.
- Build an authenticated server-side ledger for valid views, fraud checks, revenue attribution and creator eligibility. Never trust client-submitted counters.
- Implement server-side storage metering, per-user quota enforcement, cleanup and backup policies.
- Referral rewards require a funded budget, anti-abuse controls and clear terms.
- Any payout feature requires legal/compliance review and an authorized provider; do not collect payment secrets in the app.
- This project currently has no live ad account, payout provider, real earnings ledger, or server-verified creator metrics.
