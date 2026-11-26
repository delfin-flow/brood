# The private store

**`store/` is the machine owner's private, per-machine record.** It is a separate git repository that
lives at the root of the operator's clone of Brood and is git-ignored by the public repository. This
file is the exact contract; a real `store/` holds private, machine-specific content and never appears
in a public issue or push.

## Two homes for state — no overlap

Brood keeps machine state in two places, and nothing belongs in both.

| | `BROOD_STATE_DIR` | `store/` |
|---|---|---|
| **What it holds** | the mechanism's working memory: proposals, approval tokens, receipts (prior bytes for revert), hash bindings | the durable record: what a machine is, what was found, what was decided, what was changed |
| **Who writes it** | `broodctl`, during a run | the operator (today by hand from a run's `report`; later, `broodctl` once the wiring story lands) |
| **Versioned?** | no | yes — its own git history |
| **Reproducible?** | observations are re-observable; receipts only matter while a revert is pending | no — it is the source of history |
| **Lifespan** | scratch; delete when the pending work is settled | durable; it is what you read to understand a machine's history |

The store is the record; `BROOD_STATE_DIR` is the working memory. Never copy one into the other to
make a job "look done": a finding is recorded in the store, or it did not happen.

## Ownership and scope — one store per owner

- A **store belongs to one owner** — one person or one business whose machines Brood pampers.
- One owner may have several machines: that is what `machines/` is for.
- **One store per owner.** An operator who pampers several owners keeps several stores (one per
  owner's own clone), never one merged store. A store is never the supplier's asset.
- A store records **real machines only**. The five fixtures (`clean`, `dirty-business`,
  `dirty-dev`, `partial`, `hostile`) are public evidence scenarios, reproducible from this repo, and
  are never recorded in a store. A practice run against a scenario writes only to `BROOD_STATE_DIR`.

## Layout — one directory per machine

```text
store/
  .git/                 # the store's own history and remote (the owner's private remote)
  machines/
    <id>/               # one directory per machine, <id> = a stable operator-assigned slug
      inventory.md      # what the machine is and holds — discovered, never assumed
      findings.md       # the drift and defects found, each citing its packet facts
      ledger.md         # the decisions: proposed, approved or rejected, applied or reverted
      footprint.md      # the changes actually written to the machine, and the exact undo for each
```

### The four files, precisely — they do not overlap

| File | Holds | Written when | Source |
|---|---|---|---|
| **inventory.md** | the machine's identity and composition: hostname, OS, owner, what it runs and holds, as observed | when the machine is adopted, then updated when discovery changes it | observation packets (facts), never assumption |
| **findings.md** | drift and defects: one entry per finding, dated, naming the detector and citing the packet fact(s) (path, sha256, canonical hash) that support it | after each `assess` that finds something | the run's `report` output |
| **ledger.md** | decisions and changes: every proposal, approval or rejection, apply, and revert — dated and attributed, with the way back | as each change is approved and applied | the run's proposal/approval/receipt records |
| **footprint.md** | the physical changes left on the machine: what was written where, and the exact undo command for each | as each apply lands | the apply receipts |

`inventory.md` = what is; `findings.md` = what is wrong; `ledger.md` = what was decided; `footprint.md`
= what was written and how to undo it. A fact goes in exactly one of these.

## Machine identifier rule

The directory name is an **operator-assigned, stable slug** (for example `hp-pavilion`, `mediaverse-01`).
It is **not** the hostname — hostnames collide across networks and change on rebuild. The hostname is
recorded inside `inventory.md`. Once assigned, an identifier never changes for that machine, even if
the machine is rebuilt or renamed.

## Lifecycle — when a run is "done"

1. **Adopt.** Before the first run against a real machine, create `machines/<id>/` and write its
   `inventory.md`. A machine with no directory has not been adopted; do not run against it.
2. **Run.** `broodctl` works in `BROOD_STATE_DIR` as today.
3. **Record.** After the run, write the durable half into the store: new findings into `findings.md`,
   decisions and changes into `ledger.md`, applied changes into `footprint.md`.
4. **Commit.** Commit the store. A run whose outcome is not recorded and committed in the store is
   **not done**, however green its tests were.

## Wiring note — the one thing not yet built

Today `broodctl` reads and writes **only** `BROOD_STATE_DIR`; it does not touch `store/`. Nothing is
ever written to `store/` automatically. Step 3 of the lifecycle is therefore manual until the wiring
story lands: `broodctl` should write findings to `findings.md`, ledger entries to `ledger.md` and
applied changes to `footprint.md` under `store/machines/<id>/`. Until that story is accepted and its
acceptance met, the manual step is **required**, not optional.
