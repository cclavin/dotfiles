---
name: promote-memory
description: Move durable facts from the vault inbox or a session into the canonical documents. Use when the user asks to promote, file, consolidate or remember findings long term.
---

# Promote memory

1. Read the vault map and find the one canonical document that owns each fact.
2. Keep only durable facts: decisions, constraints, how things are wired. Skip anything a
   command can report live, anything already recorded and all secrets.
3. Verify claims about code or machines against the live source before recording them.
4. Show the proposed edits as a diff, each with its source. Wait for approval.
5. Edit the canonical document in place. Do not create a parallel note.
6. After approval, offer to archive the processed inbox note. Never delete it.
