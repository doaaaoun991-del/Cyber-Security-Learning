# Users, groups and permissions: a secure shared workspace

**Course / module:** Linux (Arabic course): Users and Groups, File Ownership and Permissions, chmod, sudo
**Tools:** Kali Linux virtual machine, terminal
**Date:** 2026-12-08

## Objective

Set up a small shared server for a team where each person sees only what they need: developers share a project folder, one author writes reports, and an auditor can read the reports but not change them. Everyone else gets no access.

## Design

| Path | Owner | Group | Mode | Who can do what |
|---|---|---|---|---|
| `/srv/project` | root | devs | `770` (`rwxrwx---`) | devs read, write and enter. Others: nothing |
| `/srv/reports` | alice | auditors | `750` (`rwxr-x---`) | alice full access. auditors read and enter. Others: nothing |
| `/srv/reports/q4-report.txt` | alice | auditors | `640` (`rw-r-----`) | alice read and write. auditors read. Others: nothing |

| User | Groups | Role |
|---|---|---|
| alice | devs, sudo | developer and report author, the only one with `sudo` |
| bob | devs | developer |
| carol | auditors | auditor, read-only on reports |

The `/srv/reports` directory uses `750`, not `740`: a group needs the execute bit on a directory to enter it and open the files inside.

## Steps and key commands

Users and groups:

```
sudo useradd -m alice
sudo useradd -m bob
sudo useradd -m carol
sudo groupadd devs
sudo groupadd auditors
sudo usermod -aG devs alice
sudo usermod -aG devs bob
sudo usermod -aG auditors carol
sudo usermod -aG sudo alice
```

`-m` creates a home directory. `usermod -aG` appends a user to a group; without `-a` the user would be removed from the other supplementary groups.

Directories and the report file:

```
sudo mkdir /srv/project
sudo mkdir /srv/reports
sudo chown root:devs /srv/project
sudo chown alice:auditors /srv/reports
sudo chmod 770 /srv/project
sudo chmod 750 /srv/reports
sudo chown alice:auditors /srv/reports/q4-report.txt
sudo chmod 640 /srv/reports/q4-report.txt
echo "Q4 report" | sudo tee /srv/reports/q4-report.txt
```

`chown owner:group` sets the owner and group. `chmod` with a number sets the permissions for owner, group and others (4 = read, 2 = write, 1 = execute).

Passwords for the three test accounts (so I can switch to them):

```
sudo passwd alice
sudo passwd bob
sudo passwd carol
```

## Verification

Membership, taken from `id` and `getent group`:

```
uid=1004(carol) gid=1006(carol) groups=1006(carol),1010(auditors)
uid=1005(bob) gid=1007(bob) groups=1007(bob),1009(devs)
uid=1006(alice) gid=1008(alice) groups=1008(alice),27(sudo),1009(devs)

sudo:x:27:kali,alice
devs:x:1009:bob,alice
auditors:x:1010:carol
```

Final ownership and mode of the two directories:

```
$ ls -ld /srv/project /srv/reports
drwxrwx--- 2 root  devs     4096 Dec  8 08:49 /srv/project
drwxr-x--- 2 alice auditors 4096 Dec  8 09:04 /srv/reports
```

An account that is neither the owner nor in `auditors` (the lab's main account) is refused, which shows that "others" have no access:

```
$ ls -l /srv/reports
ls: cannot open directory '/srv/reports': Permission denied
$ cat /srv/reports/q4-report.txt
cat: /srv/reports/q4-report.txt: Permission denied
```

![Terminal showing the final directory modes and the access-denied result for an unrelated account](images/users-groups-permissions-final-state.png)

**Not yet verified:** the per-user tests (bob can write in `/srv/project` but cannot read the report; carol can read the report but cannot write in `/srv/reports`; alice can use `sudo` and bob cannot), and a final `ls -l` of the report file. I will add them to this write-up when I run them.

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| devs could not write in `/srv/project` | I first set `750`, which gives the group only read and execute | Changed it to `770`, confirmed with `ls -ld` |
| The report file belonged to root, so alice could not write it and carol could not read it | I created it with `sudo touch`, and I also gave it mode `510` | `chown alice:auditors`, `chmod 640`, then wrote the text with `tee` |
| I could not switch to the new users | `useradd` creates an account with no password | Set a test password for each user with `passwd` |
| `Permission denied` or `Operation not permitted` on `mkdir`, `chmod` and `useradd` | I ran them without `sudo` | Expected behavior: only root can change these. Added `sudo` |

I fixed the problems above with hints from an AI assistant (Claude). The mistakes are from my own run.

## What I learned

A file created with `sudo` belongs to root, not to me, so ownership has to be set deliberately. A directory needs the execute bit before a user or group can enter it. Group membership plus the owner, group and others bits together decide who can read, write or enter.
