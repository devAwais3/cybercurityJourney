# Linux Services, Processes, and systemd

*Maintained by Muhammad Awais*

## Table of Contents

1. [Why This Topic Matters](#1-why-this-topic-matters)
2. [Foundations: Programs, Executables, Processes, Daemons, and Services](#2-foundations-programs-executables-processes-daemons-and-services)
3. [What Is systemd?](#3-what-is-systemd)
4. [Units and Unit Types](#4-units-and-unit-types)
5. [Using systemctl to Manage Services](#5-using-systemctl-to-manage-services)
6. [Active State vs Enablement State](#6-active-state-vs-enablement-state)
7. [Masked, Static, Indirect, and Preset States](#7-masked-static-indirect-and-preset-states)
8. [Unit Files: Sections and Directives](#8-unit-files-sections-and-directives)
9. [Unit File Locations, FragmentPath, and Drop-ins](#9-unit-file-locations-fragmentpath-and-drop-ins)
10. [systemctl cat vs systemctl show](#10-systemctl-cat-vs-systemctl-show)
11. [Dependencies and Reverse Dependencies](#11-dependencies-and-reverse-dependencies)
12. [Service Configuration vs Application Configuration](#12-service-configuration-vs-application-configuration)
13. [Processes: PID, PPID, and Process Relationships](#13-processes-pid-ppid-and-process-relationships)
14. [Process Investigation Commands](#14-process-investigation-commands)
15. [Command Lines, Arguments, and the /proc Filesystem](#15-command-lines-arguments-and-the-proc-filesystem)
16. [Process States and STAT Indicators](#16-process-states-and-stat-indicators)
17. [Signals and the kill Command](#17-signals-and-the-kill-command)
18. [The Linux Boot Process](#18-the-linux-boot-process)
19. [Targets and the Default Operating State](#19-targets-and-the-default-operating-state)
20. [systemctl vs service](#20-systemctl-vs-service)
21. [Common Confusions and Corrections](#21-common-confusions-and-corrections)
22. [Final Summary](#22-final-summary)
23. [Command Reference](#23-command-reference)

---

# 1. Why This Topic Matters

When you investigate a Linux machine, you need to know what is running, why it is running, which account owns it, how it started, and whether it is expected.

Consider a potentially compromised Linux server where you notice:

- An unfamiliar program running in the background.
- A process consuming 95–98% CPU.
- An unknown service configured to start after every reboot.
- A process running under the `root` account.
- A process launched by a web-server account such as `www-data`.
- A suspicious process communicating with an external IP address.
- An important service that has unexpectedly failed.

These observations are investigation leads. None of them proves compromise on its own. A SOC Analyst gathers evidence and context before deciding what an event means.

This topic develops the ability to:

1. Understand services, daemons, programs, and processes.
2. Understand systemd and how it manages services.
3. Check whether a service is running, stopped, enabled, disabled, failed, or masked.
4. Read systemd service configuration.
5. Identify the executable a service launches.
6. Understand dependencies and startup ordering.
7. Find a process's PID, PPID, owner, command line, executable, and working directory.
8. Understand process states and signals.
9. Connect a suspicious service to its associated processes.
10. Understand how the Linux boot process reaches the point where services can run.

---

# 2. Foundations: Programs, Executables, Processes, Daemons, and Services

These terms are related but not interchangeable. The differences matter during investigation.

## 2.1 Program and executable

A **program** is software written to perform a task. An **executable** is a file the operating system can run as a program.

Examples on Kali:

```bash
/usr/bin/ls
/usr/bin/python3
/usr/bin/firefox
/usr/sbin/sshd
```

An executable exists on disk whether or not it is running.

```bash
which ls                 # shows where the shell finds the command
file /usr/bin/ls         # shows the file type
ls -l /usr/bin/ls        # shows permissions
```

Illustrative permission string:

```text
-rwxr-xr-x
```

The `x` bit means the corresponding permission class may execute the file. Permissions are not the only factor in whether a file runs, but they are part of it.

An executable does not have to be a service. Firefox is an executable application, but it is normally launched interactively rather than running as a system service.

![which, where, file, and ls -l output for /usr/bin/ls](assets/Screenshot-1.png)

## 2.2 Process

A **process** is a running instance of a program. Running `firefox` causes Linux to create one or more processes for it.

Other examples: a terminal shell, an SSH server, a Python script, a web server, a package update.

Every process has a **Process ID (PID)**, which identifies that particular running process.

```text
PID     COMMAND
1024    firefox
1200    sshd
1500    python3
```

A process exists only while it is active. The kernel may later reuse a PID for a different process, so a PID is not a permanent identity.

![ps output, pgrep for firefox, and a kill -15 example](assets/Screenshot-2.png)

## 2.3 Daemon

A **daemon** is a background process that performs work without continuous interaction from a user. Examples:

- `sshd`: SSH server daemon.
- `cron`: scheduled-task daemon.
- Background monitoring processes.

Many daemon names end in `d`, but this is a naming convention only. Daemons usually show `?` in the TTY column because they are not attached to a terminal.

![pgrep, ps -p with PPID and TTY columns, and ps -ef output](assets/Screenshot-3.png)

## 2.4 Service

A **service** is functionality provided by software, usually as a background component managed by the operating system.

| Service | Purpose |
|---|---|
| SSH | Allows remote login |
| Apache | Serves websites |
| Cron | Runs scheduled tasks |
| NetworkManager | Manages network connections |
| Bluetooth | Manages Bluetooth functionality |
| PostgreSQL | Provides database functionality |
| Logging service | Collects and manages system logs |

A service does not always provide features to other machines. Cron, for example, provides scheduled-task functionality and does not need to accept remote connections.

![systemctl list-units output listing service units](assets/Screenshot-4.png)

## 2.5 Summary of terms

| Term | Meaning |
|---|---|
| Program | Software designed to perform a task |
| Executable | A file the operating system can run as a program |
| Process | A running instance of a program |
| Daemon | A background process that works without continuous user interaction |
| Service | A system function or background task provided by software |
| PID | Identifier of a particular process |

A process is not automatically a service. Running `ls` creates a process, but `ls` is not a background service.

A service may have one or more processes. Some services do not keep a daemon alive: a `Type=oneshot` service runs a task and exits.

## 2.6 Putting the concepts together: SSH

| Concept | SSH example |
|---|---|
| Program / executable | `/usr/sbin/sshd` |
| Process | A running instance of `sshd`, with a PID |
| Daemon | `sshd` running in the background and waiting for connections |
| Service | SSH remote-login functionality |
| systemd service unit | `ssh.service` |

`ssh.service` is not the SSH executable. It is the systemd object that describes how systemd manages the SSH service.

![which ssh/sshd, pgrep ssh, and list-units filtered to ssh.service](assets/Screenshot-5.png)

---

# 3. What Is systemd?

`systemd` is the system and service manager used by many modern Linux distributions, including Kali. It coordinates userspace activity:

1. Starting essential system components during boot.
2. Starting, stopping, and managing services.
3. Tracking unit states.
4. Handling relationships and ordering between units.
5. Managing system startup and shutdown.
6. Managing other unit types, not only services.

## 3.1 systemd and PID 1

On a normal systemd-based Kali installation, systemd is the first userspace process and has PID 1.

```bash
ps -p 1 -f
systemctl --version
```

Illustrative output:

```text
UID     PID  PPID  CMD
root      1     0  /sbin/init
```

The displayed path may be `/sbin/init` because that path points to the systemd executable. The key point is that systemd normally runs as PID 1.

![systemctl --version, ps -p 1 -f, and file checks on the init binary](assets/Screenshot-6.png)

## 3.2 What is systemctl?

`systemctl` is the command-line client that communicates with systemd. An administrator uses it to:

- Inspect service status.
- Start, stop, restart, and reload services.
- Enable and disable automatic startup.
- Mask and unmask units.
- Inspect unit files and properties.
- Inspect dependencies.
- List services, sockets, timers, targets, and other units.

```bash
sudo systemctl status ssh
```

- `sudo`: run with administrative privileges.
- `systemctl`: the systemd management client.
- `status`: show the unit's current state.
- `ssh`: the unit being managed.

`systemctl` is the management interface. It does not become the SSH server itself.

![whatis systemctl and systemctl status ssh output](assets/Screenshot-7.png)

---

# 4. Units and Unit Types

## 4.1 What is a unit?

A **unit** is an object that systemd manages. Each unit has a name whose suffix identifies its type. Units define how systemd manages each resource on the system.

A unit is not necessarily a running process. Examples:

- `ssh.service`: service unit managing the SSH server.
- `apt-daily.timer`: timer unit that triggers scheduled package-management activity.
- `home.mount`: mount unit representing a mounted filesystem.
- `multi-user.target`: target unit grouping units for a multi-user system state.
- `ssh.socket`: socket unit for a communication socket.

| Unit type | Purpose | Example |
|---|---|---|
| `.service` | Manages a service or task | `ssh.service` |
| `.socket` | Manages a communication socket | `example.socket` |
| `.timer` | Triggers scheduled activity | `apt-daily.timer` |
| `.mount` | Represents a mounted filesystem | `home.mount` |
| `.target` | Groups units into a system state or milestone | `multi-user.target` |
| `.path` | Monitors filesystem paths | A watched directory |

This topic focuses on `.service` units. Socket units are introduced only to clarify the difference between a socket and a service; socket activation is left for further study.

![systemctl list-units output for service, socket, and timer units](assets/Screenshot-8.png)

## 4.2 Why units are useful

systemd manages networking, SSH, cron, logging, and other components through their units and the relationships between them. Keep these four things distinct:

- `ssh.service`: systemd unit.
- `/usr/sbin/sshd`: executable.
- A running `sshd` instance: process.
- SSH remote login: functionality the service provides.

---

# 5. Using systemctl to Manage Services

The examples use `ssh`. On Kali the unit is `ssh.service`, and systemctl accepts the short name `ssh`.

## 5.1 Check service status

```bash
systemctl status service-name
```

![systemctl status apache2 output for an inactive service](assets/Screenshot-10.png)

Important fields:

| Field | Meaning |
|---|---|
| `name.service` | Unit name |
| `Loaded` | Whether systemd has loaded the unit definition, and the unit file path |
| `Active` | General runtime state |
| `active (running)` | Service is currently running |
| `Docs` | Documentation reference |

Common runtime states:

- `active (running)`: service is running.
- `inactive (dead)`: service is not currently running.
- `failed`: service encountered a failure.
- `activating`: service is starting.
- `deactivating`: service is stopping.

A stopped service needs context. A service being stopped is not automatically suspicious.

## 5.2 List loaded service units

```bash
systemctl list-units --type=service
systemctl list-units --type=service --all
systemctl list-units --type=service --state=running
```

![systemctl list-units --type=service output](assets/Screenshot-9.png)

`--all` includes inactive units:

![list-units --all output](assets/Screenshot-11.png)

`--state=running` shows only running units:

![list-units filtered to running services](assets/Screenshot-12.png)

To check failed or inactive units:

```bash
systemctl --failed
systemctl list-units --type=service --state=dead
systemctl list-units --type=service --state=inactive
systemctl list-units --type=service --state=not-found
```

`dead` and `inactive` return the same results.

![failed, dead, inactive, and not-found listings](assets/Screenshot-13.png)

**Important distinction:** `list-units` shows units currently loaded into systemd's manager. It does not necessarily show every unit file installed on the machine. For installed unit files and their enablement states, use `list-unit-files` (next section).

## 5.3 List installed unit files

```bash
systemctl list-unit-files --type=service
systemctl list-unit-files --type=service --state=disabled
systemctl list-unit-files --type=service --state=enabled
systemctl list-unit-files --type=service --state=masked
```

![systemctl list-unit-files --type=service output](assets/Screenshot-14.png)

Filtering by state:

![list-unit-files filtered to disabled units](assets/Screenshot-15.png)

![enabled and masked unit-file listings](assets/Screenshot-16.png)

## 5.4 Start a service

```bash
sudo systemctl start ssh
systemctl status ssh
systemctl is-active ssh
```

`start` affects the current runtime state only. It does not configure automatic startup at boot.

![start ssh, status, and is-active output](assets/Screenshot-17.png)

## 5.5 Restart and reload

```bash
sudo systemctl restart ssh
sudo systemctl reload apache2
```

| Operation | What it does |
|---|---|
| `restart` | Stops and starts the service again. May interrupt existing connections or application activity. |
| `reload` | Asks the running service to reload its configuration without a full stop-and-start cycle. Works only if the service supports reload. |

Use a restart when the service needs a fresh start, for example after a configuration change that requires it. If unsure whether a service supports reload, inspect its unit file and documentation.

![restart and reload commands with is-active checks](assets/Screenshot-18.png)

## 5.6 Stop a service

```bash
sudo systemctl stop ssh
systemctl status ssh
```

A successfully stopped service normally shows an inactive state.

![stop ssh and stop apache2 with is-active verification](assets/Screenshot-19.png)

## 5.7 Enable a service

```bash
sudo systemctl enable ssh
```

`enable` configures automatic startup through the unit's `[Install]` section, usually by creating symlinks under a target's `.wants` directory. **Enable does not start the service immediately.**

To enable and start in one step:

```bash
sudo systemctl enable --now ssh
```

`--now` also performs the immediate start.

## 5.8 Disable a service

```bash
sudo systemctl disable ssh
```

This removes normal automatic-start configuration. **Disable does not stop a service that is already running.**

To disable and stop in one step:

```bash
sudo systemctl disable --now ssh
```

![enable and disable output showing symlink creation and removal](assets/Screenshot-20.png)

## 5.9 The four essential operations

| Command | Starts/stops now? | Changes automatic startup? |
|---|---|---|
| `start` | Starts now | No |
| `stop` | Stops now | No |
| `enable` | Does not necessarily start now | Configures automatic startup |
| `disable` | Does not necessarily stop now | Removes normal automatic startup |

A service can therefore be active but disabled, or inactive but enabled. These are not contradictory states; they answer two different questions.

---

# 6. Active State vs Enablement State

Two separate questions apply to every service:

1. **Is the service running now?**
2. **Is it configured to start automatically?**

```bash
systemctl is-active ssh     # active or inactive
systemctl is-enabled ssh    # enabled, disabled, static, masked, or indirect
```

- `active` describes current runtime activity.
- `enabled` describes automatic-start configuration.
- A service may be active without being enabled.
- A service may be enabled while currently inactive.

![enable --now, is-active, is-enabled, and disable --now sequence](assets/Screenshot-21.png)

---

# 7. Masked, Static, Indirect, and Preset States

These states appear in the same output but describe different situations.

## 7.1 Masked

A masked unit is blocked from normal activation. Systemd implements a mask by linking the unit name to `/dev/null`:

```text
ssh.service  --->  /dev/null
```

`/dev/null` discards anything written to it, so systemd cannot load the unit in the normal way.

```bash
sudo systemctl mask ssh
sudo systemctl start ssh      # fails: Unit ssh.service is masked
sudo systemctl unmask ssh
sudo systemctl start ssh
```

To unmask, then enable and start in one step:

```bash
sudo systemctl unmask ssh
sudo systemctl enable --now ssh
```

**Masking and stopping are separate.** Masking does not necessarily stop a process that was already running when the unit was masked.

| Operation | Meaning |
|---|---|
| Disable | Removes normal automatic-start configuration |
| Stop | Stops a currently running service |
| Mask | Blocks normal systemd activation |
| Unmask | Removes the mask |

![mask, is-enabled, failed start, and unmask sequence](assets/Screenshot-22.png)

## 7.2 Disabled

A disabled unit is installed but not configured for automatic startup. It can still be started manually. **Disabled does not mean broken or permanently unavailable.**

## 7.3 Static

A static unit has no usable `[Install]` configuration for enabling it directly. Example:

```ini
[Unit]
Description=Helper Service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/helper-tool
```

Trying to enable it directly:

```bash
sudo systemctl enable name.service
```

normally reports that the unit has no installation configuration. The unit is not necessarily broken. It can be started manually, or another unit may pull it in as a dependency.

- Static does not mean inactive.
- Static does not mean broken.
- Static does not mean suspicious.
- Static means the unit cannot be enabled directly through its own installation configuration.

![enable attempt on a static unit, and hardening settings from a unit file](assets/Screenshot-24.png)

## 7.4 Indirect

An indirect unit is enabled through another unit, an alias, or a related installation relationship. For example, an `Also=` directive in `[Install]` can cause another unit to be enabled alongside it. Indirect is not the same as static.

## 7.5 Preset

A **preset** is the system's default policy for whether a unit should be enabled. Example from `list-unit-files`:

```text
UNIT FILE       STATE      PRESET
docker.service  disabled   enabled
```

- `STATE=disabled`: Docker is not currently configured for automatic startup.
- `PRESET=enabled`: the default policy recommends enabling it.

A preset is a recommendation. It does not mean the service is enabled or running, and it does not change the actual state by appearing in a listing.

![docker status with preset value, and unit-file listing](assets/Screenshot-23.png)

## 7.6 Quick comparison

| State / result | Meaning |
|---|---|
| `enabled` | Configured for automatic startup |
| `disabled` | Not configured for normal automatic startup |
| `static` | Cannot normally be enabled directly |
| `masked` | Normal systemd activation is blocked |
| `indirect` | Enabled through another unit or related installation configuration |
| `preset=enabled` | Default policy recommends enabling |
| `preset=disabled` | Default policy recommends disabling |

---

# 8. Unit Files: Sections and Directives

## 8.1 What is a unit file?

A unit file is a configuration file that describes a unit to systemd. A service unit file tells systemd what the service is, how it relates to other units, which program to start, how to manage it, and how it connects to automatic startup.

The exact SSH unit file on your system may differ. Inspect your own system rather than assuming every distribution uses identical settings.

```bash
systemctl cat ssh
```

![systemctl cat ssh showing the unit file](assets/Screenshot-25.png)

A service unit has three main sections:

| Section | Question it answers |
|---|---|
| `[Unit]` | What is this unit, and how is it related to other units? |
| `[Service]` | What program should systemd run, and how should it manage it? |
| `[Install]` | How should this unit be connected for automatic startup? |

The directives depend on the unit type. Service-specific directives should not be assumed to apply to timer, mount, socket, or target units.

## 8.2 The [Unit] section

```ini
[Unit]
Description=My Backup Program
After=network.target
```

- `Description=`: human-readable description.
- `After=network.target`: startup ordering. This unit starts after `network.target` when both are part of the same startup transaction.

**Important:** `After=` does not pull in or start `network.target`. Ordering and dependency are separate concepts (see Section 11).

## 8.3 The [Service] section

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-tool
Restart=on-failure
```

### `Type=`

`Type=` tells systemd how to decide that the service has started.

| Type | General meaning |
|---|---|
| `simple` | Considered started when the main process is launched |
| `exec` | Considered started after the executable has successfully started |
| `forking` | The initial process forks and exits; used by traditional daemonizing programs |
| `oneshot` | Runs a task that may exit after completing |
| `notify` | The service sends a readiness notification to systemd |
| `idle` | Delays execution until other jobs have been dispatched |

The correct type depends on how the program behaves. Do not assume all services use the same type.

### `ExecStart=`

```ini
ExecStart=/usr/sbin/sshd -D
```

| Part | Meaning |
|---|---|
| `ExecStart` | Directive that specifies the start command |
| `/usr/sbin/sshd` | Executable path |
| `-D` | Command-line argument |

`ExecStart` is not the command you type. You type `sudo systemctl start ssh`, and systemd runs the configured `ExecStart` invocation.

### `Restart=`

```ini
Restart=on-failure
```

Tells systemd to restart the service under the configured failure conditions, subject to systemd's restart rules and limits. Not every exit will trigger a restart.

## 8.4 The [Install] section

```ini
[Install]
WantedBy=multi-user.target
```

This section is used by commands such as:

```bash
sudo systemctl enable backup-tool.service
```

When the unit is enabled, systemd uses this section to connect it to the appropriate target, usually through symlinks.

**Important:** `[Install]` does not mean "start the program now." It describes how the unit is connected when enabled.

---

# 9. Unit File Locations, FragmentPath, and Drop-ins

## 9.1 Common unit locations

| Directory | Main purpose |
|---|---|
| `/usr/lib/systemd/system/` | Vendor / package-provided unit files on many distributions |
| `/lib/systemd/system/` | Vendor unit files on some distributions; may be a symlink to `/usr/lib/systemd/system/` |
| `/etc/systemd/system/` | Administrator-managed unit files, overrides, drop-ins, and enablement symlinks |
| `/run/systemd/system/` | Runtime unit definitions and overrides; temporary and normally cleared at reboot |

Examples:

```text
/usr/lib/systemd/system/ssh.service          # package-provided unit
/etc/systemd/system/custom-monitor.service   # administrator-created unit
/etc/systemd/system/ssh.service.d/           # drop-in directory for ssh
```

`/etc/systemd/system/` deserves close attention during investigations, because it holds custom units, overrides, and enablement links.

To see the actual search paths on your system:

```bash
systemd-analyze unit-paths
```

This is more reliable than assuming a fixed layout.

![systemd-analyze unit-paths and directory listings](assets/Screenshot-26.png)

## 9.2 FragmentPath

```bash
systemctl show ssh -p FragmentPath
```

Illustrative output:

```text
FragmentPath=/usr/lib/systemd/system/ssh.service
```

`FragmentPath` identifies the main unit file. It is not necessarily every file that influences the effective configuration, because drop-ins may also apply.

To read the main file, use `cat` on the known path, or:

```bash
systemctl cat ssh
```

![FragmentPath query and cat of the unit file](assets/Screenshot-27.png)

## 9.3 Drop-in files

A **drop-in file** adds or overrides selected settings of an existing unit without replacing the vendor file.

Suppose the package unit contains:

```ini
[Service]
ExecStart=/usr/bin/example
Restart=no
```

An administrator wants a different restart policy. Editing the vendor file directly is discouraged, because a package update can replace it. Instead, create:

```text
/etc/systemd/system/example.service.d/custom.conf
```

with:

```ini
[Service]
Restart=always
```

systemd combines the original unit and applicable drop-ins to determine the effective configuration. A drop-in is not a complete replacement; it adds or overrides selected settings.

```bash
systemctl cat example.service                  # main unit and drop-ins together
systemctl show example.service -p DropInPaths  # drop-ins systemd recognizes
sudo systemctl edit example.service            # create or modify an override
```

Do not edit a real service such as SSH as a practice exercise unless there is a specific reason and a tested rollback plan.

![DropInPaths queries returning empty results](assets/Screenshot-28.png)

The screenshot shows empty `DropInPaths=` values because the checked units have no drop-in files.

---

# 10. systemctl cat vs systemctl show

These commands look similar but answer different questions.

## 10.1 systemctl cat

```bash
systemctl cat ssh
```

Displays the unit-file contents systemd uses, including applicable drop-ins. The first line identifies the source file:

```text
# /usr/lib/systemd/system/ssh.service
```

Simplified example:

```ini
[Unit]
Description=OpenBSD Secure Shell server
After=network.target

[Service]
Type=notify
ExecStart=/usr/sbin/sshd -D
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Use `systemctl cat` to answer:

- What does the unit file say?
- What is the `ExecStart` command?
- Which directives are configured?
- Are there drop-in files?
- Which dependency and ordering directives are present?

![systemctl cat ssh output](assets/Screenshot-29.png)

## 10.2 systemctl show

```bash
systemctl show ssh
```

Displays properties that systemd reports for the unit. The output reflects the loaded configuration and current runtime state.

Illustrative output:

```text
Id=ssh.service
Names=ssh.service
Description=OpenBSD Secure Shell server
LoadState=loaded
ActiveState=active
SubState=running
FragmentPath=/usr/lib/systemd/system/ssh.service
MainPID=1234
User=root
Restart=on-failure
```

Important properties:

| Property | Meaning |
|---|---|
| `Id` | Canonical unit name |
| `Names` | Names and aliases for the unit |
| `Description` | Human-readable description |
| `LoadState` | Whether the unit definition is loaded |
| `ActiveState` | General runtime state |
| `SubState` | More specific runtime state |
| `FragmentPath` | Main unit-file path |
| `MainPID` | Main process ID, if applicable |
| `User` | Configured service user, if set |
| `Restart` | Restart policy |

Request specific properties with `-p`, which can be repeated:

```bash
systemctl show ssh -p MainPID
systemctl show ssh -p MainPID -p User -p ExecStart
```

`MainPID` is runtime information. It is not written as a fixed value in the unit file.

![systemctl show output for apache2 properties](assets/Screenshot-30.png)

## 10.3 Comparison

| `systemctl cat` | `systemctl show` |
|---|---|
| Displays unit-file contents | Displays systemd-reported unit properties |
| Shows configuration directives | Shows interpreted and runtime properties |
| Useful for reading `ExecStart` | Useful for finding `MainPID` |
| Shows applicable drop-in contents | Can show `DropInPaths` and other properties |

Memory aid:

- `cat` = what do the unit files say?
- `show` = what properties does systemd currently report?

---

# 11. Dependencies and Reverse Dependencies

## 11.1 What is a dependency?

A service may need another unit. systemd records relationships between units so it can decide what starts and in what order.

A simplified example:

```ini
[Unit]
Requires=network.service
After=network.service
```

This expresses two separate relationships:

1. `Requires=` pulls in the required unit and creates a stronger dependency.
2. `After=` sets the startup order.

## 11.2 Key directives

| Directive | Purpose | Example |
|---|---|---|
| `Requires=` | Strong dependency. The required unit is pulled into the transaction, and its failure or stop affects the dependent unit. | `Requires=network.service` |
| `Wants=` | Weak dependency. systemd tries to start the wanted unit, but its failure does not normally prevent the requesting unit from starting. | `Wants=network.service` |
| `After=` | Startup ordering: start this unit after the named unit | `After=network.target` |
| `Before=` | Startup ordering in the opposite direction | `Before=another.service` |

## 11.3 Requires vs Wants vs After vs Before

Dependency (`Requires=`, `Wants=`) and ordering (`After=`, `Before=`) are separate concepts. The example below uses both:

```ini
Requires=network.service
After=network.service
```

Together they mean: the network unit is required, and this unit starts after it.

![systemctl cat graphical.target showing Requires= and Wants=](assets/Screenshot-31.png)

## 11.4 Inspect dependencies

```bash
systemctl list-dependencies ssh              # what does this unit need?
systemctl list-dependencies --reverse ssh    # what needs this unit?
```

The output shows dependency relationships, not every `After=` or `Before=` directive. Ordering and dependency are different.

![list-dependencies and reverse dependencies for ssh and apache2](assets/Screenshot-32.png)

## 11.5 Why this matters

Dependencies and reverse dependencies can reveal other units in the same startup chain or application group. Questions to ask:

- Which components are related?
- Does another unit pull in the suspicious service?
- Does the suspicious service depend on an unfamiliar component?
- Were the units installed or configured together?
- Does the relationship make sense for the software?

A dependency relationship is an investigative clue, not proof of malicious activity.

---

# 12. Service Configuration vs Application Configuration

The difference between the systemd unit and the application's own configuration is central to this topic. The SSH example makes it concrete.

## 12.1 systemd service configuration

```bash
systemctl cat ssh
```

This is the systemd unit configuration. It describes how systemd runs and manages SSH, including the command to execute, the user, restart behaviour, dependencies, and installation relationships.

![systemctl cat ssh and the /etc/ssh directory](assets/Screenshot-33.png)

## 12.2 SSH server application configuration

```bash
cat /etc/ssh/sshd_config
```

This controls the SSH server itself, for example:

- Which port the server listens on.
- Whether root login is permitted.
- Whether password authentication is allowed.
- Which authentication methods are accepted.

The exact settings on your machine may differ. Do not copy example security settings into a production system without understanding their effect and testing access.

## 12.3 SSH client configuration

```bash
cat /etc/ssh/ssh_config
```

This controls client-side defaults and connection preferences.

| File | Purpose |
|---|---|
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/ssh/ssh_config` | SSH client configuration |

## 12.4 How the pieces work together

| Component | Role |
|---|---|
| `ssh.service` | systemd unit that manages SSH |
| Unit file | Tells systemd how to manage the service |
| `/usr/sbin/sshd` | SSH server executable |
| `/etc/ssh/sshd_config` | SSH server behaviour settings |
| `/etc/ssh/ssh_config` | SSH client behaviour settings |
| Running `sshd` process | The server process, with a PID |

The same distinction applies to other software. Apache has a systemd unit and its own configuration under `/etc/apache2/`. NetworkManager has a systemd unit and its own configuration. systemd unit files are not application configuration files.

---

# 13. Processes: PID, PPID, and Process Relationships

## 13.1 PID

PID means **Process ID**. Every running process has one.

```text
PID     COMMAND
1       systemd
800     sshd
1200    firefox
1500    python3
```

To display the PID of your current shell:

```bash
echo $$
```

`$$` is a shell variable holding the current shell's PID.

## 13.2 PPID

PPID means **Parent Process ID**. A process that creates another process is the parent; the new process is its child.

```text
systemd
   |
   └── sshd
         |
         └── sshd session
               |
               └── bash
```

Illustrative process listing (values are examples, not recorded output):

```text
UID    PID   PPID  CMD
root     1      0  /sbin/init
root   800      1  /usr/sbin/sshd
user1  900    800  sshd: user1
user1  910    900  bash
```

```bash
ps -ef     # full format, includes the PPID column
```

## 13.3 Why parent-child relationships matter

The parent process helps explain how a process was launched. For example, an unexpected shell created by a web-server process deserves investigation. It is not automatically malicious, because legitimate tools and applications also create child processes. The relationship is context that guides the investigation.

---

# 14. Process Investigation Commands

## 14.1 ps aux

```bash
ps aux
```

| Option | Meaning |
|---|---|
| `a` | Include processes associated with terminals, across users |
| `u` | User-oriented output format |
| `x` | Include processes without a controlling terminal |

| Column | Meaning |
|---|---|
| `USER` | Account running the process |
| `PID` | Process ID |
| `%CPU` | CPU utilization |
| `%MEM` | Memory utilization |
| `VSZ` | Virtual memory size |
| `RSS` | Resident memory size |
| `TTY` | Associated terminal |
| `STAT` | Process state |
| `START` | Start time |
| `TIME` | CPU time consumed |
| `COMMAND` | Command and arguments |

![ps and ps aux output](assets/Screenshot-34.png)

## 14.2 ps -ef

```bash
ps -ef
```

| Option | Meaning |
|---|---|
| `-e` | Select all processes |
| `-f` | Full-format listing |

The output includes the PPID column, which is useful for parent-child investigation.

![ps -ef output with PPID column](assets/Screenshot-35.png)

## 14.3 Search with grep or pgrep

```bash
ps aux | grep ssh
pgrep -a ssh
```

`ps aux | grep ssh` may also list the `grep ssh` process itself, because its command line contains the search term. `pgrep -a ssh` avoids this and is more direct.

![ps aux grep ssh and pgrep -a ssh output](assets/Screenshot-36.png)

## 14.4 top

```bash
top
```

`top` gives a live view of processes and resource usage.

| Key | Function |
|---|---|
| `q` | Quit |
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `k` | Send a signal to a process (verify the PID first) |
| `1` | Show individual CPU cores |

SOC use: when a server becomes slow, `top` helps identify processes consuming unusually high CPU or memory.

## 14.5 htop

```bash
htop
```

`htop` is an interactive monitor with colour-coded output, process filtering, process-tree views, and process management. Install it if missing:

```bash
sudo apt update
sudo apt install htop
```

`top` is more likely to be present by default; `htop` is a useful addition.

![top (left) and htop (right)](assets/Screenshot-37.png)

## 14.6 pstree

```bash
pstree
pstree -p     # include PIDs
```

Displays processes as a tree. If `pstree` is missing, install the `psmisc` package:

```bash
sudo apt install psmisc
```

![pstree and pstree -p output](assets/Screenshot-38.png)

## 14.7 pgrep

```bash
pgrep ssh               # matching PIDs
pgrep -a ssh            # PIDs with full command lines
pgrep -u user1          # processes owned by user1
pgrep -u user1 -l       # processes owned by user1, with names
```

| Option | Meaning |
|---|---|
| `-a` | Show PID and full command line |
| `-u user1` | Select processes owned by the specified user |
| `-l` | Show process names |

![pgrep -u output](assets/Screenshot-39.png)

## 14.8 pidof

```bash
pidof sshd
```

Returns the PIDs associated with a program name.

![pidof output for several programs](assets/Screenshot-40.png)

**pgrep vs pidof:** `pgrep` searches by name or pattern and supports selection options (user, full command line). `pidof` looks up PIDs by exact program name.

---

# 15. Command Lines, Arguments, and the /proc Filesystem

## 15.1 Executable vs argument vs command line

```bash
python3 backup.py --output /tmp/result.txt
```

| Part | Meaning |
|---|---|
| `python3` | Executable |
| `backup.py` | Script argument |
| `--output /tmp/result.txt` | Additional arguments |
| Entire invocation | Command line |

Two processes can share an executable and run different scripts:

```text
python3 script.py
python3 /tmp/practice.py
```

![python3 executable and script-argument examples](assets/Screenshot-41.png)

The process name alone is not enough. Inspect the full command line.

## 15.2 Inspect one process

```bash
ps -p PID -f
ps -p PID -o pid,ppid,user,group,stat,lstart,cmd
```

| Field | Meaning |
|---|---|
| `pid` | Process ID |
| `ppid` | Parent process ID |
| `user` | Process owner |
| `group` | Process group |
| `stat` | Process state |
| `lstart` | Start time |
| `cmd` | Command and arguments |

![pgrep and ps -p output for a sleep process](assets/Screenshot-42.png)

## 15.3 The /proc filesystem

`/proc` is a virtual filesystem that exposes process and kernel information. It is not a normal directory of stored files. `/proc/PID/` contains information about process `PID` while it exists.

```bash
cat /proc/PID/cmdline          # command-line arguments (NUL-separated)
readlink -f /proc/PID/exe      # executable the process runs
readlink -f /proc/PID/cwd      # working directory
```

**Security note:** command-line arguments can contain sensitive values such as tokens or passwords. Check raw command lines for secrets before sharing them.

These checks answer:

1. Which account owns the process?
2. What are its PID and PPID?
3. Which executable is running, and where is it located?
4. What arguments were supplied?
5. What is its working directory?
6. When did it start?
7. Which process created it?

This is useful when investigating suspicious scripts, unusual executable paths, or processes launched from temporary directories.

![cmdline, exe, and cwd lookups through /proc](assets/Screenshot-43.png)

---

# 16. Process States and STAT Indicators

## 16.1 What is a process state?

A process changes state during its lifetime. The `STAT` column in `ps` shows its current state and any extra indicators.

## 16.2 Main process states

| State | Meaning | Explanation |
|---|---|---|
| `R` | Running or runnable | Executing or ready for CPU time |
| `S` | Interruptible sleep | Waiting for an event or resource |
| `D` | Uninterruptible sleep | Waiting in an uninterruptible kernel operation, often I/O |
| `T` | Stopped | Stopped by a signal or job control |
| `t` | Tracing stop | Stopped for tracing or debugging |
| `Z` | Zombie | Exited, but parent has not collected its exit status |
| `I` | Idle | Idle kernel thread |

- **R:** the process is executing or ready to execute.
- **S:** the process waits for something such as an incoming connection. This is normal for background services. An SSH daemon waiting for connections uses almost no CPU.
- **D:** the process waits in a kernel operation that signals do not normally interrupt, often I/O. A process stuck in `D` may point to a storage or kernel problem. Investigate the wider system before assuming malware.
- **T:** the process was stopped, for example by `SIGSTOP`.
- **Z:** the process has terminated, but its parent has not collected its status. One zombie is not automatically an incident. A persistent accumulation may indicate a parent-process problem.
- **I:** mainly idle kernel threads.

## 16.3 Additional STAT indicators

| Character | Meaning |
|---|---|
| `s` | Session leader |
| `l` | Multithreaded process |
| `+` | In the foreground process group |
| `<` | High-priority process |
| `N` | Low-priority process |
| `L` | Has pages locked in memory |

Examples:

- `Ss`: sleeping, and session leader.
- `SN`: sleeping, with a positive nice value (lower priority).
- `I<`: idle kernel thread with high priority. The exact combinations depend on the process and the reporting tool version.

![ps aux STAT column with awk](assets/Screenshot-44.png)

**Note:** do not label a process malicious because its state is `S`, `D`, or `Z`. The state describes what the process is doing, not whether it is malicious.

---

# 17. Signals and the kill Command

## 17.1 What is a signal?

A signal is a notification sent to a process to request or indicate an action.

| Signal | Number (Kali x86-64) | Purpose |
|---|---:|---|
| `SIGHUP` | 1 | Hangup; some programs use it to request a reload |
| `SIGINT` | 2 | Interrupt |
| `SIGKILL` | 9 | Force termination |
| `SIGTERM` | 15 | Request graceful termination |
| `SIGCONT` | 18 | Continue a stopped process |
| `SIGSTOP` | 19 | Stop a process |

Signal numbers vary across architectures; the values above apply to Kali x86-64.

![Signals HUP, INT, STOP, and CONT sent to a background sleep process](assets/Screenshot-45.png)

## 17.2 What does kill do?

Despite its name, `kill` does not always terminate a process. It sends a signal to a PID. Without an option it sends `SIGTERM`:

```bash
kill 1500
```

## 17.3 SIGTERM vs SIGKILL

```bash
kill -15 1500     # SIGTERM: graceful termination with a chance to clean up
kill -9 1500      # SIGKILL: forced termination, no cleanup
```

- `-15` (SIGTERM) asks the process to terminate and lets it clean up.
- `-9` (SIGKILL) is enforced by the kernel. The process cannot catch or ignore it and cannot run its cleanup.

Prefer SIGTERM. Use SIGKILL only as a last resort.

## 17.4 Stop and continue

```bash
kill -STOP 1500    # or kill -19 1500
kill -CONT 1500    # or kill -18 1500
```

![kill -19, -18, -15, and -9 on a background sleep process](assets/Screenshot-46.png)

Never send signals to PID 1 or to unfamiliar system processes while experimenting.

---

# 18. The Linux Boot Process

Understanding boot explains why systemd exists, why it has PID 1, and how services become available. The sequence below is simplified; details vary with hardware, firmware, distribution, and boot configuration.

## 18.1 Firmware stages

1. **Power on.** The processor begins executing firmware instructions.
2. **BIOS or UEFI.** Firmware initializes hardware and starts the boot process. BIOS is the older interface; UEFI is the modern one and is what most current computers use.
3. **POST (Power-On Self-Test).** Firmware checks and initializes essential hardware such as RAM, CPU, and storage. Critical hardware failure can stop boot.
4. **Boot device selection.** Firmware follows its boot configuration to pick a source: internal SSD or HDD, USB drive, or network.

## 18.2 Bootloader and kernel

5. **Bootloader.** The bootloader, commonly GRUB (GRand Unified Bootloader), loads the kernel and initramfs. GRUB may offer a menu of kernels, operating systems, recovery options, or boot parameters.
6. **Kernel into RAM.** The Linux kernel manages CPU, memory, processes, devices, filesystems, system calls, and core OS mechanisms. It is stored on disk but must be loaded into RAM to run. The SSD or HDD stores it persistently, RAM holds the running kernel, and the CPU executes it.
7. **Initramfs.** The initial RAM filesystem is a temporary filesystem loaded into memory. It contains the drivers, tools, and scripts the kernel needs to reach the real root filesystem, for example to unlock an encrypted disk, activate LVM, assemble RAID, or load a storage driver.

## 18.3 Root filesystem and PID 1

8. **Real root filesystem.** Once accessible, the system switches from initramfs to the real root (commonly via `switch_root`). The standard hierarchy becomes available under `/`:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── proc
├── root
├── run
├── sbin
├── sys
├── tmp
├── usr
└── var
```

9. **PID 1.** The kernel starts the first userspace process. On a systemd-based Kali system, this is systemd, and it takes responsibility for userspace.

## 18.4 systemd starts units and reaches a target

10. **Units start.** systemd reads unit configuration, evaluates dependencies and ordering, and starts what the configured target needs. This includes device management, filesystem mounts, networking, logging, SSH, scheduled tasks, and other services. Some services start directly; others are activated through dependencies, timers, sockets, or other mechanisms.
11. **Target reached.** systemd works toward the configured default target. A desktop installation commonly reaches `graphical.target`; a server without a desktop commonly uses `multi-user.target` (see Section 19).
12. **Login available.** Depending on configuration: a terminal login prompt (getty), SSH login, or a graphical display manager.

## 18.5 Full boot sequence (revision)

1. Power on.
2. BIOS/UEFI initializes hardware.
3. POST performs initial hardware checks.
4. Firmware selects a boot device.
5. Bootloader (commonly GRUB) starts.
6. Bootloader loads the kernel and initramfs into RAM.
7. Kernel initializes core functionality.
8. Initramfs prepares access to the real root filesystem.
9. Real root is mounted; the system leaves initramfs.
10. systemd starts as PID 1.
11. systemd starts the units needed for the configured target.
12. Login interfaces become available.

## 18.6 Comparison with other operating systems

| Stage | Linux | Windows |
|---|---|---|
| Firmware | BIOS/UEFI | BIOS/UEFI |
| Hardware initialization | Firmware / POST | Firmware / POST |
| Bootloader | GRUB or another loader | Windows Boot Manager |
| Kernel | Linux kernel | Windows NT kernel |
| Early boot environment | Often initramfs | Boot environment and related drivers |
| Service management | Often systemd on modern distributions | Service Control Manager |
| Login | getty / display manager | Sign-in interface |

The firmware and hardware stages are broadly similar. The operating-system-specific stages differ; Windows does not use systemd or initramfs.

---

# 19. Targets and the Default Operating State

## 19.1 What is a target?

A `.target` unit groups other units and represents a system state or milestone. A target generally does not run an application itself. It organizes which units start and when the system reaches a given operating state.

A normal multi-user system needs, for example, mounted filesystems, networking, system logging, scheduled-task services, background services, and login terminals. A target groups these for that state.

## 19.2 Common targets

| Target | General meaning |
|---|---|
| `basic.target` | Basic system initialization state |
| `multi-user.target` | Multi-user, non-graphical operating state |
| `graphical.target` | Graphical operating state |
| `rescue.target` | Rescue / maintenance state |
| `emergency.target` | Minimal emergency environment |
| `reboot.target` | Reboot the system |
| `poweroff.target` | Shut down the system |

## 19.3 multi-user.target vs graphical.target

```text
graphical.target
    Graphical login and desktop environment
              |
              v
multi-user.target
    Background services and multi-user access
```

A graphical system generally builds on the multi-user operating state.

## 19.4 Check the default target

```bash
systemctl get-default
```

![get-default and list-dependencies for graphical.target](assets/Screenshot-47.png)

## 19.5 Inspect target dependencies

```bash
systemctl list-dependencies graphical.target
systemctl list-dependencies multi-user.target
systemctl list-dependencies multi-user.target --reverse
```

To inspect whichever target is currently the default:

```bash
systemctl list-dependencies "$(systemctl get-default)"
```

![multi-user.target dependencies and reverse dependencies](assets/Screenshot-48.png)

## 19.6 Change the default target

```bash
sudo systemctl set-default multi-user.target
sudo systemctl set-default graphical.target
```

The first command makes `multi-user.target` the default for future boots; the second restores a graphical default. Changing the default does not uninstall the graphical environment. It changes the state systemd works toward during boot.

**For this exercise, inspect the current default target only. Do not change it for practice.**

---

# 20. systemctl vs service

## 20.1 How each command reaches systemd

| `systemctl` | `service` |
|---|---|
| The shell runs the `systemctl` program. | The shell runs the `service` command. |
| Communicates directly with the systemd manager, normally through D-Bus. | Acts as a compatibility layer and forwards the request to the service manager. |
| systemd reads the unit configuration. | systemd receives the forwarded request. |
| systemd handles dependencies and startup ordering. | systemd handles the relevant dependencies and ordering. |
| systemd starts, stops, restarts, or checks the service. | systemd starts, stops, restarts, or checks the service. |
| systemd supervises and tracks the service state. | systemd supervises and tracks the service state. |

## 20.2 Main difference

`systemctl` communicates directly with systemd, while `service` forwards requests through a compatibility layer. `systemctl` is better for systemd investigations because it reports active state, Main PID, memory usage, running tasks, unit file location, enablement status, control group, and recent logs.

![whatis systemctl and service, plus status output from both commands](assets/Screenshot-49.png)

## 20.3 Basic command comparison

| Operation | systemctl | service |
|---|---|---|
| Start | `systemctl start ssh` | `service ssh start` |
| Stop | `systemctl stop ssh` | `service ssh stop` |
| Restart | `systemctl restart ssh` | `service ssh restart` |
| Status | `systemctl status ssh` | `service ssh status` |
| Reload | `systemctl reload ssh` | `service ssh reload` |

Service names depend on the installed software and distribution.

## 20.4 Feature comparison

`service` is not a general replacement for systemctl.

| Task | systemctl | service |
|---|---|---|
| Start, stop, restart a service | Yes | Yes |
| Check basic status | Yes | Yes |
| Enable / disable at boot | Yes | Not its standard purpose |
| Mask / unmask | Yes | No standard equivalent |
| Inspect unit file or properties | Yes | No equivalent |
| Inspect dependencies | Yes | No equivalent |
| Manage targets | Yes | No general equivalent |
| Manage socket and timer units | Yes | No general equivalent |

---

# 21. Common Confusions and Corrections

**Q: How do I start a masked service?**

Unmask it first, then start it. Add `enable` if you also want automatic startup:

```bash
sudo systemctl unmask ssh
sudo systemctl start ssh
sudo systemctl enable --now ssh    # start plus automatic startup
```

Masking does not stop a process that was already running.

**Q: Is `systemctl cat ssh` the same as `/etc/ssh/sshd_config`?**

No. `systemctl cat ssh` shows the systemd unit. `/etc/ssh/sshd_config` controls SSH server behaviour, and `/etc/ssh/ssh_config` controls SSH client behaviour.

**Q: Does `systemctl show` read a configuration file?**

Not in the way `systemctl cat` does. It asks the running systemd manager for unit properties, including runtime values such as `MainPID`.

**Q: Is ExecStart the command I type to start SSH?**

No. `ExecStart=/usr/sbin/sshd -D` tells systemd what to launch. You request the start with `sudo systemctl start ssh`, and systemd runs the configured program.

**Q: Does MainPID identify every process in the service?**

No. It identifies the main process systemd tracks. Child processes may also belong to the service's control group. To view the control group:

```bash
systemd-cgls --unit=ssh.service
```

**Q: Does static mean the service cannot run?**

No. It means the unit cannot be enabled directly through its own `[Install]` configuration. It can still be started manually or pulled in by another unit.

**Q: Does active mean enabled?**

No. Active means running now. Enabled means configured to start automatically. A service can be active but disabled, or inactive but enabled.

**Q: What is a target? Does systemd start all targets?**

No. A target groups units into a system state. systemd works toward the configured default target and starts the units needed to reach it.

**Q: Does a service always provide network functionality?**

No. SSH and Apache provide network-facing functionality. Cron provides scheduled tasks, and logging services collect logs. Many services perform internal tasks only.

---

# 22. Final Summary

1. A **program/executable** is software that can be run; a **process** is a running instance of it.
2. A **daemon** is a background process; a **service** is functionality provided by software.
3. A **systemd unit** is an object systemd manages. A `.service` unit is not the same thing as the executable it launches.
4. `systemctl` communicates with systemd to manage units.
5. `ExecStart` tells systemd which command to run; `systemctl start` asks systemd to start the unit.
6. `active` describes current runtime activity; `enabled` describes automatic-start configuration.
7. `mask` blocks normal systemd activation; `disable` only removes automatic startup.
8. `systemctl cat` displays unit-file contents; `systemctl show` displays properties systemd reports.
9. A service's `MainPID` is not necessarily every process in its control group.
10. Investigate a process through its owner, parent, command line, executable path, working directory, start time, and context.
11. Process states describe behaviour; they do not prove malicious activity on their own.
12. On a systemd-based Kali system, the kernel starts systemd as PID 1.
13. Targets group units into operating states; systemd works toward the default target.
14. In SOC work, do not react to an unfamiliar service or process based on its name alone. Gather evidence, understand its role, and assess it in context.

---

# 23. Command Reference

## 23.1 Service management

| Command | Purpose |
|---|---|
| `systemctl start ssh` | Start now |
| `systemctl stop ssh` | Stop now |
| `systemctl restart ssh` | Stop and start again |
| `systemctl reload ssh` | Ask the service to reload its configuration |
| `systemctl enable ssh` | Configure automatic startup |
| `systemctl disable ssh` | Remove automatic startup |
| `systemctl enable --now ssh` | Enable and start |
| `systemctl disable --now ssh` | Disable and stop |
| `systemctl mask ssh` / `unmask ssh` | Block / unblock normal activation |

## 23.2 Status and unit inspection

| Command | Purpose |
|---|---|
| `systemctl --version` | Show systemd version |
| `systemctl status ssh` | Show unit status |
| `systemctl is-active ssh` | Check current activity |
| `systemctl is-enabled ssh` | Check enablement state |
| `systemctl list-units --type=service` | List loaded service units |
| `systemctl list-units --type=service --all` | Include inactive loaded units |
| `systemctl list-units --type=service --state=running` | List running services |
| `systemctl list-unit-files --type=service` | List installed service unit files and states |
| `systemctl --failed` | List failed units |
| `systemctl cat ssh` | Show unit file and applicable drop-ins |
| `systemctl show ssh` | Show all unit properties |
| `systemctl show ssh -p FragmentPath` | Show main unit-file path |
| `systemctl show ssh -p DropInPaths` | Show recognized drop-in paths |
| `systemctl show ssh -p MainPID` | Show main process ID |
| `systemctl show ssh -p User -p ExecStart -p MainPID` | Show selected properties |
| `systemctl show ssh -p ControlGroup` | Show control-group path |
| `systemctl edit ssh` | Create or modify a drop-in override |
| `systemd-analyze unit-paths` | Show unit search paths |
| `systemd-cgls --unit=ssh.service` | Show processes in the service's control group |

## 23.3 Dependencies and targets

| Command | Purpose |
|---|---|
| `systemctl list-dependencies ssh` | Show what the unit depends on |
| `systemctl list-dependencies --reverse ssh` | Show what depends on the unit |
| `systemctl get-default` | Show default target |
| `systemctl list-units --type=target` | List loaded targets |
| `systemctl list-dependencies graphical.target` | Inspect a target's dependencies |
| `systemctl set-default multi-user.target` | Set default target (changes future boots) |

## 23.4 Process investigation

| Command | Purpose |
|---|---|
| `echo $$` | Show current shell PID |
| `ps aux` | User-oriented listing of all processes |
| `ps -ef` | Full-format listing with PPID |
| `ps -p PID -f` | Inspect one process |
| `ps -p PID -o pid,ppid,user,group,stat,lstart,cmd` | Select specific fields |
| `pgrep ssh` | Matching PIDs |
| `pgrep -a ssh` | Matching PIDs with command lines |
| `pgrep -u user1` | Processes owned by a user |
| `pidof sshd` | PIDs for an exact program name |
| `top` / `htop` | Live process and resource monitor |
| `pstree` / `pstree -p` | Process tree, optionally with PIDs |
| `cat /proc/PID/cmdline` | Command-line arguments |
| `readlink -f /proc/PID/exe` | Executable path |
| `readlink -f /proc/PID/cwd` | Working directory |

## 23.5 Signals

| Command | Purpose |
|---|---|
| `kill PID` | Send SIGTERM (default) |
| `kill -15 PID` | Send SIGTERM |
| `kill -9 PID` | Send SIGKILL |
| `kill -STOP PID` | Stop process |
| `kill -CONT PID` | Continue stopped process |

## 23.6 Shell helpers

| Command | Purpose |
|---|---|
| `sleep 300 &` | Run a command in the background (for practice processes) |
| `$$` | Current shell's PID |
| `ps -p 1 -f` | Inspect PID 1 |
