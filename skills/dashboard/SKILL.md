---
name: dashboard
description: Use when the user asks for an overview across all managed machines, or to refresh it - "dashboard", "overview of all computers", "state of all machines", "which machines have no backup or audit", "what is open across machines", "update the overview" - or after work on a machine changed its backups, audit or next steps.
---

# Dashboard

`hosts/DASHBOARD.md` is one table with a row per machine: backups, the latest
security audit and the next step, each cell with a status icon, and an icon for
the type of the machine. It can be opened at any time, without an agent. It
lives in the hosts repository and never leaves (§8), because it is a summary of
weak spots. The rows are sorted alphabetically by hostname.

**Two principles the whole skill rests on:**

1. **The table shows what the repository records, not the live state.**
   `dashboard.py` contacts no machine. A backup date says how far the record
   reaches, not that last night's run succeeded. Once the record is older than
   the schedule it names, the cell says so. That is why a refresh the user asks
   for starts with the `backup` Check (step 0), so the record is current before
   the table is built from it.
2. **A row that may be out of date says so.** A wrong next step that looks
   current is worse than a question mark. Only `dashboard.py` writes the file,
   so the staleness marks stay truthful.

## Where each column comes from

| Column | Source | Who fills it in |
|---|---|---|
| Host | `[kind]` in `hosts/sysadmin.toml`: `desktop` 🖥️, `notebook` 💻, `console` 🎮, `server` 🗄️, otherwise ❔ | The script |
| Backups | The row in `hosts/BACKUPS.md`, read by position: host, state, method, last backup, last restore test | The script. A wrong cell is fixed in `BACKUPS.md` |
| Audit | Opening table of the newest `*-security.md`. Counts are as of that date, later fixes do not change them | The script |
| Next step | The history of the machine | The agent, with `--set` |
| As of | The time of the last `--set`, plus a stale mark when a report, `NOTES.md` or `backup.md` of the machine is newer and the review is more than a week old | The script |

Each cell links to the file its state is drawn from, relative to `hosts/`:
the hostname to the machine's `NOTES.md` (`facts.md` when there is none), the
backup state to its `backup.md` (`BACKUPS.md` when there is none), the audit
date to the security report, and the stale mark to the file that is newer than
the review.

## What the status icons mean

| Column | 🟢 fine | 🟡 needs attention | 🔴 deal with first |
|---|---|---|---|
| Backups | Running, restore test under 6 months old. Or no backup and the state contains "deliberately" (the word for it in the hosts language) | Running, restore untested or the test is older. Or the recorded last backup is older than the schedule in the state ("daily", "weekly", "monthly" in the hosts language) plus a day | No backup, or no row |
| Audit | No R1/R2, under 6 months old | Never run, older, or counts unreadable | The latest audit found R1 or R2. It stays red until a newer audit |
| Next step | `ok`: nothing worth doing | `warn`: something to do | `urgent`: open R1, R2, P1 or P2, or the first audit of a machine the registry marks as critical |
| As of | Current, or reviewed within the last week | Stale or never reviewed | not used |

## Rules of engagement

| What | How |
|---|---|
| Reading the repository, running `dashboard.py`, writing `hosts/DASHBOARD.md` | Directly, without asking. |
| Reading the live backup state | Only in step 0, read-only per §3b, over SSH only to machines under `[remote]` (§4). Nothing else is read live |
| Running what a row recommends | Only on the user's explicit instruction. |
| Commit | To the hosts repository (§7), subject in the hosts language, listing the machines whose rows changed. |

## Procedure

### 0. Refresh the backup state

When the user asks to refresh or update the dashboard, run the **Check** of
the `backup` skill for every machine in `hosts/BACKUPS.md` that has a backup
first. Record each result as a row in the machine's `backup.md`, and move the
dates and the "as of" line in `hosts/BACKUPS.md`. A machine that cannot be
reached keeps its last date, and its `backup.md` row says so.

Skip this step only when the dashboard is regenerated after work on one machine
(below), or when the user says the backups should be left out.

### 1. Regenerate

```bash
python3 skills/dashboard/dashboard.py
```

This re-reads backups and audits, keeps the reviewed next steps and lists the
rows to review. The list also holds a row with a newer file whose review is
under a week old, which the table does not yet mark as stale. New machines
appear on their own and removed ones drop out. A row is added once
`hosts/<hostname>/facts.md` exists.

### 2. Review the listed rows

Review each machine the script lists. When the user asks for a full refresh,
review all of them. Work from the repository only:

1. Compare the machine's row in `hosts/BACKUPS.md` with its `backup.md`. Fix a
   difference in `BACKUPS.md`: the stale mark does not cover the backup cell.
2. Follow steps 0 to 4 of the `next-steps` skill for that machine, including
   its pairing of findings with later interventions and its check of accepted
   risks in `NOTES.md`. Also count backup gaps from `backup.md` as items. A
   machine without reports has every check at "never run". A finding that one
   machine's audit made about another counts for both machines.
3. Write the top item of the resulting order as the cell, in the hosts language,
   in at most about 60 characters including `(+N)`. Within one tier of that
   order, the higher severity goes first.
4. Append `(+N)` when N more items made the list. Its cap of five means a long
   backlog also shows at most `(+4)`.
5. Choose the level from the table above.
6. When the honest result is that nothing is worth doing, write that with the
   level `ok`. It is a full-fledged result, as in `next-steps`.

`--set` stamps the time of the call, so a file changed during the review loses
its stale mark. Before recording, check `git -C hosts status` and re-read what
changed in the meantime.

### 3. Record

Give all reviewed rows in one call:

```bash
python3 skills/dashboard/dashboard.py \
  --set host-1 urgent "<first item> (+2)" \
  --set host-2 warn "<first item>"
```

`--set` stamps the row with the current time, which clears its stale mark.

### 4. Answer

Show the table in the reply, then name the rows that changed. State the date of
the record when someone could read a backup cell as a live result.

## After work on one machine

Run steps 1 and 3 for that machine alone (§6), so its row does not stay marked
stale. Record the work in its report or `NOTES.md` first, so the stamp comes
after it. A decision the user made in chat goes into `NOTES.md` the same way.

## Common mistakes

| Mistake | Result |
|---|---|
| Editing the table by hand | The next run overwrites script cells, and a broken row stops the script until it is fixed |
| Using `--set` without doing the review | A guess gets a current date and the stale mark disappears |
| Fixing a backup cell here instead of in `BACKUPS.md` | The next run brings the old value back |
| Reading the R1/R2 count as what is open today | It is the state on the audit date, so a fixed finding stays red until a new audit. What remains open is in the next step |
| Refreshing the table without step 0 | Backup cells show the date of the last check, and a yellow "record older than the schedule" may mean only that nobody looked |
| Reading a yellow "never" as harmless | The script does not know which machine is critical. The next step of a critical machine carries the red |
| Copying the table into a public file | It is a map of weak spots, §8b applies |
