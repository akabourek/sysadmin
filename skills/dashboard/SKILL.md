---
name: dashboard
description: Use when the user asks for an overview across all managed machines, or to refresh it - "dashboard", "overview of all computers", "state of all machines", "which machines have no backup or audit", "what is open across machines", "update the overview" - or after work on a machine changed its backups, audit, reports or open items.
---

# Dashboard

`hosts/DASHBOARD.md` is one table with a row per machine: backups, the latest
security audit, the next step and whether the machine's reports are processed,
each cell with a status icon, and an icon for the type of the machine. It can
be opened at any time, without an agent. It lives in the hosts repository and
never leaves (§8), because it is a summary of weak spots. The rows are sorted
alphabetically by hostname. Machines that belong to somebody else, listed in
`foreign` in `hosts/sysadmin.toml`, are in a second table below a title and a line.

**Three principles the whole skill rests on:**

1. **Only `dashboard.py` writes the table, and only from files.** It keeps
   nothing from the previous dashboard and takes no judgement as an argument.
   Anyone can regenerate it at any time and get the same table. A judgement
   (which items are open, in what order) lives in the machine's `todo.md`,
   kept by the `next-steps` skill.
2. **The table shows what the repository records, not the live state.**
   `dashboard.py` contacts no machine. A backup date says how far the record
   reaches, not that last night's run succeeded. Once the record is older than
   the schedule it names, the cell says so. That is why a refresh the user asks
   for starts with the `backup` Check (step 0).
3. **Nothing is forgotten silently.** A report that is not processed into
   `todo.md` turns the row red, a missing `todo.md` too, and an item open for
   too long is counted in the cell.

## Where each column comes from

Each cell links to the file its state is drawn from.

| Column | Source | Link |
|---|---|---|
| Host | `[kind]` in `hosts/sysadmin.toml`: `desktop` 🖥️, `notebook` 💻, `console` 🎮, `server` 🗄️, otherwise ❔ | `NOTES.md` (`facts.md` when there is none) |
| Backups | The row in `hosts/BACKUPS.md`, read by position: host, state, method, last backup, last restore test. A wrong cell is fixed in `BACKUPS.md` | `backup.md` (`BACKUPS.md` when there is none) |
| Audit | Opening table of the newest `*-security.md`. Counts are as of that date, later fixes do not change them | the report |
| Next step | The first row of *Open* in `todo.md` by tier, `(+N)` for the other open rows, and how many rows are open for over 60 days | `todo.md` |
| Processed | "Processed up to:" in `todo.md` against the reports of the machine | the last report, or the first unprocessed one |

## What the status icons mean

| Column | 🟢 fine | 🟡 needs attention | 🔴 deal with first |
|---|---|---|---|
| Backups | Running, restore test under 6 months old. Or no backup and the state contains "deliberately" (the word for it in the hosts language) | Running, restore untested or the test is older. Or the recorded last backup is older than the schedule in the state ("daily", "weekly", "monthly" in the hosts language) plus a day | No backup, or no row |
| Audit | No R1/R2, under 6 months old | Never run, older, or counts unreadable | The latest audit found R1 or R2. It stays red until a newer audit |
| Next step | *Open* is empty | The first open row has tier 2 to 6 | The first open row has tier 1, or `todo.md` is missing |
| Processed | Every report is processed | not used | A report after "Processed up to:", or `todo.md` is missing |

❔ in *Next step* means `todo.md` cannot be read; the script names the row.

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

The script prints what needs work: a machine without `todo.md`, reports after
its "Processed up to:" line, a line naming a report that does not exist, an
unreadable row, items open for over 60 days. New machines appear on their own
and removed ones drop out. A row is added once `hosts/<hostname>/facts.md`
exists.

### 2. Process what the script listed

For every machine with a missing `todo.md` or unprocessed reports, run the
`next-steps` skill through its step 5. It writes `todo.md`, and the next run
of the script turns the row green. When the user asks for a full refresh,
review every machine this way, even a green one: a change of the machine or a
passing date can move a tier without any new report.

Also compare the machine's row in `hosts/BACKUPS.md` with its `backup.md`, and
fix a difference in `BACKUPS.md`. A backup gap in `backup.md` is an item of
`todo.md` like any other.

### 3. Regenerate and answer

Run the script again until it lists nothing you could have fixed. Show the
table in the reply, then name the rows that changed. State the date of the
record when someone could read a backup cell as a live result.

## After work on one machine

Process the new report into `todo.md` (`next-steps` step 5), then run step 1.
A decision the user made in chat goes into `NOTES.md` and `todo.md` the same
way.

## Common mistakes

| Mistake | Result |
|---|---|
| Editing the table by hand | The next run overwrites it |
| Moving "Processed up to:" without reading the report | The row turns green while the report's items are in no list |
| Fixing a backup cell here instead of in `BACKUPS.md` | The next run brings the old value back |
| Reading the R1/R2 count as what is open today | It is the state on the audit date, so a fixed finding stays red until a new audit. What remains open is in the next step |
| Refreshing the table without step 0 | Backup cells show the date of the last check, and a yellow "record older than the schedule" may mean only that nobody looked |
| Reading a yellow "never" as harmless | The script does not know which machine is critical. Its first audit is tier 1 in `todo.md` and turns the next step red |
| Copying the table into a public file | It is a map of weak spots, §8b applies |
