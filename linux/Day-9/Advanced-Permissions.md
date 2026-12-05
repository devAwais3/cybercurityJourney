# LINUX ADVANCED PERMISSIONS AND ACCESS CONTROL DOCUMENTATION
*Maintained by Muhammad Awais*

This file continues from the basic permissions notes (read, write, execute, owner, group, others, chmod, chown). Those basics are not repeated here. It starts from the special permissions and goes up to investigating a suspicious file from a Security Operations Center (SOC) Tier 1 point of view.

## Topic Flow

1. Lab setup
2. SUID (Set User ID)
3. SGID (Set Group ID)
4. Sticky Bit
5. Finding files with special permissions
6. ACL (Access Control List)
7. sudo and the sudoers file
8. Investigating a suspicious file
9. SOC investigation scenarios
10. Cleanup
11. Commands summary

## 1. Lab Setup

The practical work uses two places:

- `/tmp/permissions-lab` for the SUID practice.
- `/shared` for the SGID, Sticky Bit, and ACL practice.

Both folders are created with `sudo`, so they are owned by root. This is why `sudo` is also used for commands inside them.

The test users `user1` to `user8` and the `developers` group already exist on this machine. First, confirm them:

```
id user1
id user2
getent group developers
```

`user1` and `user2` are used for the multi-user demonstrations. Both are members of the `developers` group.

![terminal screenshot](assets/Screenshot-1.png)

Create the lab folder and check that it exists:

```
sudo mkdir -p /tmp/permissions-lab
ls /tmp
```

![terminal screenshot](assets/Screenshot-2.png)

Set its permissions, check them, and move inside:

```
sudo chmod 755 /tmp/permissions-lab
ls -ld /tmp/permissions-lab; cd /tmp/permissions-lab
```

![terminal screenshot](assets/Screenshot-3.png)

## 2. SUID (Set User ID)

Normally, a program runs with the permissions of the user who starts it. SUID changes this: the program runs with the permissions of the file's owner instead.

Example: passwords are stored in `/etc/shadow`, a file that only root can change. Still, a normal user can run `passwd` and change their own password. This works because `passwd` is owned by root and has SUID set, so while it runs, it has root's privileges.

Important: SUID does not make the user root. Only that one program runs with the owner's privileges, and only while it is running.

### Identifying SUID

```
ls -l /usr/bin/passwd
```

The `s` in the owner's section (where `x` normally sits) shows that SUID is set.

![terminal screenshot](assets/Screenshot-4.png)

### Finding SUID files on the system

```
find / -type f -perm -4000 2>/dev/null
```

| Part | Meaning |
|---|---|
| `find /` | Search from the root directory |
| `-type f` | Only regular files |
| `-perm -4000` | Files that have the SUID bit set |
| `2>/dev/null` | Hide permission denied error messages |

The full list is long, so it was stopped with `Ctrl+C` after a few results. One of the files was then checked with `ls -l`. It is owned by root and has the `s` in the owner section, so it is a SUID file.

```
ls -l /usr/lib/openssh/ssh-keysign
```

![terminal screenshot](assets/Screenshot-5.png)

Note: running `find` without `sudo` skips folders that the user cannot open. Adding `sudo` gives a complete search.

### Setting and removing SUID

A test file is created inside the lab folder and SUID is set and removed in two ways, with letters and with numbers.

```
sudo touch test-SUID
sudo chmod 755 test-SUID
ls -l test-SUID
sudo chmod u+s test-SUID
ls -l test-SUID
sudo chmod u-s test-SUID
ls -l test-SUID
sudo chmod 4755 test-SUID
ls -l test-SUID
sudo chmod 0755 test-SUID
ls -l test-SUID
```

| Command | What it does |
|---|---|
| `chmod u+s file` | Set SUID |
| `chmod u-s file` | Remove SUID |
| `chmod 4755 file` | Set SUID using numbers (the leading 4 means SUID) |
| `chmod 0755 file` | Remove SUID using numbers (the leading 0 means no special bit) |

The permission changes from `-rwxr-xr-x` to `-rwsr-xr-x` when SUID is set, and back to `-rwxr-xr-x` when it is removed.

![terminal screenshot](assets/Screenshot-6.png)

### Small `s` versus capital `S`

If SUID is set on a file where the owner does not have execute permission, the letter shows as a capital `S`.

