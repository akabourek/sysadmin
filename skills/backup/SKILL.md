---
name: backup
description: Use when the user asks about backups or restoring data on any managed machine - "back up", "backup", "restore", "recover lost files", "is it backed up", "how old is the backup", "restic", "set up backups on this machine", "test the restore", "offsite copy" - or when adding a machine, or before an intervention that risks data with no recent backup.
---

# Backup

Keeps every managed machine restorable with minimal effort: data and settings,
to a chosen date, also after the loss of the whole machine.

**Three principles the whole skill rests on:**

1. **A backup is proven by a restore.** Until a restore was run and compared
   with the original, the state is "unverified", whatever the log says.
2. **The target is not the source.** Keep copies on another disk, on another
   device and outside the building. Two disks in one computer protect against
   disk failure only.
3. **The password is part of the backup.** It lives in the user's password
   manager and in one place off the machine, before the first real run. Losing
   it loses all data.

## Where the state lives

| What | Where |
|---|---|
| The procedure | this file |
| Overview of all machines | `hosts/BACKUPS.md` |
| One machine: what, where, when, last restore test, known gaps | `hosts/<hostname>/backup.md` |
| What is left to do about the gaps | a row each in `hosts/<hostname>/todo.md` (`next-steps` skill); a gap the user accepted is closed there with a link to `backup.md` |
| Its excludes | `hosts/<hostname>/restic-excludes.txt` is the source of truth; units read a deployed copy (step 9) |
| Repository password | a file with mode 600 outside both repositories, never printed and never committed (§7) |

Files under `hosts/` are written in the hosts language (§6).

## Which request is this

| Request | Do |
|---|---|
| "Is it backed up?", "how old?" | **Check** below, read-only |
| Set up or change a machine | **Set up** below, all steps |
| Lost a file, machine died | **Restore** below |

## Check

Read `hosts/<hostname>/backup.md`, then verify on the live system:

```bash
restic snapshots --host host-1 --latest 1
systemctl --user list-timers | grep -i restic    # or the system timer
```

Compare the deployed excludes with `hosts/<hostname>/restic-excludes.txt`.

Report per machine: age of the last snapshot, age of the last restore test,
copies that exist, gaps. A new gap, or one that a Check or Set up closed, goes
into `todo.md` in the same round. Stale means: the snapshot is older than the schedule
promises, or the restore test is older than 6 months.

## Set up

Each step is approved on its own (§0, §3a). Root work goes through a script
for the user.

1. **Inventory what the machine would lose.** Home directories of all accounts,
   `/etc`, databases, service data (container volumes, `/var/lib`, `/var/www`),
   the list of packages and enabled units. Read `facts.md` and `NOTES.md`, then
   measure.
2. **Choose the topology:**

   | Machine | Topology | Why |
   |---|---|---|
   | Desktop or laptop with an agent | Runs restic itself | It is the only one that sees its own session data |
   | Server, appliance, unstable disk | **Pull**: the backup host streams over SSH into restic | It gets no repository password, nothing is written to its disk |
   | Read-only OS, game device | Only user data, often none | The system is reproducible |

   - **One repository per trust boundary.** Any key opens all of a repository.
     Machines the backup host pulls share its repository. A machine that pushes
     on its own gets a separate one.
   - **A client that can push must not be able to delete.** Plain SFTP write
     access lets a compromised client wipe its backups. Use pull, or an
     append-only server (`rest-server --append-only`).
3. **Write the excludes from measurements, not from an old filter.** Exclude
   only what can be downloaded or regenerated, as full paths. Patterns like
   `**/tmp` or `**/cache` also take source directories of the same name.
   Patterns are case-sensitive, so `**/cache` misses `Code Cache`.
4. **Create the password and the repository.** Generate it without printing it:

   ```bash
   mkdir -p ~/.config/restic
   ( umask 077; openssl rand -base64 33 > ~/.config/restic/password )
   restic init --repo <repo> --password-file ~/.config/restic/password
   ```

   Tell the user to store it (principle 3), including the password of a separate
   root-only repository from step 8. Before step 6 have the stored copy pasted back
   and compared: a confirmation in words does not prove the right password was saved.
5. **Dry run and review.** Run `restic backup --dry-run -vv`, save the output
   to `tmp/`, grep it, then delete it (§2).
   - Check a list that must be present (keys, config, notes, projects) and one
     that must be absent (caches, models).
   - Sum the largest entries and propose further excludes.
   - Exit code 3 means something could not be read. Find out what and decide.
6. **First real run**, in the background at low priority
   (`nice -n19 ionice -c3`), after checking the target is mounted.
