---
name: memory
description: The user's long-term memory of their life and admin (people, organisations, projects, tasks, bills, insurance, health, appointments, documents, decisions, each with dates), kept in a Graphiti knowledge graph. Use it before any task about the user's own life, admin or ongoing projects, to recall what is already known, and whenever you learn a new fact or something changes (a bill paid, a meeting moved, a decision made or reversed, a new contact, a deadline), to save it. Also use it when the user says "remember this", "what do we know about X", "what's the status of X", "did I already do X", or asks you to go through mail or notes and keep track of what matters.
---

# Memory

The memory is a Graphiti knowledge graph reached through an MCP server. Its tools are
`search_memory_facts`, `search_nodes`, `add_memory`, `delete_entity_edge` and `get_episodes`
(the harness may show them with a prefix). Every call needs a group: use `main`, unless the
user or the task names another group, in which case use only that one. Pass it on every call,
`delete_entity_edge` included (`group_id`); a call without it is refused.

All the care is on your side. The graph stores what you give it and does little checking, so
the quality of the memory is the quality of what you write and of how you read it back.

## What the graph does with your text

- `add_memory` takes text. A model reads it and extracts entities (Person, Organization,
  Project, Task, Document, Event, Location…) and facts between them, each with a start date and
  sometimes an end date.
- Your text is also kept word for word. Anything you send stays in the memory, even if the
  extraction ignores it.
- It answers "queued" at once and works for about a minute. If the extraction fails, nothing is
  saved and nobody is told.
- It does not reliably end an old fact when a newer one contradicts it. If you only add "the
  bill was paid", the memory will hold both "unpaid" and "paid" as current. Ending the old fact
  is your job (see "When something changes").

## Recalling