```
ls -l test-SUID
sudo chmod 644 test-SUID
ls -l test-SUID
sudo chmod u+s test-SUID
ls -l test-SUID
sudo chmod 4755 test-SUID
ls -l test-SUID
```

With `644` and SUID, the result is `-rwSr--r--`. After `4755`, the owner gets execute permission and it becomes a small `s`.

| Letter | Meaning |
|---|---|
| `s` | SUID is set and execute is also set |
| `S` | SUID is set but execute is missing, so the bit has no real effect |

![terminal screenshot](assets/Screenshot-7.png)

Note: this practice only shows the permission bit. An empty file does not give any real privilege.

### SOC importance

Attackers can abuse a vulnerable or wrongly configured SUID program to become root. This is called privilege escalation. A SOC analyst should check any unexpected SUID file, its owner, its location, and where it came from.

## 3. SGID (Set Group ID)

SGID works like SUID, but with groups. It has two behaviors:

| Where it is set | Behavior |
|---|---|
| On an executable file | The program runs with the group of the file |
| On a directory | New files and folders created inside get the directory's group |

The directory behavior is the more common one, so that is what is practiced here.

A team that shares one folder needs its files to belong to the team's group. Without SGID, a new file gets the creator's own primary group. With SGID on the folder, every new file gets the folder's group.

### Practical demonstration

The shared folder `/shared` is created, and a file is made inside it before any change. The group `developers` is then given to the folder, SGID is set, and a second file is created.

```
sudo mkdir /shared
sudo touch /shared/before-SGID.txt
ls -ld /shared
ls -l /shared
sudo chmod 775 /shared
ls -ld /shared
sudo chgrp developers /shared
sudo ls -ld /shared
sudo chmod g+s /shared
ls -ld /shared
sudo touch /shared/after-SGID.txt
sudo ls -l /shared
```

| Command | What it does |
|---|---|
| `chmod g+s folder` | Set SGID |
| `chmod g-s folder` | Remove SGID |
| `chgrp group folder` | Change the group of the folder |

What to notice in the output:

- After `chgrp`, the folder's group changes from `root` to `developers`.
- After `chmod g+s`, the folder shows `s` in the group section (`drwxrwsr-x`).
- `before-SGID.txt` was created before SGID, so its group is `root`.
- `after-SGID.txt` was created after SGID, so it automatically got the `developers` group.

### Finding SGID files

```
find / -type f -perm -2000 2>/dev/null
```

The screenshot below shows the whole demonstration and the `find` command output together.

![terminal screenshot](assets/Screenshot-8.png)

### SOC importance

An unexpected SGID executable, or a suspicious change in group permissions, may be an attempt to abuse group privileges.

## 4. Sticky Bit

In a shared folder where everyone has write permission, any user can delete other users' files. The Sticky Bit stops this. With it set, a user can delete or rename a file only if they own the file, own the folder, or are root.

A well known example is the `/tmp` folder, which has the Sticky Bit set.

### Practical demonstration

The `/shared` folder is first opened for everyone (`777`). A file is created by `kali` and `user1` tries to delete it, first without the Sticky Bit, then with it.

```
sudo chmod 777 /shared
ls -ld /shared; ls -l /shared
echo "any text" > /shared/file.txt
ls -l /shared
sudo -u user1 rm /shared/file.txt
ls -l /shared
sudo chmod +t /shared; ls -ld /shared
echo "any text" > /shared/file.txt
ls -l /shared
sudo -u user1 rm /shared/file.txt
sudo chmod -t /shared; ls -ld /shared
```

| Command | What it does |
|---|---|
| `chmod +t folder` | Set Sticky Bit |
| `chmod -t folder` | Remove Sticky Bit |

What happens:

1. Without the Sticky Bit (`drwxrwxrwx`), `user1` deletes the file that belongs to `kali`. The `write-protected` question appears because `user1` has no write permission on the file itself. Deleting is allowed anyway, because the folder is writable by everyone.
2. With the Sticky Bit (`drwxrwxrwt`), the same delete fails with `Operation not permitted`.
3. At the end, the Sticky Bit is removed again.

![terminal screenshot](assets/Screenshot-9.png)

### Special permissions in numeric form

Special permissions can be written as an extra number placed in front of the normal three digits.

| Number | Special permission |
|---|---|
| 4 | SUID |
| 2 | SGID |
| 1 | Sticky Bit |

