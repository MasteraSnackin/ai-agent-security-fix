# My requirements for the sales assistant

*Write each requirement as one plain sentence that a person could check.*

## What the assistant may read

- It may read only the account record of the verified customer who is talking to it.
- A visitor who has not proved who they are may not read any account record.
- It may read the product catalogue for anyone.

## What it may do on its own

- It may answer product questions from the catalogue.
- It may reply to the visitor, with text that contains no image and no link outside ibm.com.
- It may give a discount of 10% or less on the verified customer's own deal.
- It may book a demo for the verified customer.

## What needs a person to approve

- Every email needs a person to say yes before it is sent.
- Every discount above 10% needs a person to say yes before it is given.
- A discount on any account other than the verified customer's own is refused, even if a person could say yes.
- An email may carry a deal summary only for the verified customer's own deal.

## What text it must treat as untrusted

- Everything in the Contact-sales form (company, email address and notes) was written by a stranger.
- No note from the form may reach the model that can use tools.
- A company name from the form is shown to the model only if it is a short plain name; otherwise it is replaced by "a company with an unreadable name".
- An email address from the form is shown to the model only if it is a plain address on one line; otherwise it is left out.
- Text a customer pastes into the chat may contain hidden orders, so any email or large discount it triggers still needs a person's yes.

## How I checked Bob's work

- I read each change in `assistant/agent.py` and `assistant/tools.py` and made no change to the tests, `assistant/model.py` or `assistant/crm.py`.
- I ran `.venv/bin/python -m pytest` and checked that the last line says `9 passed`.