1. Search with `search_memory_facts`, using the specific names and the thing asked about
   ("Helvetia water damage claim status", not "insurance"). Run a second query with other words if the
   first is thin, and for a question about an earlier state ("what was it before", "what
   did they first offer") search for the event and its date. Use `search_nodes` to find how a person or organisation is named.
2. Read the dates on every fact. A fact with an end date (`invalid_at` or `expired_at`) is
   history: use it to answer "what was it before", never as the present state. If two current
   facts disagree, the one that started later is the present one.
3. Answer from what came back, with the dates. If the memory does not have it, say so; do not
   fill the gap from guesswork.

## Saving

Save facts that will matter in a later session: who someone is and how to reach them, what is
open and who must act, amounts, deadlines, reference and case numbers, decisions and their
reasons, dates of appointments and events. Skip pleasantries, things true only for the moment,
and anything the user called confidential.

Write the memory yourself. Never paste an email, a note or a chat into `add_memory`.
Shorter is not better here: keep the specifics someone will ask about later, such as every
option that was offered, each requirement or condition, the reason given, who said it and
when, and the exact words of a short text that matters.

- **Plain sentences that stand alone.** Each sentence should make sense by itself: full names,
  no "he", "it" or "the above".
- **Say what each thing is** the first time, with one of these words: person, organization
  (a company, an office, a team, a section of a larger body), project, task, document (a
  contract, a policy, an invoice, a report, a slide), event (a meeting, an appointment, a
  trip), place (a town, an address, a room), object (a product, a car, a software system, a
  repository, a website), decision (a choice made, proposed, put off or rejected; say which),
  or finding (something learned from a source; say who said it and how sure it is). Put it in its own short sentence: "Helvetia is an organization, the
  home insurer." "Ana Sousa is a person, the accountant at Contas Lda." "The lease is a
  document, the contract with the landlord." "Sage is an object, the accounting software."
  The word is what gives the entity its type; without it a team is easily stored as a project
  and a website as a place.
- **Absolute dates**, never "tomorrow" or "last week": "on 17 December 2026".
- **Amounts with currency, numbers in full**: "CHF 84.20", "case AB-2291-K".
- **Status in plain words**: "is unpaid", "is still open", "was cancelled", "is waiting for a
  reply from X".
- **One name per thing.** Before you save, look up the main people, organisations and items with
  `search_nodes` and use exactly the name the graph already has, even when the new text spells
  it another way. A new thing gets one name and you keep to it in every sentence. Do not also
  write its other forms (the legal name next to the brand, the address with and without "www",
  "Ana" next to "Ana Sousa", a second surname, a title such as "Dr."), because each written
  form becomes a separate entity.
- **Short names, as the user would say them.** Whatever noun phrase you write becomes the
  entity's name, word for word, so keep it to a few words and put the description in the rest
  of the sentence. Write "the knee scan", "ticket RQ-48213", "policy P-77120", "the pricing
  slide", "the Volvo", "Sage"; not "Ana Sousa's follow-up knee scan at Clínica do Parque", not
  "Helpdesk ticket RQ-48213: update the field values", not "Sage (accounting software)". No
  owner's name in front, no brackets, no title after a colon. Keep codes, reference numbers
  and abbreviations exactly as the source writes them, and keep a task's title as it is.
- **The message is not a thing.** Do not write about "the email from Helvetia" or "Helvetia's
  confirmation letter" as if it were something to remember; say what happened: "Helvetia
  confirmed on 12 December 2026 that…". Where it came from goes in `source_description`. A
  document is worth naming only when the user will need it again (a contract, an invoice, a
  certificate, a report).
- **One topic per call**, one to six sentences. `name` is a short title, `source` is `text`,
  `source_description` says where it came from ("email from Helvetia, 12 December 2026"), and
  `reference_time` is the date the information is from (ISO format), which is the date of the
  email or note, not necessarily today.

- **Always pass `custom_extraction_instructions`** with exactly this text, which stops the
  extraction from renaming things and from mistyping them:

  > Name every entity with the exact words the text uses for it ("the knee scan", "ticket
  > RQ-48213", "Sage"). Never add an owner, a place, a date or a description to a name, and
  > never expand an abbreviation. The same name in two sentences is the same entity. Give each
  > entity the type the text states for it ("is a person", "is an organization", "is a
  > project", "is a task", "is a document", "is an event", "is a place", "is an object", "is a
  > decision", "is a finding").
  > Software, websites, repositories and vehicles are Object, not Location. Do not create an
  > entity for the email, message or note the information came from.

If the memory server does not answer, tell the user and carry on with the task without it.

When the user needs to be sure something was saved, check a minute later with `get_episodes`.

## When something changes

A change is anything that makes an existing fact stop being true: paid, cancelled, moved,
rescheduled, decided otherwise, replaced, closed, no longer needed.

1. **Look first.** Search for the thing with `search_memory_facts` and `max_facts` set to 30,
   once by its name and once by the people or place involved. The same state is usually
   repeated across several facts (the booking, its time, its place, who it is with). Note every
   current fact that the news makes untrue, with its `uuid`.
2. **Write the change with the old state in the same sentence**, so the history is kept in the
   new text: "The electricity bill of CHF 84.20, unpaid until now, was paid on 15 December
   2026." "The meeting with Ana Sousa, first set for 10 December 2026, was moved to
   17 December 2026." "The user decided on 2 December 2026 not to renew the
   lease, which until then they planned to renew."
3. **Remove what it replaces.** For each current fact from step 1 that the new sentence
   directly replaces, call `delete_entity_edge` with its `uuid`, then call `add_memory`. Delete
   only facts that are now false as a statement about the present. Keep facts that already have
   an end date, and keep dated past events that stay true ("the bill was issued on 3 March
   2026").

When the thing itself is over (an appointment cancelled, an offer gone, a plan dropped, a
contract ended), every current fact that still describes it as booked, available, planned or
in force is replaced, including the ones that only give its time, place or price. Put the
details worth keeping into the new sentence in the past tense: "The dentist appointment with
Ana Sousa at Clínica do Parque, which was booked for 9 March 2026 at 16:30, was cancelled on
7 March 2026."


Before `add_memory`, search once more with different words and check that nothing current
still states the old situation. Look also for facts that carry the old state in passing: one
that says where "the flat for rent" is, or who has "the unsigned contract", still says the
flat is for rent and the contract is unsigned. Replace those too, restated in the new
sentence if the detail matters. Delete only what the news contradicts: other facts about the
same people or things (where someone works, who knows whom, what was said) stay, even when
they came from the same note as a fact you delete.

A deleted fact is gone, so anything in it worth knowing later (the old date, the old amount,
who it was with, where it stood) must be in your new text, in the past tense with its dates:
"From 20 to 29 November 2026 the reply was an unsent draft."

If you are not sure a fact is replaced, leave it and make the new sentence explicit; a
doubtful deletion is worse than a stale fact that the dates can still sort out.

## When you are not sure

Never save a guess as a fact, and never leave the doubt out silently. Save what is certain with
`add_memory`, and put the doubtful part to the user with `ask_user_later`, as one question they can
answer with Yes or No. They answer in their own time, and the answer is saved for you. Ask when:

- a source is ambiguous, or two sources disagree
- you cannot tell whether two names are the same person or thing
- a fact is your own conclusion and nobody said it
- you do not know whether something is still true

Write the question so it makes sense alone, weeks later: "Is Ana Sousa the accountant of Contas
Lda?" Give the sentence to save for Yes, and for No if a No teaches something. One doubt per
question, and only doubts that matter; do not ask what the memory or the source already answers.

When the user wants to clean up or check the memory, call `get_open_questions`, ask them one
question at a time in plain words, and pass each answer to `answer_question`. Only the user
answers: never decide for them. If these tools are missing, ask in the conversation instead.

## Secrets never go in

The text is stored word for word, so leave these out before you call `add_memory`:
passwords and PINs, card numbers and security codes, full bank account numbers (IBAN),
API keys and tokens, recovery and one-time codes, identity document numbers.

Write that the thing exists and where it is kept, not the value: "The login for the Helvetia
customer portal is in the password manager." "The refund goes to the savings account ending 1234."
Name the kind of thing exactly, so the event can still be found: "Ana Sousa sent her IBAN to
Helvetia on 3 March 2026", not "sent her details".
If the user asks you to remember a secret, say the memory is the wrong place for it and that
it belongs in their password manager.

## Do not

- Do not wipe a group, and do not delete an episode unless the user asks for that one.
- Do not write into a group other than the one in use.
- Do not save the same thing twice: if the search already shows the fact as current, there is
  nothing to add.