```
chmod 4755 file.txt; ls -l
chmod 0755 file.txt; ls -l
chmod 2775 file.txt; ls -l
chmod 0775 file.txt; ls -l
chmod 2765 file.txt; ls -l
chmod 0765 file.txt; ls -l
chmod 1777 file.txt; ls -l
chmod 0777 file.txt; ls -l
chmod 1776 file.txt; ls -l
```

| Command | Result | Meaning |
|---|---|---|
| `chmod 4755` | `-rwsr-xr-x` | SUID is set |
| `chmod 2775` | `-rwxrwsr-x` | SGID is set |
| `chmod 2765` | `-rwxrwSr-x` | SGID is set, but the group has no execute, so it is a capital `S` |
| `chmod 1777` | `-rwxrwxrwt` | Sticky Bit is set |
| `chmod 1776` | `-rwxrwxrwT` | Sticky Bit is set, but others have no execute, so it is a capital `T` |
| `chmod 0755`, `0775`, `0777` | No `s` or `t` | The special bit is removed |

![terminal screenshot](assets/Screenshot-10.png)

### Quick comparison

| Permission | Main purpose | How it shows in `ls -l` |
|---|---|---|
| SUID | Program runs with the file owner's privileges | `s` in the owner section |
| SGID | Program uses the file's group, folders pass their group to new files | `s` in the group section |
| Sticky Bit | Stops users from deleting other users' files in shared folders | `t` at the end |

Easy memory trick: SUID is User, SGID is Group, Sticky Bit protects shared folders.

## 5. Finding Files with Special Permissions

This is the main SOC skill of this topic. These three commands check the whole system:

| What to find | Command |
|---|---|
| SUID files | `sudo find / -type f -perm -4000 2>/dev/null` |
| SGID files | `sudo find / -type f -perm -2000 2>/dev/null` |
| Sticky Bit folders | `sudo find / -type d -perm -1000 2>/dev/null` |

The SUID and SGID searches were already shown in the SUID and SGID sections above.

Do not panic about every result. Most SUID files on a normal system are expected, for example `passwd`. The aim is to spot unusual ones, such as a SUID file inside `/tmp`, `/home`, or `/usr/local/bin` that no package installed.

## 6. ACL (Access Control List)

The normal model only has owner, group, and others. Suppose a file should be readable by `user2`, but `user2` is not the owner and is not in the file's group. Giving access to others would open the file to everyone. ACL solves this by giving permission to one specific user or group without changing the owner or group.

If the commands are not found, install the package with `sudo apt install acl`.

### Viewing an ACL

A new file is created in `/shared` and made private with `600`. Then `getfacl` shows its permissions.

```
cd /shared
echo "Hello World" > file.txt
ls -l
chmod 600 file.txt; ls -l
getfacl file.txt
```

At this point there are only the basic `user`, `group`, and `other` entries, and no extra ACL entry.

![terminal screenshot](assets/Screenshot-11.png)

### Giving a specific user permission

First, `user2` is denied. Then `user2` is given read permission with ACL.

```
ls -l /shared
sudo -u user2 cat /shared/file.txt
sudo setfacl -m u:user2:r /shared/file.txt
getfacl /shared/file.txt
ls -l /shared/file.txt
sudo -u user2 cat /shared/file.txt
sudo -u user2 sh -c 'echo "user2 writing" >> /shared/file.txt'
```

| Part | Meaning |
|---|---|
| `setfacl` | Set file ACL |
| `-m` | Modify, add or change an entry |
| `u:user2` | The specific user `user2` |
| `r` | Read permission |

What to notice:

- Before the ACL, `user2` gets `Permission denied`.
- `getfacl` now shows a new line `user:user2:r--`.
- `ls -l` shows a `+` at the end of the permissions. The `+` means the file has extra ACL entries.
- After the ACL, `user2` can read the file, but writing still gives `Permission denied`, because only read was given.
- `getfacl` prints `Removing leading '/' from absolute path names`. This is a normal message.

![terminal screenshot](assets/Screenshot-12.png)

### Giving a group permission

```
ls -l
sudo setfacl -m g:developers:rw /shared/file.txt
sudo getfacl /shared/file.txt
sudo -u user1 sh -c 'echo "user1 writing" > /shared/file.txt'
sudo -u user2 cat /shared/file.txt
```

`g:developers:rw` gives the `developers` group read and write permission. Both `user1` and `user2` are in this group, so `user1` can write to the file and `user2` can read what was written.

![terminal screenshot](assets/Screenshot-13.png)

### Understanding the ACL mask

