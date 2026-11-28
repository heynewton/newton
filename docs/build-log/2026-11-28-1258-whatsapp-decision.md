## Plan Newton as an assistant in the owners' WhatsApp chat

**Prompt**

```text
I'd like to add newton to whatsapp chat between owners, as if newton was an executive assistant. owners discuss maintenance and spending, and newton organizes this into maintenance planning and budget docs.
can you plan how his could be realized, and create an issue in gh?
```

Then, to the offer to write the decision record: "Yes, write it".

**What Claude did**

- Checked Meta's WhatsApp docs. The Groups API lets a business number create a group of up to 8 people and send an invite link, but it can't join an existing group, needs an Official Business Account, and doesn't support buttons in groups. Also checked WhatsApp's 2026 ban on general-purpose AI assistants, which still allows task-specific bots.
- Opened #175 with the plan and its follow-up issues.
- Wrote `docs/decisions/0007-whatsapp.md`: start with a chat export emailed to the boat's address, move to a Newton-created group once the badge is granted, use 1:1 chats as the fallback, and rule out unofficial clients. One pipeline serves every route: linked members only, `calc` parses every value, an owner confirms a numbered recap by replying, and raw text is deleted after 30 days.
- Added a WhatsApp-in row and diagram node to `docs/architecture.md`, and listed decision 0007.
- Docs only: no code, so `npm run check` was not needed. The GitHub CLI was missing locally and was reinstalled with Homebrew.

**What changed along the way**

- *Choice:* Start with chat exports because they need no Meta account and work today. They test extraction and confirmation on real conversations while the badge application runs.
- *Choice:* Confirm with text replies ("yes 1", "no 2"), because groups don't support interactive messages and Meta's docs don't cover reactions.
- *Choice:* Use Meta's Cloud API directly rather than a reseller, so one less company reads owners' messages.

**Pull request:** [#176](https://github.com/heynewton/newton/pull/176)
