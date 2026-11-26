# The private store

**`store/` is the operator's private, per-machine record.** It is its own git repository, git-ignored
from this public repository, and never appears in a public issue or push. This file documents the
convention; the content of any real `store/` is private and machine-specific.

## Why it exists

Brood is a template: it produces a machine (`image/`), a tool (`suite/`) and evidence (`fixtures/`).
A deployed Brood accumulates per-machine knowledge — what was found, what changed, what was approved
and reverted. That knowledge is the durable point of the exercise, and it is private: it describes a
real machine that belongs to someone.

The store is that record. The disposable runtime state (`BROOD_STATE_DIR`: proposal/receipt bytes,
reproducible by re-observation) stays scratch; the store is the versioned, traceable counterpart.

## Layout — one directory per machine

```text
store/
  .git/                 # the store's own history; never pushed to the public repo
  machines/
    <machine>/           # one directory per machine, named stably (hostname or an operator-assigned id)
      inventory.md       # what the machine is and holds, as discovered — never assumed
      findings.md        # the drift found, each finding citing the packet facts that support it
      ledger.md          # dated, attributed: what was proposed, approved, reverted, and the way back
      footprint.md       # what actually changed on the machine, and how it comes off
```

## Rules

- **Private, always.** Nothing in `store/` is referenced from a public document except by the
  convention, never by content. Never include store content in a public issue.
- **One directory per machine.** Machine records are never merged; a machine's facts are its own.
- **Own repository.** `store/` is committed inside itself and never re-initialised; the public repo's
  `.gitignore` keeps it out, so it cannot leak into a push.
- **Convention, not content.** The public repo documents this shape (`AGENTS.md`, this file); it does
  not ship a real store.

## Wiring note (not yet built)

`broodctl` today writes to `BROOD_STATE_DIR`. Pointing the durable part of a run — findings, ledger
entries, footprint — at `store/machines/<machine>/` is a story, not something this file changes. Until
it lands, the store is filled by hand after a run; the state dir remains scratch.
