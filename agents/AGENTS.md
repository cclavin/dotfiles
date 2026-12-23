# Shared Agent Context

Applies to every coding agent on this machine. Project-level instructions override it.

## Where facts live
- Vault map (read first when navigating notes): `{{VAULT_ROOT}}/00_System/Vault-Map.md`
- Project registry (check before asking what a project is): `{{VAULT_ROOT}}/00_System/Project-Registry.md`
- Live machine state: `{{DOCTOR}}`

Query live state with `doctor`. Do not copy disk, service or repo status into notes.

## Working rules
- Ask before deleting files, writing to the registry, or pushing to a git remote.
- Commit only when asked.
- Never write secrets into a repository, a note or a chat.
- Update canonical documents in place instead of creating near-duplicates.
