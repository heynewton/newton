# 0007: Newton in the owners' WhatsApp chat, starting with chat exports by email

**Status:** Decided, 2026-11-28. **Issues:** #175. Adds a new way data gets in: what owners agree on
in WhatsApp becomes maintenance plans and budget lines.

## Context

Owners already plan the boat in a WhatsApp group: "the impeller is due, I'll order one",
"the yard quoted €1,450 for antifouling, OK for March?". Newton should act like an executive
assistant in that chat: turn what's agreed into maintenance plans and budget lines, file the
photos and PDFs people drop in, and answer when it's asked something. The principles still hold:
nothing is saved that an owner didn't confirm, every number is read by `calc` (principle 2), and
every record says which messages it came from (principle 6).

What WhatsApp allows, checked against Meta's docs on 2026-11-28:

- **Groups API** ([overview](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/),
  [get started](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/get-started/)).
  A Cloud API business number can create a group and send an invite link through an approved
  "Group invite link" template. It can't join an existing group or add people. Groups hold at
  most 8 participants and one Cloud API business. The API is open only to businesses with an
  **Official Business Account** (a verified business with the badge), which Newton doesn't have yet.
- **Message types in groups.** Text and media are supported. Interactive messages (buttons,
  lists) are not, and the docs don't say whether reactions reach the webhook. Edits and deletes
  aren't supported. Inbound messages carry a `group_id` and a `user_id`. Meta advises matching
  senders by `user_id`, because the phone number (`wa_id`) can be missing.
- **Pricing** ([groups pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/pricing)).
  Meta charges per delivered message, per recipient, so one recap to 4 owners counts as 4
  messages. When any member writes, a customer service window opens for the whole group. Since
  October 2026, plain (non-template) replies inside that window are free only up to a shared free
  tier of 1,000 messages.
- **Policy.** Since January 2026, WhatsApp's business terms bar general-purpose AI assistants.
  Task-specific business bots are still allowed ([TechCrunch](https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform/)).
  Newton must stay on the boat's documents, maintenance and money.
- **Chat export.** Any member can use WhatsApp's "Export chat" to share a group's history as a
  `.txt` file (with or without media), including by email. No Meta account is needed.

## Options

| Option | Needs | Owners' experience | Notes |
| --- | --- | --- | --- |
| **A. Chat export emailed to the boat's address** | Nothing new outside the repo: email-in already receives members' mail | Every week or two, someone exports the chat and emails it to Newton; a recap email comes back to confirm | Not live, and Newton can't answer in the chat. Works today, for any boat, at no cost |
| **B. Newton creates the owners' group (Groups API)** | An Official Business Account, a Meta business number, an approved invite template | Owners chat as usual in a group Newton created; Newton posts recaps and answers when @mentioned | The real assistant. Groups max out at 8, enough for owners and co-owners. Blocked until Meta grants the badge |
| C. Each owner chats 1:1 with Newton's number | A Meta business number, no badge | Owners message Newton one at a time; Newton relays recaps to each of them | Works without the badge, but owners would have to change how they talk to each other |
| D. Unofficial clients (a bot logged in as a personal WhatsApp account) | A spare phone number | Newton sits in the existing group | Against WhatsApp's terms: numbers get banned, and owners' messages would pass through unsupported code. Ruled out |

On providers, for B and C: Meta's Cloud API directly, or a reseller such as Twilio or 360dialog
over it. Per-message prices are about the same either way, and a reseller would add another
company that reads owners' messages.

## Decision

**Start with A, and move to B once Newton has an Official Business Account. C is the fallback if
Meta refuses the badge. D is ruled out.** B uses Meta's Cloud API directly, with no reseller.

All three routes share one pipeline, so only the way messages arrive changes:

