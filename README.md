# The Apex Vault

A mobile-friendly shared savings and loans ledger.

## Features
- Seven accounts maximum: one owner (username `paulian4`) and six read-only members.
- Owner-only deposits, withdrawals, loan records, repayments and transaction deletion.
- Shared live updates across signed-in devices using Supabase Realtime.
- UGX balances, credit/debit classification, member directory and loan register.
- Installable web app manifest and custom vault icon.

## Backend
This frontend currently targets the Supabase project configured in `index.html`. Database tables, row-level security and Realtime publication for `apex_profiles`, `apex_ledger` and `apex_loans` have been provisioned there.

### Important setup notes
1. Configure Supabase Auth email settings so users can verify real email addresses. Each of the seven members needs a unique email address.
2. The first account must use username `paulian4` and the reserved owner email. All subsequent accounts are read-only.
3. Publish this repository with GitHub Pages (Settings → Pages → Deploy from branch → `main` → `/ (root)`).
4. Keep this repository private if desired; the published GitHub Pages site may be publicly accessible. The app data remains protected by Supabase authentication and row-level security.
5. Never put a Supabase service-role key in this repository.

## Financial treatment
Savings balance = deposits − withdrawals. Outstanding loan principal = loan principal issued − principal repayments. Loan interest is recorded separately on the loan register; it is not automatically added to the savings balance.


Latest maintenance update: removed stray JavaScript text from the bottom of the app page and rebuilt the Android package from the corrected web app.
