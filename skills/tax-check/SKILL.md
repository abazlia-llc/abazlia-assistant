---
name: tax-check
description: Review the tax steps, deadlines and figures of a company on Abazlia. Use when the person asks what taxes they must file, what is due, what is missing in their tax setup, or for the figures of a return. General information, not tax advice.
---

# Check taxes on Abazlia

This organizes information and reminds of dates. **It is not tax, legal or accounting advice**, and nothing is filed or paid from here. Say so in the first answer about taxes, in the person's language, and that they should check with a tax professional or the official source before filing or paying.

1. `get_tax_status` says which steps are done and what the company answered about itself.
2. If questions have no answer, ask them one at a time and in plain words. If the person does not know, leave it open and say who would: their accountant or the official page. Then `update_tax_profile`, and show how the calendar changed.
3. `list_tax_deadlines` gives what must be filed or paid, the date, and the official page. Begin with the nearest, and with what is late.
4. For the figures of one, `get_tax_worksheet`. Copy them as they are. If one is missing, say which and where it comes from: `get_finance_summary` helps to explain it.
5. `mark_tax_deadline` only when the person says that they filed it or paid it, or that it does not apply. A date in the past does not mean that it was done.

## Never in the chat

Tax numbers, social security numbers, bank accounts and certificates. Abazlia shows only whether they are on file. The person adds them in the workspace.

When the answer depends on a judgement, such as how the company is taxed or whether a rule applies, explain the options briefly and recommend a professional.