1. **Messages in.** A gets messages by parsing the exported `.txt` (WhatsApp's export formats
   differ by locale and phone; the parser is tested against invented exports in `fixtures/`).
   B and C get them from a webhook (`/api/whatsapp-in`) that checks Meta's signature. Each
   message is stored with its sender, time and the boat. For A, the sender is matched by the name
   in the export, and only if the person who emailed it is a member of the boat. For B and C, the
   sender's `user_id` must be linked to a member: once per person, they send Newton a code shown in
   boat settings. Messages from anyone not linked are not stored.
2. **Extraction.** Claude reads the new messages along with the boat's open maintenance items and
   budget. It proposes planned jobs (with a target date or season and who does it), jobs done,
   planned costs (quotes, estimates) and expenses (with who paid), copying values as written.
   `calc` parses every amount and date, and a value that doesn't parse is dropped, never guessed.
   Photos and PDFs go through filing ([decision 0006](0006-filing-runs.md)) as documents with
   source `whatsapp`. For A, this runs when the export arrives. For B, it runs after 30 minutes
   without new messages, or straight away on "@Newton recap".
3. **Confirmation.** Newton sends one numbered recap ("1) Antifouling, €1,450, March, planned.
   2) Impeller ordered by Alex."). An owner or co-owner confirms by replying in text: "yes" saves
   everything, "yes 1" saves only that item, "no 2" drops it, and anything else is read as a
   correction and recapped again. Replies are text because groups don't support buttons and
   reactions aren't documented. For A, the recap is an email from the boat's address, and the reply
   comes back through email-in. Crew and read-only members can't confirm. Nothing is written to
   maintenance or the budget without a confirmation, and each saved record keeps the IDs of the
   messages it came from.
4. **Answers (B and C only).** "@Newton when is the insurance due?" or "what have we spent this
   season?" goes through the same tools as the web app: records lookup, `calc` for totals and
   shares, and boat Q&A. Every answer says where it came from and how old the data is. A question
   off the boat's topics gets a short "I only know about the boat" reply.
5. **Retention.** The raw text of messages, and the export files themselves, are deleted 30 days
   after they arrive. Confirmed records keep only message IDs, senders and times. The boat export
   ([format](../export.md)) includes the messages still kept. Message text is only ever sent to
   Claude, for extraction and answers. When Newton joins a group (B), its first message says what
   it keeps and for how long.

Maintenance planning and budgets need a schema change first: maintenance with a planned date or
season and an assignee, and budget lines (planned costs per season, next to actual expenses). The
co-owner split then shows each owner's share of planned costs as well as spent ones.

## Consequences

- A is useful only when someone remembers to export the chat. It still proves the extraction and
  confirmation steps on real conversations before any Meta setup.
- B needs maintainer steps that no CLI covers: verifying a Meta business, applying for the
  Official Business Account, registering a phone number and getting the invite template approved.
  The application is the long pole, so it can start in parallel with A.
- With 8 people per group, a boat with more owners than that, or owners plus crew, needs C or a
  second group. Phase 1 boats fit.
- Running cost for B: recaps and answers are per message, per owner. A few hundred messages a
  month per boat stays within the free tier for our boat and a few friends' boats. Logging
  messages per boat belongs with the Phase 3 "cost per boat" work.
- If Meta narrows what counts as "general-purpose", Newton's narrow scope is what keeps it
  allowed. Changes that widen what it answers in WhatsApp should be checked against the policy.
- No real chat content goes in the repo. Fixtures are invented conversations in
  `fixtures/sample-boat/whatsapp/`.

## Follow-up issues

1. Schema: planned maintenance (target date or season, assignee) and budget lines (planned vs
   actual), with RLS and pgTAP tests.
2. Chat export via email-in: parse the `.txt`, extract, email a numbered recap, and save on a reply.
3. Budget on the boat page: planned vs actual, and each owner's share.
4. Delete raw messages and exports after 30 days, and add kept messages to the boat export.
5. Newton's WhatsApp business number and `/api/whatsapp-in`: signature check, store linked
   members' messages (B or C).
6. Link a person's WhatsApp `user_id` from boat settings with a code.
7. Start the owners' group from boat settings, and send the invite link (B).
8. Recap and confirm in the group, and answer @Newton questions with sources (B).
