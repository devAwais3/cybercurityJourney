**Note:** Linux Fundamentals Parts 2 and 3 are premium rooms requiring a paid TryHackMe subscription. I would have liked to complete them as well, but they were not accessible with my current plan.

# TryHackMe Linux Fundamentals : Part 1
*Maintained by Muhammad Awais*

## 1. Overview

This room introduces the fundamentals of Linux, including basic terminal interaction, filesystem navigation, searching for information, and combining commands using shell operators.

It provides hands-on experience with a Linux machine through a browser-based terminal.

- **Platform:** TryHackMe
- **Track:** Linux Fundamentals
- **Room:** Linux Fundamentals Part 1
- **Difficulty:** Beginner
- **Date:** 20-11-2026

## 2. Learning Objectives

- Understand where Linux is used in everyday technology and cybersecurity.
- Interact with Linux using basic terminal commands.
- Navigate directories and explore filesystems.
- Search for files and specific text using `find` and `grep`.
- Understand shell operators and output redirection.
- Practise executing commands and interpreting their output.

## 3. Lab Environment

- **Operating System:** Ubuntu 20.04.6 LTS
- **Kernel:** Linux 5.15.0-1064-aws
- **Architecture:** x86_64
- **Access Method:** TryHackMe Browser-based Terminal
- **User Account:** tryhackme
- **Tools Used:** `whoami`, `echo`, `ls`, `cd`, `cat`, `pwd`, `find`, `grep`, shell operators

## 4. Practical Tasks

### Task 1: Set Up Your Virtual Environment

**Objective:**

Deploy the provided Ubuntu Linux machine and prepare the virtual environment for practical exercises.

**Steps Performed:**

1. Started the Lab Machine using the Start Lab Machine button.
2. Waited for the virtual machine to become available.
3. Accessed the Ubuntu terminal through the browser.

**Result:**

Successfully deployed the Ubuntu machine and established access to the Linux terminal.

### Task 2: Talking to Linux

**Objective:**

Understand basic terminal interaction and execute commands to identify the current user and display text.

**Commands Used:**

```bash
whoami
echo TryHackMe
echo "hello world"
```

**Explanation:**

- `whoami` displays the username of the currently logged-in user.
- `echo` displays the provided text in the terminal.
- Quotation marks allow multiple words to be treated as a single string.

**Important Concept:**

The Linux terminal works through commands and their outputs. Understanding the current user is important because user privileges determine which actions can be performed on the system.

### Task 3: Finding Your Way Around

**Objective:**

Learn how to navigate the Linux filesystem and access files using basic commands.

**Commands Used:**

```bash
ls
cd directory-name
pwd
cat filename
```

**Explanation:**

- `ls` lists files and directories in the current location.
- `cd` changes the current working directory.
- `pwd` displays the absolute path of the current working directory.
- `cat` displays the contents of a file.

**Important Concept:**

Linux filesystem navigation is performed through the terminal. Understanding directories and file locations is essential when working with Linux systems, especially during cybersecurity investigations.

### Task 4: Let the Machine Do the Searching

**Objective:**

Understand how to search for files and specific text within files using Linux search commands.

**Commands Used:**

```bash
find -name passwords.txt

cd /home/tryhackme

grep "THM" access.log
```

**Explanation:**

- `find` searches for files and directories based on specified criteria.
- `-name` searches using a filename or pattern.
- `grep` searches for specific text or patterns inside files.
- `"THM"` is the text pattern being searched for.
- `access.log` is the log file containing the target information.

**Important Concept:**

Searching through files manually can be time-consuming, especially when dealing with large log files. Commands such as `find` and `grep` help locate important information efficiently.

**Result:**

Successfully searched the `access.log` file and retrieved the required TryHackMe flag.

### Task 5: Shell Operators (Combining Commands)

**Objective:**

Understand how shell operators control command execution and redirect command output into files.

**Operators Covered:**

| **Operator** | **Purpose** |
|---|---|
| `&` | Runs a command in the background. |
| `&&` | Executes the second command only if the first command succeeds. |
| `>` | Redirects output into a file, overwriting existing content. |
| `>>` | Redirects output into a file without overwriting existing content. |

**Commands Used:**

**A. Redirect output into a file**

```bash
echo "TryHackMe" > thm
```

**B. Append output to an existing file**

```bash
echo "thm" >> thm
```

**C. Verify the file contents**

```bash
cat thm
```

**Explanation:**

- `echo` generates the text to be displayed.
- `>` redirects the output into the `thm` file, replacing its existing contents.
- `>>` appends new output to the end of the file.
- `cat` displays the contents to verify the changes.

**Important Concept:**

Shell operators make it possible to control command execution and manage command output.

The difference between `>` and `>>` is particularly important when working with files and generating reports. Using the wrong operator can accidentally overwrite existing information.

## 5. Verification

The following commands were used throughout the room to verify the practical exercises:

```bash
whoami
pwd
ls
cat filename
grep "THM" access.log
cat thm
```

**Expected Results:**

- Identified the currently logged-in user.
- Successfully navigated the filesystem.
- Listed directories and read file contents.
- Retrieved the required flag from the log file.
- Created a file and appended additional text without overwriting its existing contents.

## 6. Key Takeaways

- Linux is widely used in servers, websites, embedded systems, and critical infrastructure.
- `whoami` identifies the current user.
- `echo` displays text in the terminal.
- `ls`, `cd`, `pwd`, and `cat` are fundamental filesystem navigation commands.
- `find` searches for files and directories.
- `grep` searches for specific text inside files.
- `&` runs commands in the background.
- `&&` executes the next command when the previous command succeeds.
- `>` overwrites file contents, while `>>` appends new content.
- The Linux terminal is an essential tool for cybersecurity operations.

## 7. Achievement

Successfully completed all five tasks of Linux Fundamentals Part 1, gaining practical experience with basic Linux commands, filesystem navigation, searching techniques, and shell operators.

[Achievement Link](https://tryhackme.com/room/linuxfundamentalspt15vm?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&share_date=2026-11-20&sharerId=69824913697f4c7ce36ee5bd)
![Completion Proof](assets/Screenshot-1.png)


## 8. References

- [TryHackMe Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)