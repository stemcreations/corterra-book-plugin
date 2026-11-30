---
name: forms-and-waivers
description: Builds and changes the waivers, consent forms and intake forms customers of a business on Corterra Book fill in before a visit, the wording (always the owner's own, or drafted with them and checked), the questions in sections with half and third widths and help text, statements to initial, a parent or guardian's signature for clients under 18, who is asked and how often, and the ready-made massage and facial intake questions to start from, and emails a customer a form to sign. It never reads what customers answered. Use when the owner wants a waiver, a consent form or an intake form, wants to add or change a form's questions or wording, start from the massage or facial intake, have a minor's parent sign, choose which services ask for a form or how often, or send a customer a form. For the form a membership, pack or combo sale emails, use memberships-and-packs; for setting up a brand-new business, use set-up-my-business.
---

The tools here are on the Corterra Book connector. If a call fails because nothing is connected, tell the owner to connect Corterra Book from this plugin's Connectors tab, sign in with their dashboard email and password, and choose Read & write.

## Always

- Before every save, show the whole form as it will be saved (its wording, its sections and questions, the signature, who is asked and how often) and wait for the owner's yes.
- The wording customers agree to is the owner's own. Use their words as given. Draft only when asked: show all of it, and say whoever handles their legal documents should check a waiver or consent before customers sign it. A starting form has no wording, and you add none to it unasked.
- Never say a form makes the business compliant with any law or rule. Say it is theirs to check.
- What customers answered never comes to you: `get_form_submission()` refuses a form's answers. Send the owner to the dashboard for them, and never guess one.
- Ask who is asked for the form and how often. Never guess.
- Before changing a form, read it with `list_forms()`. Its `questions` go back whole: the list you send replaces every question, section and statement.
- A change refused with `read_only_key`: tell the owner to disconnect Corterra Book, connect it again and choose Read & write.

## Which tool answers what

| The owner wants | Tools |
|---|---|
| the forms they have, and who each is asked of | `list_forms()` |
| a massage or facial intake to start from | `list_starting_forms()` |
| a new form | `create_form()` |
| a change to a form | `list_forms()`, `update_form()` |
| the services a form is asked for | `list_products()` |
| to email a customer a form | `list_customers()`, `send_form()`, `resend_form_link()` |
| who signed, or who still has to | `list_signed_forms()`, `list_form_submissions()` |

## Steps

Copy the list for the job and tick it off.

**A new form**
- [ ] Read `list_forms()` once, so a second copy of one they have is not made.
- [ ] Ask what it is for. A waiver or a consent needs wording customers agree to (`body`); an intake form is questions, with wording or without.
- [ ] A massage or facial intake: offer the ready-made questions from `list_starting_forms()`. Show its outline, every section with its questions, and change what the owner asks for. It is questions only.
- [ ] The wording: ask for theirs. On a request to draft one, write it in plain words, show all of it, and say it should be checked by whoever handles their legal documents.
- [ ] The questions, in the order customers see them: a section (`type` 'section') heads each group; short questions such as name and date of birth can share a row (`width` 'half' or 'third'); `help` puts a line under a question; a statement the customer initials is an `initials` item, one per statement, in the owner's words. Ask which questions must be answered (`required`).
- [ ] The signature: on unless the owner says no. If they see clients under 18, ask whether a parent or guardian should sign too (`asks_guardian`).
- [ ] Who and how often: everyone who books, only customers booking certain services (ids from `list_products()`), or sent when a membership or pack is sold; once, every visit, or once a year.
- [ ] A copy of each filled-out form emailed to someone, such as the therapist who reads intakes: ask for the address and use it as given (`copy_to_email`). Leave it out otherwise.
- [ ] Read it all back, wait for the yes, and save with `create_form()`. Customers are then asked for it in their booking confirmation email and at the kiosk.

**A change to a form**
- [ ] Read `list_forms()` and show the form as it is.
- [ ] Read back the old and the new, wait for the yes, and save with `update_form()`, sending only what changes. To change one question, send the whole `questions` list, sections, widths, help text and statements included, with that one changed.
- [ ] A change to what customers see makes a new version. Forms already signed keep the version signed. Ask whether forms sent and not yet signed should move to the new wording (`update_waiting_links`).

**Email a customer a form**
- [ ] Find the customer with `list_customers()` and the form with `list_forms()`. Name both back and wait for the yes.
- [ ] Send with `send_form()`. A link they already have that is still waiting goes again; `resend_form_link()` resends one, and replaces one that expired.

**Who signed**
- [ ] `list_signed_forms()` for a customer or a form; `list_form_submissions()` for who was sent one and who is still waiting. Never the answers.

## Gotchas

- `questions` replaces the whole list. A question, section or statement left out is gone.
- A section with no heading is dropped, and an intake form of section headings alone is refused `questions_required`.
- `width` is 'half' or 'third' only; leave it out for full width. A body chart and a statement to initial are always full width. On a phone every question is full width.
- A form has at most one body chart.
- Initials are up to 6 characters. A statement to initial is wording customers agree to: the owner's own.
- `asks_guardian` needs a signature: asked for without one it is refused `guardian_needs_signature`. Turning the signature off on a form that has it means `asks_guardian` false in the same call. The parent or guardian types their name only when the client is under 18.
- A form's `body_format` says how its wording is written: 'html' (headings, bold, lists) or 'text' (plain words). Edit an 'html' body as HTML, or send `body_format` 'text' with plain words and say the formatting goes.
- No tool archives or deletes a form: the owner does that on the Forms page.
- A form sent when a membership or pack is sold (`trigger` 'when_sold') is never asked at a booking; a sale sends it once the membership or pack names it.

## Hand off

- Naming the form a membership, pack or combo sale emails, or a membership agreement: memberships-and-packs.
- A new service a form should be asked for: services-and-products.
- A brand-new business: set-up-my-business.
- Booking or checking in the customer: book-and-reschedule.
