# Account signup and login
- [x] Add signup, login, email-code verification, and sign-out.
- [x] Store names with private profile access.
- [ ] Verify visible-code email delivery (earlier task; awaits sender-domain configuration).

# Rewarded credit system
- [x] Finish test-ad setup requested November 9.
- [x] Add Credits beside Chat with balance, reward status, and history.
- [x] Enforce credits for AI answers and persist guest/account balances.
- [x] Integrate Android rewarded test ads and signed reward verification.
- [x] Recheck credit rules, security, chat, refunds, and mobile layout (17 tests passed; guest and signed-in flows checked).
- [ ] Activate live ads (awaits real AdMob application/rewarded IDs, published callback configuration, and Android-device ad/consent testing; see ADS_SETUP.md).

# Android local frontend
- [ ] Phase 1: The one fresh production build created `/index.html` and its JS/CSS/font assets; client-side navigation works for all four routes, but prerender skipped `/library`, `/auth`, and `/signup` (max redirects), so direct loads and refresh return 404 on a plain static server.
- [ ] Phase 2: Not started. Android APK generation is unavailable in this environment (Java/JDK and Android SDK are missing); disabling the remote URL also needs Cloud API routing first because AI, speech, and credit calls are relative to the app origin.