7. **Verify, as a required step:**

   ```bash
   restic check --read-data-subset=5%
   restic restore latest --target tmp/restore-test --include <small-path> --verify
   diff -r <small-path> tmp/restore-test/<small-path>
   ```

   Cover at least a config directory and files with odd names. Delete the
   restored files afterwards (§2).
8. **Capture what a home backup cannot see.** A root timer or a pull stream for
   `/etc`, database dumps, and lists of packages and enabled units. Files of a
   running database are not a backup, so dump them. Keep this in a separate,
   root-only repository, because it holds password hashes and keys. A system
   service has no `$HOME`, so set `Environment=HOME=/root` or restic stops with
   "unable to locate cache directory".
9. **Schedule.** A systemd timer with `Persistent=true`, and a service with
   `ExecStartPre=/usr/bin/mountpoint -q <target>`, so an absent disk reports a
   failure. Add `OnFailure=` so that a failure is visible, and `--retry-lock`
   so that overlapping jobs wait. Retention:
   `restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --prune`.
   A monthly `restic check --read-data-subset=5%` catches damage early.

   **A unit reads and runs nothing from a git working copy.** Deploy the
   excludes to `~/.config/restic/excludes.txt` (for a root unit under
   `/etc/restic/`, with scripts in `/usr/local/sbin/`) and point the unit
   there. A change is deployed deliberately, after it is committed.
10. **Further copies.** `restic copy --from-repo <repo>` to another device and
    to an encrypted repository off site. Verify them the same way.
11. **Record.** Update `backup.md`, the row in `hosts/BACKUPS.md`, and a line in
    `NOTES.md` for what changed on the system.

### Pulling from a server

The server holds a small root-owned script that writes one stream to stdout,
and a dedicated SSH key restricted to that script in `authorized_keys`
(`command="…",restrict`). The key can then only read that stream.

```bash
restic backup --host host-2 --tag system --stdin-filename system.tar \
  --stdin-from-command -- ssh -a -o BatchMode=yes -i <key> host-2
```

Run one stream per data set (`system`, `postgres`, …), so that each can be
restored and retained on its own. `tar` keeps owners, modes and symlinks. Test
the streams with the restore step too.

## Restore

Investigate first and write nothing over live data. Restore to a new directory
and let the user compare and move.

```bash
restic snapshots --host host-1
restic find '<name>'
restic restore <id> --target <new-dir> --include <path> --verify
```

To browse, run `restic mount <dir>` and open `<dir>/snapshots/` in a file
manager. It is read-only and stays mounted until interrupted.

Whole machine, in this order: install the OS, restore `/etc` selectively (never
over `/etc` wholesale, a new install has new UUIDs and keys), reinstall
packages from the list, restore home, load database dumps, then re-enable
units. Record what was missing in `backup.md` and fix the gap.

## Common mistakes

| Mistake | Result |
|---|---|
| Copying `/etc` or `/root` without root | Owner lost, keys world-readable; sshd then refuses them |
| Excluding symlinks | No enabled units or sites after a restore |
| Mirror without history | A deletion or an encrypted file propagates to the backup on the next run |
| Mirror to a mount point on a `nofail` disk | Fills the system disk when the disk is absent |
| Passphrase stored next to the key in a backup profile | Whoever reads the backup gets into the machines |
| Treating snapshots on the same filesystem as a backup | Gone together with the disk |
| Trusting `-i` and `IdentitiesOnly=yes` to select a restricted SSH key | Keys from the agent that match `IdentityFile` in `~/.ssh/config` go first, so a timer in a session with an agent logs in unrestricted and the forced command does not apply. Use `ssh -F /dev/null -o IdentityAgent=none` and test from the unit itself, not from a shell |
| Expecting restic to skip the lock of an interrupted backup | `forget --prune` and `check` stop on it even when it is stale. Run `restic unlock` before maintenance, it removes only stale locks. A client that is often offline leaves such locks regularly |
| Treating every restic exit code 1 as a harmless network failure | A real error looks like success. Stay quiet only if the target has become unreachable |
| A unit reading excludes or scripts from a git clone | A pull or an unfinished edit silently changes what is backed up, a moved clone stops the backup, and a root unit trusts a file the user can write |
| Calling it done after the first run | Unverified: run step 7 |
| Trusting that an application's own backup runs because its timer is `enabled` | A stopped timer stays `enabled`. Check the time of the last run and of the next one |
| Copying the files of a database that the application already dumps | A live copy with no guarantee of consistency, for data that is already covered. Find out what its backup carries first, and cover only the rest |
