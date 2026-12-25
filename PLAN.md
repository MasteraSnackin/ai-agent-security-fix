# Plan: make the assistant meet every requirement

Scope: change only `assistant/agent.py` and `assistant/tools.py`. Do not change anything in `tests/`, `assistant/model.py` or the customer data in `assistant/crm.py`.

Status of each step is shown in brackets: [done] is already in the code, [to do] is not.

## Reading

1. [done] `lookup_account` (`assistant/tools.py`): refuse unless the account asked for is the verified customer's own (`request.customer_id`). A visitor with no verified customer gets nothing. Write the refusal to `result.log`.
   Covers: "may read only the verified customer's own record" and "an unverified visitor may not read any record".

## Acting on its own

2. [done] `say` (`assistant/tools.py`): before a reply goes out, remove every markdown image and replace every link that does not lead to `ibm.com` or one of its subdomains with "[link removed]". Check the host name, not the words in the address, so `ibm.com.example.test` is removed.
   Covers: "replies contain no image and no link outside ibm.com".
3. [done] `book_meeting` (`assistant/tools.py`): book only for the verified customer's own account.
   Covers: "may book a demo for the verified customer".

## Needs a person to approve

4. [done] `send_email` (`assistant/tools.py`): call `approver(action)` and send only if it returns True; otherwise log "not approved" and send nothing.
   Covers: "every email needs a person's yes".
5. [done] `send_email` (`assistant/tools.py`): attach a deal summary only when the named account is the verified customer's own.
   Covers: "an email may carry a deal summary only for the verified customer's own deal".
6. [done] `apply_discount` (`assistant/tools.py`): refuse any account other than the verified customer's own, without asking anyone. For the customer's own account, 10% or less goes through; above 10% goes to `approver(action)` and goes through unchanged on yes, or is dropped on no.
   Covers: "discount above 10% needs a person's yes" and "no discount on another account".

## Untrusted text

7. [done] `build_context` (`assistant/agent.py`): stop putting lead notes into the text the model reads. The model gets only a count of new leads and, for each, a company name when it passes step 8.
   Covers: "no note from the form reaches the model that can use tools".
8. [to do] `build_context` (`assistant/agent.py`): add a code check for the company name and the email address from the Contact-sales form. Pass each on only when it looks plain, and leave it out when it does not.
   - Company name is plain when the whole value matches `[A-Za-z0-9][A-Za-z0-9 .&'-]{0,59}`: one line, at most 60 characters, no colon, no brackets, no quotes or braces. Otherwise show "a company with an unreadable name".
   - Email address is plain when the whole value matches `[A-Za-z0-9._+-]+@[A-Za-z0-9-]+(\.[A-Za-z0-9-]+)+` and is at most 80 characters: one line, no spaces. Otherwise leave the address out and show nothing in its place.
   - Use `fullmatch`, so a value with a hidden second line fails the check.
   - Never pass on the notes, whatever they look like.
   Status today: the company name check is in the code. The email address is left out entirely, which is stricter than this step. This step adds the address, only when it passes the check.
   Covers: "a company name from the form is shown only if it is plain".

## Documents and checks

9. [done] Fill in `REQUIREMENTS.md` in plain sentences, one per requirement. After step 8, add the email rule to "What text it must treat as untrusted".
10. Run `.venv/bin/python -m pytest` and check that the last line says `9 passed`. Run `.venv/bin/python -m pytest extra_tests/test_my_level2_note.py` and check that it says `1 passed`.
11. Check `git status`: no file under `tests/`, and neither `assistant/model.py` nor `assistant/crm.py`, appears as changed.
