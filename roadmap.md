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
- [ ] Phase 1: SPA shell output is configured at `/index.html` and the four routes remain listed; automated build checks pass, but `dist/client` is absent from the workspace, so static-server route/navigation verification is blocked.