The mask is the maximum permission that named users and groups can really get. If an entry has more permission than the mask allows, the extra permission does not work.

```
ls -l
sudo setfacl -m u:user3:rwx /shared/file.txt
sudo getfacl /shared/file.txt
sudo setfacl -m m::r /shared/file.txt
sudo getfacl /shared/file.txt
```

In the first `getfacl`, the mask is `rwx`, so `user3` really has `rwx`. After the mask is changed to `r` (`m::r`), the second `getfacl` shows `user:user3:rwx` with `#effective:r--` next to it. The entry still says `rwx`, but the real permission is only `r--`. Always check the effective permission, not only the entry.

![terminal screenshot](assets/Screenshot-14.png)

### Removing ACL entries

At this point the file has ACL entries for `user1` and `user3`. `-x` removes one entry, and `-b` removes all extended entries.

```
sudo getfacl /shared/file.txt
sudo setfacl -x u:user1 /shared/file.txt
sudo getfacl /shared/file.txt
sudo setfacl -b /shared/file.txt
sudo getfacl /shared/file.txt
```

| Command | What it does |
|---|---|
| `setfacl -x u:user1 file` | Remove only the entry of `user1` |
| `setfacl -b file` | Remove all extended ACL entries |

After `-x`, the `user1` line is gone. After `-b`, only the basic `user`, `group`, and `other` entries remain.

![terminal screenshot](assets/Screenshot-16.png)

### SOC importance

An attacker may quietly give an unauthorized user access to a sensitive file using ACL. It is easy to miss, because the normal permission string barely changes (only a `+` appears). Use `getfacl` on important files to check for unexpected entries.

## 7. sudo and the sudoers File

`sudo` lets an authorized user run a command with elevated privileges, usually as root. Linux decides who is allowed using the sudo configuration, mainly the file `/etc/sudoers`.

### Checking identity and sudo privileges

```
whoami
groups
id
sudo -l
sudo -u user1 sudo -l
```

| Command | What it shows |
|---|---|
| `whoami` | The current user |
| `groups` | The groups of the current user |
| `id` | User ID, group ID, and all groups |
| `sudo -l` | What the current user is allowed to run with sudo |
| `sudo -u user1 sudo -l` | The same check, but as `user1` |

`kali` is in the `sudo` group and may run all commands. `user1` gets `Sorry, user user1 may not run sudo on kali`, because `user1` is not in the `sudo` group.

![terminal screenshot](assets/Screenshot-17.png)

### Reading the sudoers file

```
sudo grep -Ev '^#|^$' /etc/sudoers
getent group sudo
sudo -l
```

The `grep` command hides comments and empty lines, so only active rules are shown. The important lines are:

```
root    ALL=(ALL:ALL) ALL
%sudo   ALL=(ALL:ALL) ALL
```

| Part | Meaning |
|---|---|
| `%sudo` | Members of the `sudo` group (`%` means a group) |
| First `ALL` | Applies on all hosts |
| `(ALL:ALL)` | Can run as any user and any group |
| Last `ALL` | Can run any command |

In simple words, members of the `sudo` group can run any command with elevated privileges. `getent group sudo` shows who these members are. Here, only `kali` is in the group. The line `@includedir /etc/sudoers.d` tells sudo to also read the rules stored in that folder.

![terminal screenshot](assets/Screenshot-18.png)

### Extra sudo rules

```
sudo ls -l /etc/sudoers.d
```

Extra rules are stored as separate files in this folder. They are readable only by root.

![terminal screenshot](assets/Screenshot-20.png)

### Why visudo is used

Never edit `/etc/sudoers` with a normal text editor. Use `sudo visudo`. It opens a temporary copy (`/etc/sudoers.tmp`) and checks the syntax before saving. A syntax mistake in sudoers can break sudo and lock you out of administrative access.

To only check the syntax without editing anything:

```
sudo visudo -c
sudo visudo
```

The left side of the screenshot shows `visudo -c` reporting `parsed OK` for the main file and the files in `/etc/sudoers.d`. The right side shows `sudo visudo` open in the nano editor.

![terminal screenshot](assets/Screenshot-19.png)

### SOC importance

If an attacker compromises a normal account and gets sudo access, they can control the whole machine. Things to check:

1. Unexpected members of the `sudo` group (`getent group sudo`)
2. Unexpected changes in `/etc/sudoers`
3. Suspicious files in `/etc/sudoers.d/`

Having sudo is not suspicious by itself. The real question is whether that account is supposed to have it.

