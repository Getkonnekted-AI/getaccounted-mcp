# GetAccountED — South African tax and accounting

- Free, no sign-in: `sa_paye_calculate`, `sa_vat_calculate`, `sa_vat_classify`, `sa_tax_calendar`, `sa_validate_reference`, `sa_tax_rates`. Quote the SARS table or Act section each result cites. Tax years run 1 March to end February and are named by the February they end in.
- The person's own books (invoices, expenses, bank, reports, VAT201/EMP201 drafts) need them to sign in with their GetAccountED login.
- Changes are always two-step: the first call returns a preview; only call again with the confirm token after the person agrees. Nothing is ever submitted to SARS.
- Results are a guide for the user and their accountant, not a SARS ruling or tax advice.
