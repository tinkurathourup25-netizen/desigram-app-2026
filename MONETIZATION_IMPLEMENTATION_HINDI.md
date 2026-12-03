# DesiGram कमाई सिस्टम — मॉड्यूल और जरूरी इंटीग्रेशन

यह दस्तावेज़ सभी आवश्यक मॉड्यूल की सूची देता है। ZIP में Creator Dashboard UI और API के सुरक्षित disabled stubs हैं। ये अभी वास्तविक पैसे, विज्ञापन, स्टोरेज quota या payout नहीं चलाते।

## शामिल किए जाने वाले मॉड्यूल
1. **Ads:** feed/video ad placements, provider callbacks, consent और ad-policy checks। विज्ञापन नेटवर्क approval और live credentials के बिना ads revenue शून्य/अनुपलब्ध रहेगा।
2. **Creator eligibility:** followers, public videos और valid views के लक्ष्य। अंतिम गणना server-side हो; client के भेजे counts पर भरोसा न करें।
3. **Creator rewards:** versioned reward rules, eligible period, review/appeal और budget cap। कोई निश्चित कमाई वादा नहीं।
4. **Referral:** unique referral attribution, duplicate-account/fraud checks, reward budget और admin approval। Funded program के बिना reward disabled।
5. **Wallet / ledger:** append-only credit/debit ledger, idempotency keys, reconciliation और audit log। Flutter app कभी balance तय न करे।
6. **Payouts:** provider integration, KYC/age/legal eligibility, adult/guardian and applicable compliance review where required, server-side status callbacks। इस starter में payout चालू नहीं है।
7. **Storage quota:** 2 GiB proposed allowance; actual bytes server/provider से गिने जाएँ; upload से पहले quota check और delete/retention handling लागू हो।
8. **Admin finance:** role-based access, campaign/provider status, budget caps, abuse review, payout reconciliation और immutable audit history।
9. **Server cost report:** actual storage/egress/compute invoices से खर्च import हो; अनुमानित खर्च को वास्तविक bill न दिखाएँ।

## सुझाए गए server-side records
- `creator_profiles`: userId, status, reviewedAt, policyVersion
- `creator_metrics_daily`: userId, date, followerCount, publicVideoCount, validViews, sourceVersion
- `ad_events`: provider, eventId, userId, placement, value, currency, verifiedAt
- `reward_rules`: ruleId, version, activeFrom, eligibilityJson, budgetCap, enabled
- `referrals`: referrerId, referredUserId, attributionStatus, fraudStatus, rewardStatus
- `wallet_ledger`: entryId, userId, type, amountMinor, currency, sourceId, idempotencyKey, createdAt
- `payout_requests`: requestId, userId, amountMinor, currency, providerStatus, reviewedAt
- `storage_usage`: userId, usedBytes, quotaBytes, measuredAt
- `admin_audit`: actorId, action, targetId, reason, createdAt

## जरूरी सुरक्षा नियम
- सभी financial writes authenticated server पर; client से balance या ad earnings स्वीकार न हों।
- Provider webhook signature verify करें; duplicate events रोकने के लिए unique event IDs रखें।
- रकम integer minor units (जैसे paise) में रखें; currency स्पष्ट रखें।
- Creator metrics में bot/duplicate/invalid views filter करें और appeal प्रक्रिया दें।
- Admin endpoints पर role checks, MFA, rate limits और audit log अनिवार्य हों।
- कोई secret/API key Flutter app, ZIP README या public repository में न रखें।
- उम्र, भुगतान और विज्ञापन नियम देश तथा provider के अनुसार लागू होंगे। नाबालिग users को payout/financial account बनाने के निर्देश न दें; आवश्यक होने पर guardian/provider policy का पालन करें।

## इस ZIP की वास्तविक स्थिति
- Creator Dashboard UI: शामिल, status-only।
- API status endpoint और disabled endpoints: शामिल; वे 503 देकर साफ बताते हैं कि integration बाकी है।
- Ads network, actual revenue, creator ledger, referrals, payouts, quota enforcement, admin finance DB: अभी जुड़े नहीं हैं।
- Flutter compile/device test: इस वातावरण में नहीं हुआ।

**निष्कर्ष:** मॉड्यूल की संरचना और सुरक्षित integration contract तैयार है; इसे production earning system समझना गलत होगा। पहले authenticated backend/database, approved ad provider, funded rewards, payout compliance और security testing जोड़नी होगी।