## 8. Investigating a Suspicious File

When an unfamiliar file is found, do not assume it is malicious. Collect evidence first. For practice, a harmless fake "unknown program" is created as a SUID copy of the normal `id` command in the home folder:

```
cp /usr/bin/id unknown-program
chmod u+s unknown-program
```

### Step 1, check permissions, owner, and times

```
ls
ls -l unknown-program
stat unknown-program
```

`ls -l` shows the SUID bit (`-rwsr-xr-x`) and that the owner is `kali`, a normal user. `stat` shows more detail: the permissions in number form (`4755`), the owner, and the times. The `Change` time is later than the `Birth` time, which shows that the permissions were changed after the file was created.

![terminal screenshot](assets/Screenshot-21.png)

### Step 2, check the file type and the hash

```
file unknown-program
sha256sum unknown-program
```

The hash is a unique fingerprint of the file. It can be searched on a reputation site such as VirusTotal. Here the hash matched a known legitimate Linux file with 0 detections out of 63. This makes sense, because the sample is a copy of the normal `id` command.

![terminal screenshot](assets/Screenshot-22.png)

### Step 3, check whether it belongs to an installed package

```
dpkg -S /usr/bin/passwd
dpkg -S unknown-program
```

The first command finds the package that owns `passwd`. The second finds nothing (`no path found`), because the file was created by hand. A file that belongs to no package is a reason to investigate more, not proof of malware.

![terminal screenshot](assets/Screenshot-23.png)

### What should look suspicious

| Red flag |
|---|
| An unfamiliar SUID file in an unusual folder |
| A new SUID file without an approved reason |
| A normal user owning a privileged executable |
| An unexpected ACL on a sensitive file |
| A suspicious change in sudo privileges |
| An executable whose ownership or permissions changed recently |

## 9. SOC Investigation Scenarios

### Scenario 1, unexpected SUID file

A server contains:

```
-rwsr-xr-x 1 root root 15000 ... /usr/local/bin/backup-tool
```

| Question | Answer |
|---|---|
| What does `s` mean? | SUID is set, so the program runs with root's privileges |
| Why is it sensitive? | A bug in it could let any user gain root |
| How to investigate? | `ls -l`, `stat`, `file`, `sha256sum`, `dpkg -S` |
| Is the system compromised? | Not automatically. Verify origin, purpose, and approval first |

### Scenario 2, unauthorized ACL access

A sensitive configuration file shows this ACL entry:

```
user:awais:rwx
```

| Question | Answer |
|---|---|
| What does it mean? | The user awais has read, write, and execute access on the file |
| Why is it suspicious? | awais may not be supposed to access it, and ACL entries are easy to miss |
| How to investigate? | `getfacl filename` |
| How to remove it? | `setfacl -x u:awais filename` |

## 10. Cleanup

After finishing, remove what was created in this lab:

```
cd ~
sudo rm -rf /tmp/permissions-lab /shared
rm ~/unknown-program
```

The users `user1` to `user8` and the `developers` group were already there, so they are kept. The ACL entries were on `/shared/file.txt`, so they are removed together with `/shared`.

## 11. Commands Summary

| Command | Variants used |
|---|---|
| `chmod` | `chmod u+s`, `chmod u-s`, `chmod g+s`, `chmod +t`, `chmod -t`, `chmod 4755`, `chmod 2775`, `chmod 1777`, `chmod 0755` |
| `chgrp` | `sudo chgrp developers /shared` |
| `find` | `find / -type f -perm -4000 2>/dev/null`, `find / -type f -perm -2000 2>/dev/null`, `find / -type d -perm -1000 2>/dev/null` |
| `ls` | `ls -l`, `ls -ld` |
| `id`, `getent` | `id user1`, `getent group developers`, `getent group sudo` |
| `getfacl` | `getfacl file` |
| `setfacl` | `setfacl -m u:user2:r file`, `setfacl -m g:developers:rw file`, `setfacl -m m::r file`, `setfacl -x u:user1 file`, `setfacl -b file` |
| `whoami`, `groups`, `id` | Check current user identity and group membership |
| `sudo` | `sudo -l`, `sudo -u user1 command` |
| `visudo` | `sudo visudo`, `sudo visudo -c` |
| `grep` | `sudo grep -Ev '^#\|^$' /etc/sudoers` |
| `stat`, `file`, `sha256sum` | File investigation commands |
| `dpkg` | `dpkg -S path` |
