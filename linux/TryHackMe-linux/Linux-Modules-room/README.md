# TryHackMe Linux Modules
*Maintained by Muhammad Awais*

## 1. Overview

This room revises the Linux command-line tools that make everyday terminal work faster: checking disk usage, searching and filtering text, string manipulation with `tr`, `awk`, `sed` and `xargs`, comparing files, transferring data with `curl` and `wget`, reading hex with `xxd`, and inspecting sockets and processes.

Each tool is covered with the flags used during practice, and each flag is followed by its screenshot.

- **Platform:** TryHackMe
- **Track:** Linux Modules
- **Difficulty:** Intermediate
- **Date:** 29-11-2026

## 2. Learning Objectives

- Measure directory sizes with `du` and inspect timestamps and ownership with `stat`.
- Search text with `grep` using fixed strings, regular expressions, recursion and inversion.
- Transform text with `tr`, `awk` and `sed`.
- Turn standard input into command arguments with `xargs`, including NUL-safe handling with `find -print0`.
- Compare files with `cmp`, `comm` and `diff`.
- Download and inspect HTTP resources with `wget` and `curl`.
- Read and convert file contents with `xxd`.
- Inspect identity, sockets and processes with `id`, `netstat`, `ss`, `ps`, `pgrep` and `kill`.

## 3. Lab Environment

- **Operating System:** Kali Linux
- **Access Method:** Local terminal on the Kali desktop
- **Working Directories:** `~/site`, `~/randomFiles`, `~/thm-files`, `~/thm-files/sed`
- **Tools Used:** `du`, `stat`, `grep`, `tr`, `awk`, `sed`, `xargs`, `find`, `cmp`, `comm`, `diff`, `wget`, `curl`, `xxd`, `netstat`, `ss`, `ps`, `pgrep`, `kill`, `jobs`, `id`, `groups`, `tar`

## 4. Practical Tasks

### Task 1: Let's Introduce

**Objective:**

Read the room introduction and understand what the room covers and why.

**Result:**

Read the introduction. This task has no commands.

### Task 2: du (Disk Usage)

**Objective:**

Find which files and directories consume space, and display sizes in a readable form.

**Commands Used:**

```bash
du -a bandit/
du -c -h bandit/
du -h -d 0 bandit/
du -h -d 1 bandit/
du -h bandit/
du -cah --time bandit/
stat bandit/
du .
```

**Flags:**

| Flag | Description |
|---|---|
| `-a` | "All." By default `du` lists only directories. `-a` also lists every file inside them, each with its own size. Useful for finding the one large file. |
| `-c` | "Count total." Adds a `total` line at the bottom with the combined size of everything listed. Handy when you want the size of one whole folder. |
| `-d <n>` | "Depth." Limits how many folder levels are shown below the target. `-d 0` prints only the target folder's total, `-d 1` also shows its direct subfolders, and so on. |
| `-h` | "Human-readable." Prints sizes as `4.0K`, `12M`, `2G` instead of raw KB numbers. Easier to read at a glance. |
| `--time` | Adds the last-modified date and time for each entry. `du` cannot show the owner, so use `stat` to see the owner and full timestamps (Access, Modify, Change, Birth). |

**Screenshots:**

Default output with `-a`:

![du -a](assets/du%20-a.png)

Total with `-c`:

![du -c](assets/du%20-c.png)

Depth with `-d`:

![du -d](assets/du%20-d.png)

Human-readable sizes with `-h`:

![du -h](assets/du%20-h.png)

Timestamps with `--time`, and ownership with `stat`:

![du --time](assets/du%20--time.png)

Default listing of the current directory:

![du .](assets/du%20..png)

**Explanation:**

- `du` reports disk usage per directory.
- Sizes are in KB by default. `-h` converts them to readable units.
- `-c` adds a total line, which is useful when you want the size of the directory you are enumerating.

**Important Concept:**

`du` answers "what is taking up space". Combine `-h`, `-c` and `-d` for a quick overview, and use `stat` when you need the owner or exact times.

**Tool Overview:**

- **What it does:** `du` (disk usage) walks a directory tree and adds up the space each file and folder uses on disk. It reports allocated blocks, so a 1-byte file still shows 4K.
- **When to use:** the disk is full (`df` says so) and you need to find what is filling it; checking a folder before copying or backing it up; checking the size of a log or dump directory during an investigation.
- **Where it is used:** system administration, incident response (finding large logs, dropped tools or staged data), and CTF/forensics when you want to spot an unusually big file in a folder.
- **Pitfalls:** `du` counts disk blocks, not the logical file size (use `du --apparent-size` for that). By default it shows only directories; without `-a` you will miss big files.
- **`stat`:** shows the full metadata of one file: size, inode, permissions (`0775`), owner (UID/GID), and the Access, Modify, Change and Birth timestamps. Use it when `du --time` is not enough.

### Task 3: Grep, Egrep, Fgrep

**Objective:**

Search files for a pattern and understand the difference between `grep`, `egrep` and `fgrep`.

**Commands Used:**

```bash
grep -i -e "linux" -e "123" -e "gui" file.txt
grep -E "linux|windows|mac" file.txt
grep -F "192.168.0.0" file.txt
grep -R -i "user" thm-files/
grep -ci "user" task3-file.txt
grep -R -i -h "user" thm-files/
grep -i "user" task3-file.txt
grep -R -l -i "user" thm-files
grep -n -i "user" task3-file.txt
grep -v "linux" file.txt
```

**Flags:**

| Flag | Description |
|---|---|
| Flag | Description |
|---|---|
| `-e PATTERN` | "Expression." Gives a pattern to search for. Repeat `-e` to match several patterns at once; a line matching any of them is printed. |
| `-E` | "Extended regex." Lets the pattern use `\|` (OR), `+`, `?` and `()` without backslashes. Example: `grep -E "linux\|windows"`. This is what `egrep` does. |
| `-F` | "Fixed string." Treats the pattern as plain text, so `.` means a real dot, not "any character". Faster and safer for IPs and paths. This is what `fgrep` does. |
| `-R` / `-r` | "Recursive." Searches every file inside the folder and its subfolders. Filenames are printed with each match. |
| `-c` | "Count." Prints only how many lines matched, not the lines themselves. |
| `-h` | "Hide filename." When searching several files or folders, removes the `filename:` prefix from each result. |
| `-i` | "Ignore case." `user`, `USER` and `UsEr` all match. |
| `-l` | "List files." Prints only the names of files that contain a match, once per file. |
| `-n` | "Number." Adds the line number before each matching line, for example `32:...`. |
| `-v` | "Invert." Prints the lines that do **not** match. Example: all lines except the ones with `linux`. |

**Screenshots:**

Multiple patterns with `-e`:

![grep  -e](assets/grep%20%20-e.png)

Extended regular expressions with `-E`:

![grep -E](assets/grep%20-E.png)

Fixed strings with `-F`:

![grep -F](assets/grep%20-F.png)

Recursive search with `-R` / `-r`:

![grep -R, -r](assets/grep%20-R%2C%20-r.png)

Count with `-c`:

![grep -c](assets/grep%20-c.png)

Hide filenames with `-h`:

![grep -h](assets/grep%20-h.png)

Case-insensitive search with `-i`:

![grep -i](assets/grep%20-i.png)

Filenames only with `-l`:

![grep -l](assets/grep%20-l.png)

Line numbers with `-n`:

![grep -n](assets/grep%20-n.png)

Invert the match with `-v`:

![grep -v](assets/grep%20-v.png)

**Explanation:**

- `egrep` and `fgrep` behave the same as `grep -E` and `grep -F`.
- `-e` can be repeated to match several patterns. `-E` takes one pattern, but that pattern can contain alternation.
- `-E` uses extended regular expressions, and `-e` uses basic regular expressions by default.

**Important Concept:**

`grep` filters lines. Use `-i` for case-insensitive searches, `-R` to traverse directories, and `-n` to find the exact line of a match.

**Tool Overview:**

- **What it does:** `grep` (Global Regular Expression Print) reads text and prints only the lines that match a pattern. It does not change the file.
- **When to use:** searching logs for an IP, username or error; finding a password, key or token inside config files; checking a directory of source code or dumps for a string.
- **Where it is used:** almost every Linux workflow. In pentesting it is used to dig through web source, configs, logs and recon output; in CTFs to find a flag hidden in a file.
- **Variants:** `egrep` = `grep -E` (extended regex). `fgrep` = `grep -F` (fixed string, fastest and no regex surprises).
- **Pitfalls:** `grep "a.b"` treats `.` as any character. Use `-F` for literal text like IPs. Quote patterns so the shell does not expand them. `-R` with a path searches recursively; without it, `grep` does not enter folders.

### Task 4: Did Someone Said STROPS?

**Objective:**

Understand string manipulation in the shell and which tools to learn for it.

**Tools Introduced:**

- `tr`: translate, delete or squeeze characters.
- `awk`: field-based processing and reporting.
- `sed`: stream editing, find and replace.
- `xargs`: turn input into command arguments.
- Also useful: `sort` and `uniq`.

**Result:**

Read the introduction. The following tasks cover each tool.

### Task 5: tr

**Objective:**

Translate, delete and squeeze characters in a stream.

**Commands Used:**

```bash
echo "hello world" | tr [:lower:] [:upper:]
echo "hello world" | tr 'a-z' 'A-Z'
echo "hello world 123 $$ %%" | tr -cd 'a-z'
echo "THIS123 is KALI linux456" | tr -d 'a-zA-Z'
echo "THIS123 is KALI linux456" | tr -d [:digit:]
echo "hello world" | tr -s 'l'
echo "hey hello world" | tr -t 'hello' 'HELLO'
```

**Flags:**

| Flag | Description |
|---|---|
| `-d` | "Delete." Removes every character that belongs to the set. `tr -d '0-9'` removes all digits and leaves the rest. |
| `-c` | "Complement." Inverts the set, so it means "every character NOT in the set". On its own it changes nothing; combined as `-cd` it deletes everything except the set (`tr -cd 'a-z'` keeps only lowercase letters). |
| `-s` | "Squeeze." Replaces each run of the same repeated character with one copy. `tr -s 'l'` turns `hellllo` into `helo`. |
| `-t` | "Truncate." Makes the first set as long as the second set before translating. Example: `tr -t 'hello' '12345'` maps `h→1, e→2, l→3, o→4` and ignores the extra letter. |

**Screenshots:**

Translate lowercase to uppercase:

![tr a-z A-Z or tr lower upper](assets/tr%20a-z%20A-Z%20or%20tr%20lower%20upper.png)

Delete characters with `-d`:

![tr -d](assets/tr%20-d.png)

Keep only the set with `-cd`:

![tr -cd](assets/tr%20-cd.png)

Squeeze repeated characters with `-s`:

![tr -s](assets/tr%20-s.png)

Truncate and translate with `-t`:

![tr -t](assets/tr%20-t.png)

**Explanation:**

- `tr` works on sets of characters, not words.
- Sets can be ranges (`a-z`) or classes (`[:digit:]`, `[:alpha:]`, `[:lower:]`, `[:upper:]`).

**Important Concept:**

Pair `-d` with `-c` to keep only what you want, and use `[:classes:]` for readable sets.

**Tool Overview:**

- **What it does:** `tr` (translate) works on single characters, one at a time. It translates, deletes or squeezes characters. It reads only from stdin, so it is always used in a pipe or with `<`.
- **When to use:** changing case (`tr a-z A-Z`), stripping unwanted characters (`tr -d '\r'` to remove Windows line endings), keeping only digits or letters from a string, cleaning up repeated spaces (`tr -s ' '`).
- **Where it is used:** cleaning command output or scraped text before feeding it to another tool; extracting parts of a hash, token or password from a blob; CTF decoding tasks.
- **Pitfalls:** `tr` does not understand words, only characters. Two sets must match in length for translation, or the last character repeats. It cannot read a file directly (`tr 'a' 'b' < file.txt` uses redirection).

### Task 6: awk

**Objective:**

Print fields, lines and totals from structured text.

**Commands Used:**

```bash
awk '{print}' std.txt
awk '{print $0}' std.txt
awk '{print $2 $4}' std.txt
awk '{print $2,$4}' std.txt
awk '$2=="IT"' std.txt
awk -F ',' '{print $1}' std.csv
awk -F ',' '{print $2,$4}' std.csv
awk 'END {print "Total Records: ",NR}' std.txt
awk 'END {print "Fields in each record: ",NF}' std.txt
awk '{print NR}' std.txt
awk 'END {print NR}' std.txt
awk '{OFS=":"} {print $2,$3}' std.txt
awk '{OFS="|"} {print $2,$3}' std.txt
awk -F ',' '{ORS="|"} {print $0}' std.csv
awk '{RS=" "} {print}' std.txt
awk '/Hamza/' std.txt
awk -e '/Hamza/' -e '/Hassan/' std.txt
awk 'BEGIN {print "FINDING TOTAL AND AVERAGE MARKS"} {print} {total += $4} END {print "TOTAL MARKS:", total; print "AVERAGE MARKS:", total/NR}' std.txt
```

**Key Variables and Flags:**

| Name | Description |
|---|---|
| `$0` | The whole current line. Example: `awk '{print $0}'` prints every line unchanged. |
| `$1`, `$2`, ... | Single fields. By default a field is a word separated by spaces. `$2` is the second word, `$NF` the last. |
| `-F ','` | "Field separator." Sets what separates fields on input. `-F ','` lets `awk` read CSV columns. Shortcut for setting `FS` in `BEGIN`. |
| `NR` | "Number of Records." The line number of the current line. Printing `NR` numbers each line; in `END` it gives the total line count. |
| `NF` | "Number of Fields." How many fields the current line has. |
| `BEGIN` / `END` | Blocks that run once: `BEGIN` before the first line (setup, headers), `END` after the last line (totals, summaries). |
| `OFS` | "Output Field Separator." Text put between items printed with commas. `OFS=":"` prints `Hamza:CS`. |
| `ORS` | "Output Record Separator." Text put at the end of each `print`. The default is a newline; `ORS="\|"` joins output on one line. |
| `RS` | "Record Separator." What separates input records. The default is a newline; setting `RS=" "` treats each word as a record. |
| `/pattern/` | Selects only lines that match the pattern. `-e` can give several patterns (`-e '/A/' -e '/B/'`). |
| `total += $4` | Adds field 4 to `total` on every line. With `END` and `total/NR` this gives the average. |

**Screenshots:**

Print the whole line with `{print}` and `$0`:

![awk print$0](assets/awk%20print%240.png)

Print fields with `$2 $4` (joined) and `$2,$4`:

![awk print$X$X and print $X, $X](assets/awk%20print%24X%24X%20and%20print%20%24X%2C%20%24X.png)

Pattern on a field, `$2=="IT"`:

![awk $X==IT](assets/awk%20%24X%3D%3DIT.png)

Field separator with `-F`:

![awk -F](assets/awk%20-F.png)

`BEGIN`, `END`, `NF` and `NR`:

![awk BEGIN, END, NF, NR](assets/awk%20BEGIN%2C%20END%2C%20NF%2C%20NR.png)

Record count with `NR` and `END`:

![awk NR and END](assets/awk%20NR%20and%20END.png)

Output field separator with `OFS`:

![awk OFS](assets/awk%20OFS.png)

Output record separator with `ORS`:

![awk ORS](assets/awk%20ORS.png)

Record separator with `RS`:

![awk RS](assets/awk%20RS.png)

Pattern matching with `/pattern/` and `-e`:

![awk pattern and awk -e pattern -e pattern](assets/awk%20pattern%20and%20awk%20-e%20pattern%20-e%20pattern.png)

Totals and averages with `BEGIN` and `END`:

![awk total and avg marks](assets/awk%20total%20and%20avg%20marks.png)

**Explanation:**

- Commands go inside `{ }`. Use single quotes so the shell does not expand `$` variables.
- `OFS` only applies when fields are printed with `print $2,$3`. Printing `$0` does not use it.
- `NR` in `END` gives the total number of records, which is also used to calculate averages.

**Important Concept:**

`awk` is a small programming language for text. Field variables pick out data, patterns select lines, and `BEGIN`/`END` run setup and summary code.

**Tool Overview:**

- **What it does:** `awk` reads input one record (line) at a time, splits each record into fields, and runs your actions on lines that match. It can also keep variables, count, sum and format output.
- **When to use:** you have structured text (CSV, logs, `ps`/`ls`/`netstat` output) and need one or several columns, a filtered subset, or a total. Example: print the 1st and 3rd column of `ps aux`, or sum a column of marks.
- **Where it is used:** log analysis (count requests per IP from an access log), parsing tool output in scripts, quick reports in pentest and sysadmin work, CTF data extraction.
- **Structure:** `awk 'pattern { action }' file`. No pattern means every line. `BEGIN` runs before input, `END` after it.
- **Pitfalls:** fields are split on whitespace by default, so use `-F ','` for CSV. Use single quotes around the program, otherwise the shell expands `$1` and friends.

### Task 7: sed

**Objective:**

Find, replace and delete text in a stream, using line ranges and flags.

**Commands Used:**

```bash
sed -e '1,5 s/linux/LINUX/gi' file.txt
sed -n '1,3p' file.txt
sed '1,3p' file.txt
sed 's/linux/LINUX/gi' file.txt
sed 's/linux/LINUX/1gi' file.txt
sed 's/linux/LINUX/2gi' file.txt
sed 's/linux/LINUX/i' file.txt
sed '4,6d' file.txt
sed '1d' file.txt
sed 'y/windows/WINDOWS/' file.txt
sed 'y/hack/back/' file.txt
```

**Flags and Commands:**

| Flag / Command | Description |
|---|---|
| `-e 'script'` | "Expression." Gives the sed script to run. Needed only when you give more than one script; a single script can be passed directly. |
| `-n` | "Quiet." sed normally prints every line. `-n` turns that off, so only lines you ask for with `p` are printed. |
| `s/old/new/` | "Substitute." Finds `old` and replaces it with `new`, once per line by default. |
| `y/abc/xyz/` | "Transliterate." Replaces each character from the first list with the matching character from the second list, like `tr`. `y/hack/back/` changes every `h` to `b`. |
| `g` (after `s`) | "Global." Replaces every match on the line, not only the first one. |
| `i` (after `s`) | "Ignore case." `linux`, `Linux` and `LINUX` all match. |
| `1`, `2`, ... (after `s`) | "Nth occurrence." `s/linux/LINUX/2g` changes only from the second match onward. `1gi` means the first match, case-insensitive. |
| `p` | "Print." Prints the selected lines. Without `-n`, those lines print twice (once by `p`, once automatically). |
| `d` | "Delete." Removes the selected lines from the output. `4,6d` deletes lines 4 to 6. |

**Screenshots:**

Substitute on lines 1 to 5 with `-e`:

![sed -e](assets/sed%20-e.png)

Print lines with `-n` and `p`:

![sed -n and p](assets/sed%20-n%20and%20p.png)

Replace the first or second occurrence with `1gi` or `2gi`:

![sed s,linux,LINUX,1,gi or s,linux,LINUX,2gi](assets/sed%20s%2Clinux%2CLINUX%2C1%2Cgi%20or%20s%2Clinux%2CLINUX%2C2gi.png)

Replace all matches with `gi`:

![sed s,linux,LINUX,gi](assets/sed%20s%2Clinux%2CLINUX%2Cgi.png)

Case-insensitive replacement with `i`:

![sed s,linux,LINUX,i](assets/sed%20s%2Clinux%2CLINUX%2Ci.png)

Delete lines with `d` (line ranges):

![sed x,xd or xd](assets/sed%20x%2Cxd%20or%20xd.png)

Translate characters with `y`:

![sed y,old,new](assets/sed%20y%2Cold%2Cnew.png)

**Explanation:**

- Syntax: `'[range] [command]/[pattern]/[replacement]/[flags]'`.
- `1,5` is the line range. Line numbers start at 1.
- `/g` is global, and `/i` ignores case.
- `y` works on individual characters, so `y/hack/back/` changes each `h` to `b`, each `a` to `a` and so on.

**Important Concept:**

`sed` edits streams line by line. Use ranges to limit where a change applies, and `g`, `i` or an occurrence number to control which matches change.

**Tool Overview:**

- **What it does:** `sed` (stream editor) reads input line by line, applies editing commands to each line, and prints the result. The original file is not changed unless you use `-i`.
- **When to use:** find and replace across a file or pipe; delete lines (`1d`, `/pattern/d`); print a range of lines (`10,20p`); clean up text such as trailing spaces or Windows line endings.
- **Where it is used:** config file edits in scripts (`sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config`), log cleanup, exploit or payload text templating, changing a value in many files.
- **Structure:** `sed 'range command/args' file`. Commands are `s` (substitute), `y` (transliterate), `p` (print), `d` (delete).
- **Pitfalls:** `sed -i` edits the file in place and cannot be undone, so test without `-i` first. Special characters in patterns (`/`, `.`, `*`) need escaping, or pick a different delimiter such as `s,old,new,`.

### Task 8: xargs

**Objective:**

Convert standard input into arguments for another command, and handle special characters safely.

**Commands Used:**

```bash
cat names.txt | xargs echo
xargs -a names.txt echo
cat words.csv | xargs -d ',' -n 3 echo
cat names.txt | xargs -E Sara echo
cat names.txt | xargs -I hello -t touch hello.txt
cat names.txt | xargs -L 1 echo
cat names.txt | xargs -p -n 2 echo
echo "" | xargs -r echo hello
cat access.logs | xargs echo "access.logs is empty and -r is not specified yet. So it will print this line"
cat names.txt | xargs -I hello -t sh -c 'touch hello.txt; rm hello.txt'
find . -type f -print0 | xargs -0 ls -l
find . -type f -print0 | xargs -0 grep -in 'ali'
```

**Flags:**

| Flag | Description |
|---|---|
| `-0` | "NUL-separated." Expects input items ending with a NUL byte instead of spaces or newlines, so filenames with spaces are safe. Always pair with `find -print0`. |
| `-a file` | "Argument file." Reads the items from `file` instead of from the pipe. |
| `-d delim` | "Delimiter." Splits input on the character you give (e.g. `,`) instead of whitespace or newline. |
| `-E str` | "End string." Stops reading input as soon as the item `str` appears. Here, `Sara` stops the list. |
| `-I str` | "Replace string." Writes `str` in the command and replaces it with each input item, one command per item. |
| `-L n` | "Lines." Uses at most `n` input lines for each command run. |
| `-n n` | "Number of args." Passes at most `n` items per command. When the limit is reached, the rest goes to a new command run. |
| `-p` | "Prompt." Asks `y/n` before running each command. Good for checking a dangerous command first. |
| `-r` | "No-run-if-empty." If the input is empty, skip the command. Without `-r`, the command runs once with no arguments. |
| `-t` | "Trace." Prints each full command to stderr before running it. Useful for seeing what will happen. |

**Screenshots:**

`find` with `-print0` and `xargs -0`:

![find . type..-print0.... xargs -0 ls -l this is basically showing -print0 and xargs -0](assets/find%20.%20type..-print0....%20xargs%20-0%20ls%20-l%20this%20is%20basically%20showing%20-print0%20and%20xargs%20-0.png)

Recursive search with `find`, `xargs -0` and `grep`:

![find, xargs, grep](assets/find%2C%20xargs%2C%20grep.png)

Basic usage, `cat` piped to `xargs echo`:

![xargs basic, cat file , xargs echo](assets/xargs%20basic%2C%20cat%20file%20%2C%20xargs%20echo.png)

Read items from a file with `-a`:

![xargs -a](assets/xargs%20-a.png)

Set the delimiter with `-d` and the count with `-n`:

![xargs -d](assets/xargs%20-d.png)

End-of-file string with `-E`:

![xargs -E](assets/xargs%20-E.png)

Replace with `-I` and print with `-t`:

![xargs -I and -t](assets/xargs%20-I%20and%20-t.png)

Limit lines per command with `-L`:

![xargs -L](assets/xargs%20-L.png)

Prompt before running with `-p` and `-n`:

![xargs -p](assets/xargs%20-p.png)

Skip an empty command with `-r`:

![xargs -r](assets/xargs%20-r.png)

Run several commands with `sh -c`:

![xargs sh -c](assets/xargs%20sh%20-c.png)

**Explanation:**

- `xargs` builds a command line from input.
- Without `-0`, filenames with spaces or special characters break. `find -print0` with `xargs -0` avoids that.
- The `-n` flag works like a loop: when the limit is reached, the rest of the input goes to a new command line.

**Important Concept:**

`xargs` is the bridge between a list of items and a command that expects arguments. Use `-0` whenever the input can contain spaces or newlines.

**Tool Overview:**

- **What it does:** `xargs` reads items from stdin and runs a command with those items as arguments. Many commands (`rm`, `grep`, `ls`, `touch`) take arguments, not piped input, so `xargs` is needed to feed them.
- **When to use:** you have a list from `find`, `cat`, `grep -l` or `ls` and want to act on every item: delete all `*.tmp`, grep many files, run one command per line.
- **Where it is used:** bulk file operations in admin scripts, searching many files found by `find` (`find . -name '*.log' -print0 | xargs -0 grep ERROR`), CTF/pentest loops over a wordlist or host list.
- **`find` in this task:** `find` walks a directory tree and prints matching paths. `-type f` = files only, `-name` = match name, `-print0` = end each path with a NUL byte. Pair it with `xargs -0` so names with spaces or newlines are not split apart.
- **Pitfalls:** without `-0` and `-print0`, a file named `my file.txt` becomes two arguments. `xargs` with no input still runs the command once unless you use `-r`.

### Task 9: Sort and Uniq

**Objective:**

Sort lines and remove duplicates, which is the basis for counting and comparing output.

**Commands Used:**

```bash
sort file.txt
sort -r file.txt
sort -c file.txt
sort -u file.txt
sort -o save.txt file.txt
uniq file.txt
uniq -c file.txt
uniq -d file.txt
uniq -u file.txt
uniq -i file.txt
sort file.txt | uniq
```

**Flags:**

| Command | Flag | Description |
|---|---|---|
| `sort` | `-r` | "Reverse." Sorts from Z to A, or highest number to lowest. |
| `sort` | `-c` | "Check." Does not sort. It only tells you whether the file is already sorted, and if not, the line where the order breaks. |
| `sort` | `-u` | "Unique." Sorts and removes duplicate lines in one step. Same result as `sort \| uniq`. |
| `sort` | `-o file` | "Output." Writes the sorted result into `file`. Safe even if `file` is the input. |
| `uniq` | `-c` | "Count." Puts the number of repeats in front of each line, e.g. `3 apple`. Needs sorted input. |
| `uniq` | `-d` | "Duplicates only." Prints one copy of lines that appear more than once. |
| `uniq` | `-u` | "Unique only." Prints lines that appear exactly once, and hides every repeated line. |
| `uniq` | `-i` | "Ignore case." Treats `Apple` and `apple` as the same line when finding duplicates. |

**Explanation:**

- `uniq` only removes **adjacent** duplicates, so sort the input first.
- If the answer does not match the expected output, check `$LANG`. Set it to `en_US.UTF-8` with `export LANG='en_US.UTF-8'`.

**Important Concept:**

`sort | uniq` is the standard way to get unique lines from a file. `uniq -c` after `sort` gives a frequency count.

**Tool Overview:**

- **`sort`:** arranges lines alphabetically (or numerically with `-n`). It is required before `uniq`, because `uniq` only compares neighbouring lines.
- **`uniq`:** removes or counts adjacent duplicate lines. It reads stdin or a file and prints the result.
- **When to use:** deduplicate a wordlist, usernames or IP list; count how often each item appears (`sort | uniq -c | sort -rn` gives a "top N" list); find lines that appear only once or only repeatedly.
- **Where it is used:** building cleaned wordlists for password attacks, log analysis (most common IPs or user agents), comparing two lists.
- **Pitfalls:** `uniq` without `sort` misses duplicates that are not next to each other. `LANG` affects sort order, so set `LANG=en_US.UTF-8` for predictable results.

### Task 10: cURL

**Objective:**

Fetch, save and send HTTP requests from the terminal.

**Commands Used:**

```bash
curl https://example.com
curl -o test.html https://example.com
curl -O http://testaspnet.vulnweb.com/login.aspx
curl -x http://127.0.0.1:4000 https://example.com
curl -# -o thm.html https://tryhackme.com/
curl -# --limit-rate 10K https://example.com
curl -# -O --limit-rate 01K https://tryhackme.com/linuxmodules/
curl -b "activity=practice_curl; role=student; user=awais" https://httpbin.org/headers
curl -d "username=awais&password=123" https://httpbin.org/post
curl -I https://example.com/
curl -IL http://uetmardan.edu.pk
curl -T file.txt https://httpbin.org/upload
curl -u awais https://httpbin.org/headers
curl -X GET https://httpbin.org/get
curl -X POST https://httpbin.org/post
curl -X DELETE https://httpbin.org/delete
curl -X PUT https://httpbin.org/put
```

**Flags:**

| Flag | Description |
|---|---|
| (none) | Fetches the URL and prints the response body (HTML, JSON, etc.) to the terminal. |
| `-o file` | "Output." Saves the response into `file` with the name you choose. |
| `-O` | "Remote name." Saves the response using the filename from the URL (`login.aspx`). If the URL has no filename, curl saves it as `curl_response`. |
| `-x proxy` | "Proxy." Sends the request through a proxy server (`http://host:port`), for example Burp Suite or a local listener. |
| `-#` | "Progress bar." Shows `###` progress while downloading instead of the full response text. |
| `--limit-rate` | Caps the download/upload speed. `10K` means about 10 kB/s. Stops curl from using all bandwidth. |
| `-b` | "Cookie." Sends cookies with the request, in the form `name=value; name2=value2`. |
| `-d` | "Data." Sends the text as the request body using POST. Used for login forms, like `username=awais&password=123`. |
| `-I` | "Head." Sends a HEAD request and shows only the response headers (status, server, content-type). |
| `-L` | "Location." Follows redirects (HTTP 301/302) automatically until the final page. Without `-L`, you only see the redirect. |
| `-T file` | "Upload." Uploads `file` to the URL with PUT. |
| `-u user` | "User." Sends HTTP Basic authentication. With only a username, curl asks for the password. |
| `-X METHOD` | "Method." Sets the HTTP method: `GET` reads, `POST` creates, `PUT` replaces, `DELETE` removes. Used to test how the server handles each one. |

**Screenshots:**

Basic request:

![curl](assets/curl.png)

Save to a file with `-o`:

![curl -o](assets/curl%20-o.png)

Save with the server filename using `-O`:

![curl  -O](assets/curl%20%20-O.png)

Route through a proxy with `-x`:

![curl  -x](assets/curl%20%20-x.png)

Progress bar with `-#`:

![curl -#](assets/curl%20-%23.png)

Limit the transfer rate with `--limit-rate`:

![curl --limit-rate](assets/curl%20--limit-rate.png)

Send cookies with `-b`:

![curl -b](assets/curl%20-b.png)

Send form data with `-d`:

![curl -d](assets/curl%20-d.png)

Fetch headers only with `-I`:

![curl -I](assets/curl%20-I.png)

Follow redirects with `-L`:

![curl -L](assets/curl%20-L.png)

Upload with `-T`:

![curl -T](assets/curl%20-T.png)

Authenticate with `-u`:

![curl -u username,password](assets/curl%20-u%20username%2Cpassword.png)

Set the HTTP method with `-X`:

![curl -X](assets/curl%20-X.png)

**Explanation:**

- `curl` does the same work as a browser, but from the terminal.
- `-I` and `-IL` show redirects and headers, which helps when checking how a server responds.
- `-X` lets you test how a server handles GET, POST, PUT and DELETE.

**Important Concept:**

Use `-I` to read headers, `-L` to follow redirects, and `-X`, `-d` or `-T` to send data. `-o` and `-O` control where the response is saved.

**Tool Overview:**

- **What it does:** `curl` makes a request to a URL (HTTP, HTTPS, FTP and more) and prints or saves the response. It can set any method, header, cookie, body or auth.
- **When to use:** testing a web endpoint by hand; checking headers, status codes and redirects; sending a login POST or a JSON API call; uploading a file with PUT; downloading a single file when you want full control.
- **Where it is used:** web pentesting (checking methods like PUT/DELETE, testing auth, sending payloads), API testing, checking whether a site is up, reverse shell delivery in CTFs, scripts that call REST APIs.
- **Difference from `wget`:** `curl` is built for requests and testing; `wget` is built for downloading whole files and sites.
- **Pitfalls:** without `-o` or `-O`, binary files print to the terminal and garble it. `-L` is needed to follow redirects, otherwise you see only the redirect response.

### Task 11: wget

**Objective:**

Download files non-interactively, with control over logs, retries, speed and authentication.

**Commands Used:**

```bash
wget https://example.com
wget -O custom.html https://example.com
wget -o wget.logs https://httpbin.org/headers
wget -a wget.logs https://example.com
wget -b https://example.com
wget -i urls.txt -o wget.logs
wget -N https://httpbin.org/robots.txt
wget -t 3 --limit-rate=0.1K https://tryhackme.com/
wget -T 15 https://example.com
wget -O thm.html --limit-rate=0.1K --timeout=10 https://tryhackme.com/
wget -U "kali-user" https://httpbin.org/headers
wget -w 5 -i urls.txt
wget --wait=3 -i urls.txt
wget --limit-rate=0.1K https://example.com
wget --user=awais --password=123 -O example.html https://httpbin.org/headers
wget --user=awais --ask-password https://httpbin.org/robots.txt
```

**Flags:**

| Flag | Description |
|---|---|
| (none) | Downloads the URL and saves it with the name from the URL (`index.html`, `robots.txt`). |
| `-O file` | "Output file." Saves the download as `file` instead of the remote name. Good for choosing a clean name. |
| `-o file` | "Log file." Writes wget's progress and status messages to `file` (not the downloaded data). Overwrites the file each run. |
| `-a file` | "Append log." Same as `-o`, but adds to the end of `file` instead of replacing it. |
| `-b` | "Background." Detaches wget, so the shell is free. Progress goes to `wget-log`. Check it with `cat wget-log`. |
| `-i file` | "Input file." Reads one URL per line from `file` and downloads all of them. |
| `-N` | "Newer only." Compares timestamps and downloads only if the server copy is newer than your local file. |
| `-t n` | "Tries." Number of attempts when a download fails. `-t 3` tries three times; `-t 0` retries forever. |
| `-T n`, `--timeout=n` | Gives up on a connection that stalls for `n` seconds, then retries. Stops wget hanging on a dead server. |
| `-U "agent"` | "User-Agent." Sets the browser identity sent to the server, e.g. `kali-user`. Some sites block the default wget agent. |
| `-w n`, `--wait=n` | Pauses `n` seconds between downloads in a list. Polite to servers and avoids rate-limits. |
| `--limit-rate=n` | Caps download speed. `0.1K` is about 100 bytes/second; `1m` is 1 MB/s. |
| `--user=name` / `--password=pass` | HTTP or FTP login. The password is visible in shell history and `ps`, so avoid it on shared systems. |
| `--ask-password` | Prompts for the password without echoing it, so it stays out of history and process lists. |

**Screenshots:**

Basic download:

![wget](assets/wget.png)

Save with a different name using `-O`:

![wget -O](assets/wget%20-O.png)

Write the log with `-o`:

![curl   -o](assets/curl%20%20%20-o.png)

Append the log with `-a`:

![wget -a](assets/wget%20-a.png)

Background download with `-b`:

![wget -b](assets/wget%20-b.png)

Read URLs from a file with `-i`:

![wget -i](assets/wget%20-i.png)

Timestamping with `-N`:

![wget -N](assets/wget%20-N.png)

Retries with `-t`:

![wget -t](assets/wget%20-t.png)

Timeout with `-T` and `--timeout`:

![wget -T and --timeout](assets/wget%20-T%20and%20--timeout.png)

User-Agent with `-U`:

![wget -U](assets/wget%20-U.png)

Wait between downloads with `-w`:

![wget -w](assets/wget%20-w.png)

Wait with `--wait`:

![wget --wait](assets/wget%20--wait.png)

Limit speed with `--limit-rate`:

![wget --limit-rate](assets/wget%20--limit-rate.png)

Credentials with `--user`, `--password` and `--ask-password`:

![wget --user,--password and --user, --ask-password](assets/wget%20--user%2C--password%20and%20--user%2C%20--ask-password.png)

**Explanation:**

- `wget` is built for downloads: retries, logs and background jobs.
- `-o` overwrites the log file. `-a` keeps adding to it.
- `--ask-password` is safer than `--password`, because the password does not appear in the command.

**Important Concept:**

Use `-i` for batch downloads, `-b` with `-a` or `-o` for background jobs with logs, and `--limit-rate` or `-w` to avoid overloading a server.

**Tool Overview:**

- **What it does:** `wget` (web get) downloads files over HTTP, HTTPS and FTP. It retries on failure, can resume, can mirror a site, and runs in the background.
- **When to use:** downloading a large file or a list of files; a download that might drop and must retry or resume; a job that should run in the background while you work; grabbing a tool such as a privesc script onto a target.
- **Where it is used:** CTF and pentest setup (pulling tools or wordlists onto a Linux box), scripted backups and mirroring, automated downloads in cron jobs.
- **Difference from `curl`:** `wget` saves files by default and is simpler for downloads; `curl` is for custom requests and inspecting responses.
- **Pitfalls:** `-O` and `-o` names are different: `-O` renames the output file, `-o` writes the log. `--password` leaves the password in shell history, so prefer `--ask-password`.

### Task 12: xxd

**Objective:**

Display and convert hex dumps.

**Commands Used:**

```bash
echo "This is linux kernel and kali distro" > file.txt
xxd file.txt
xxd -b file.txt
xxd -E file.txt
xxd -c 8 file.txt
xxd -c 4 file.txt
xxd -i file.txt
xxd -l 14 file.txt
xxd -p file.txt
xxd file.txt > file.hexDump
xxd -r file.hexDump
xxd -p file.txt > file.hexPlain
xxd -r -p file.hexPlain
xxd -s 4 file.txt
xxd -s -4 file.txt
xxd -s 15 file.txt
```

**Flags:**

| Flag | Description |
|---|---|
| (none) | Shows three columns: the byte offset on the left, the bytes in hex in the middle, and the ASCII text on the right (`.` for non-printable bytes). |
| `-b` | "Bits." Shows each byte as 8 binary digits (`01010100`) instead of hex. |
| `-E` | "EBCDIC." Shows the text column in EBCDIC encoding instead of ASCII. Mostly for old IBM systems; you can ignore it for CTFs. |
| `-c n` | "Columns." Number of bytes per output row. Default is 16. `-c 8` gives 8 bytes per row. |
| `-g n` | "Group." Number of bytes grouped together between spaces. Default is 2. `-g0` removes the spaces. If `-c` is smaller than `-g`, `-c` wins. |
| `-i` | "Include." Outputs the bytes as a C array (`0x54, 0x68, ...`), ready to paste into C code. |
| `-l n` | "Length." Dumps only the first `n` bytes of the input, then stops. |
| `-p` | "Plain." Outputs one continuous hex string with no offsets, spaces or ASCII column. Good for copying a value. |
| `-r` | "Reverse." Turns a hex dump (the normal format) back into the original bytes. |
| `-r -p` | Turns a plain hex string (from `-p`) back into the original bytes. |
| `-s n` | "Seek." Starts reading at byte offset `n` (`-s 4` skips the first 4 bytes). `-s -n` starts `n` bytes before the end. |

**Screenshots:**

Default hex dump:

![xxd](assets/xxd.png)

Binary output with `-b`:

![xxd -b](assets/xxd%20-b.png)

EBCDIC column with `-E`:

![xxd -E](assets/xxd%20-E.png)

Bytes per row with `-c`:

![xxd -c](assets/xxd%20-c.png)

C include format with `-i`:

![xxd -i](assets/xxd%20-i.png)

Length limit with `-l`:

![xxd -l](assets/xxd%20-l.png)

Plain hex with `-p`:

![xxd -p](assets/xxd%20-p.png)

Revert a dump with `-r`, and a plain dump with `-r -p`:

![xxd -r, xxd -r -p](assets/xxd%20-r%2C%20xxd%20-r%20-p.png)

Seek with `-s`:

![xxd -s](assets/xxd%20-s.png)

Seek from the end with `-s -`:

![xxd -s -(starting offset in minus from the end)](assets/xxd%20-s%20-%28starting%20offset%20in%20minus%20from%20the%20end%29.png)

**Explanation:**

- `-c` sets the bytes per row. `-g` sets the bytes per group inside the row. If `-c` is smaller than `-g`, `-c` wins.
- `-s` seeks to an offset. A leading `-` counts back from the end of the file.

**Important Concept:**

`xxd` is for reading and reversing raw bytes. Use `-p` with `-r -p` for plain hex strings, which is common in CTFs and token analysis.

**Tool Overview:**

- **What it does:** `xxd` converts binary data into a hex dump (offset, hex bytes, ASCII) and can convert a hex dump back to binary. It is a hex viewer and editor.
- **When to use:** looking inside a file whose type is unknown (magic bytes at offset 0, e.g. `7f 45 4c 46` = ELF); reading a CTF file where the flag is hidden in hex; turning a hex string from a token, payload or packet capture back into bytes; extracting a part of a file with `-s` and `-l`.
- **Where it is used:** forensics and reverse engineering, CTF crypto and forensics tasks, decoding encoded payloads, checking file headers in malware analysis.
- **Pitfalls:** the hex dump is not the same as the file; `-r` needs the exact format `xxd` produced, so use `-p`/`-r -p` for plain hex. The offset `-s` counts bytes, and the example uses hex `0x10` for 16.

### Task 13: Other Modules

**Objective:**

Cover other tools that are useful for daily work: identity, networking, process control, file comparison and archives.

#### id and groups

**Commands Used:**

```bash
id
groups
pwd
id root
ls /home
id user1
id user8
```

**Explanation:**

- `id` shows the user ID (`uid`), primary group (`gid`) and every supplementary group. Permissions are checked against these numbers. Use it after getting a shell to see who you are and what groups you can use (`sudo`, `adm`, `docker` are common high-value groups).
- `groups` prints just the group names.
- `pwd` prints the current working directory.
- `id root` or `id user1` shows the same details for another account.
- `ls /home` lists the user home directories on the system.

**Screenshots:**

![id,groups](assets/id%2Cgroups.png)

#### netstat and ss

**Commands Used:**

```bash
netstat -tuln
ss -tuln
ss -t
ss -u
ss -l
ss -n | head -5
ss -p | head -5
ss -tulnp
```

**Flags:**

| Flag | Description |
|---|---|
| `-t` | "TCP." Shows TCP connections only. |
| `-u` | "UDP." Shows UDP sockets only. |
| `-l` | "Listening." Shows sockets waiting for connections (servers), not established client connections. |
| `-n` | "Numeric." Shows IPs and port numbers (`22`) instead of names (`ssh`). Faster, and shows the true port. |
| `-p` | "Process." Shows which program (name and PID) owns each socket. `ss` only. |
| `-a` | "All." Shows listening and non-listening sockets together. |

**Screenshots:**

Listening sockets with `netstat -tuln` and `ss -tuln`:

![netstat, ss](assets/netstat%2C%20ss.png)

Other `ss` flags (`-n`, `-p`):

![other ss-flags](assets/other%20ss-flags.png)

Combined flags with `-tulnp`:

![ss combined-flags](assets/ss%20combined-flags.png)

**Explanation:**

**Tool Overview:**

- **`netstat` and `ss`:** both show network sockets: which ports are open and listening, which connections are established, and which process owns each socket. `ss` (socket statistics) is the newer tool and reads directly from the kernel, so it is faster on busy systems. `netstat` is older and may be missing on new distros.
- **When to use:** after getting a shell on a box, to see what services are listening on localhost (`127.0.0.1:44569`, often an internal service you can pivot to); checking whether your listener or reverse shell is connected; finding which process holds a port (`ss -tulnp`).
- **Where it is used:** privilege escalation and post-exploitation enumeration, incident response (unexpected listening ports), troubleshooting "port already in use" errors.
- **Pitfalls:** `ss -l` alone lists netlink sockets, not network services; combine with `-t` or `-u`. Without `-p` you do not see the process, which needs root for other users' processes.

#### ps, pgrep, kill and jobs

**Commands Used:**

```bash
ps -ef | head -10
ps -ef --forest
pgrep firefox
pgrep -a firefox
kill -STOP <pid>
kill -CONT <pid>
kill -15 <pid>
sleep 300 &
jobs
kill -9 <pid>
```

**Signals:**

| Command / Flag | Description |
|---|---|
| `ps -e` | "Everyone." Lists processes from all users, not only your own. |
| `ps -f` | "Full format." Adds columns for user, parent PID (PPID), start time and full command line. |
| `ps -ef \| head -10` | Shows the first 10 lines, so you see the start of the list (PID 1 is `init`). |
| `ps --forest` | Draws parent-child relationships as a tree with `\_`. |
| `pgrep name` | "Process grep." Prints the PIDs of processes whose name matches. |
| `pgrep -a name` | Same, but also prints the full command line next to each PID. |
| `kill -STOP pid` | Pauses the process. It stays in memory but does no work. |
| `kill -CONT pid` | Resumes a process paused by `-STOP`. |
| `kill -15 pid` (SIGTERM) | Polite stop request. The program can save data and exit cleanly. This is the default for `kill`. |
| `kill -9 pid` (SIGKILL) | Forced stop. The kernel ends the process at once, with no cleanup. Use it only when `-15` does not work. |
| `jobs` | Lists background jobs in this shell (started with `&`). `[1] + running sleep 300`. |
| `sleep 300 &` | "Background." The trailing `&` runs the command in the background, so the shell is free immediately. |

**Screenshots:**

Process tree with `ps -ef` and `ps -ef --forest`:

![ps -ef, ps -ef --forest](assets/ps%20-ef%2C%20ps%20-ef%20--forest.png)

Find and terminate processes with `pgrep`, `kill` and `jobs`:

![some-random-process-terminating-cmds](assets/some-random-process-terminating-cmds.png)

**Explanation:**

- `ps -ef` lists all processes. `--forest` shows the parent-child tree.
- `pgrep` finds PIDs by name. `-a` also prints the full command line.
- `&` runs a command in the background, and `jobs` lists those background jobs.

**Tool Overview (`ps`, `pgrep`, `kill`):**

- **`ps`:** a snapshot of running processes, with PID, parent PID, user, state and command. Use it to see what is running and which user runs it.
- **`pgrep`/`pkill`:** find or signal processes by name instead of copying PIDs from `ps`.
- **`kill`:** sends a signal to a PID. The default is `TERM` (15). Use `STOP`/`CONT` to pause and resume, `KILL` (9) only as a last resort because the process cannot clean up.
- **When to use:** a program hangs and you need to stop it; you want to find a suspicious process (unknown name, odd parent, root user); you need to pause a job while you check something.
- **Where it is used:** troubleshooting, incident response (find and stop a malicious process), CTF/privesc (find a cron job or service running as root).

#### diff, comm and cmp

**Commands Used:**

```bash
diff old.txt new.txt
diff -q old.txt new.txt
diff -y old.txt new.txt
diff -u new.txt old.txt
diff -r bandit/ site/
comm file1.txt file2.txt
comm -1 file1.txt file2.txt
comm -2 file1.txt file2.txt
comm -3 file1.txt file2.txt
comm -12 file1.txt file2.txt
comm -13 file1.txt file2.txt
comm -23 file1.txt file2.txt
cmp file1.txt file2.txt
cmp -b file1.txt file2.txt
cmp -l file1.txt file2.txt
```

**Flags:**

| Tool | Flag | Description |
|---|---|---|
| `diff` | (none) | Lists the differing lines. `2c2` means line 2 changed; `<` is from the first file, `>` from the second. |
| `diff` | `-q` | "Quiet." Only says `Files a and b differ`. Use it when you need just yes/no. |
| `diff` | `-y` | "Side by side." Shows both files in two columns; a `\|` marks changed lines. |
| `diff` | `-u` | "Unified." Shows context lines around each change, with `-` for removed and `+` for added. This is the format used in patches. |
| `diff` | `-r` | "Recursive." Compares two folders. Lists files that differ and files that exist in only one folder (`Only in ...`). |
| `comm` | `-1` | Hides column 1 (lines only in file 1). |
| `comm` | `-2` | Hides column 2 (lines only in file 2). |
| `comm` | `-3` | Hides column 3 (lines common to both). Combine: `-3` shows only the unique lines of each file. |
| `comm` | `-12` | Shows only column 3: lines common to both files. |
| `comm` | `-13` | Shows only column 2: lines only in file 2. |
| `comm` | `-23` | Shows only column 1: lines only in file 1. |
| `cmp` | (none) | Stops at the first byte that differs and prints its byte number and line. |
| `cmp` | `-b` | "Print bytes." Also shows the two differing byte values, in octal and as characters. |
| `cmp` | `-l` | "List." Prints every differing byte: position, value in file 1, value in file 2 (octal). |

**Screenshots:**

`diff` flags:

![diff , diff -u, diff q, diff -y, diff -r](assets/diff%20%2C%20diff%20-u%2C%20diff%20q%2C%20diff%20-y%2C%20diff%20-r.png)

`comm` flags (`comm` needs sorted input):

![comm, -1, -2, -3, -13, -23, -12](assets/comm%2C%20-1%2C%20-2%2C%20-3%2C%20-13%2C%20-23%2C%20-12.png)

`cmp` flags:

![cmp, cmp -b, cmp -l](assets/cmp%2C%20cmp%20-b%2C%20cmp%20-l.png)

**Explanation:**

- `cmp` compares bytes. `comm` compares sorted lines. `diff` shows what changed.
- `comm -12` gives the lines common to both files, and `comm -23` gives lines unique to file 1 (column 1 is file 1's unique lines).

**Tool Overview (`diff`, `comm`, `cmp`):**

- **`diff`:** finds the lines that differ between two files, or two folders with `-r`. Shows what to change to turn one into the other. Used for code review, config drift and patches (`diff -u` output is what `patch` reads).
- **`comm`:** compares two sorted files line by line and shows lines unique to each file or common to both. Good for set operations on lists: "what is in list A but not in B".
- **`cmp`:** compares files byte by byte and stops at the first difference. Good for checking if two binaries or downloads are identical.
- **When to use:** `diff` to see code or config changes; `comm -23` to find new users or hosts that are not in an old list; `cmp` to verify a download or a copied file.
- **Where it is used:** code review, verifying backups, finding new hosts or subdomains between two scans, comparing binaries in forensics.

#### tar, gpg, base64, tee, file, stat, export, reset, systemctl

These tools were covered in the room as reference material. Only `tar --help` has a screenshot.

**Reference Commands:**

```bash
tar --help
tar -cf archive.tar file
tar -tvf archive.tar
tar -xf archive.tar
gpg --import key.gpg
base64 file.txt
tee -a output.txt
file unknown.bin
stat file.txt
export LANG='en_US.UTF-8'
reset
systemctl status ssh
```

**Screenshots:**

Help output for `tar`:

![tar --help (because i have already a brief .md file on tar)](assets/tar%20--help%20%28because%20i%20have%20already%20a%20brief%20.md%20file%20on%20tar%29.png)

**Important Concept:**

These are the everyday tools for archives, encoding, output logging, file identification, environment variables and service control. Learn them one at a time, and read the man page before running commands that change the system (`systemctl`, `kill -9`).

**Tool Overview:**

- **`tar`:** bundles files into one archive (`-c` create, `-x` extract, `-t` list, `-v` verbose, `-f` file name). Use `-z` for gzip, `-j` for bzip2. Used for backups, moving folders between machines and unpacking tools.
- **`gpg`:** encrypts, decrypts and signs files with GnuPG keys (`--import` loads a key, `-d` decrypts). Used when you find an encrypted file or key during an investigation.
- **`base64`:** encodes or decodes Base64 (`-d` decodes). Common in tokens, HTTP Basic auth and encoded payloads.
- **`tee`:** copies stdin to stdout and to a file at the same time (`-a` appends). Use it to watch output and save it together.
- **`file`:** identifies a file's real type from its content (magic bytes), not its extension.
- **`stat`:** shows full metadata for one file (see Task 2).
- **`export`:** sets an environment variable for the current shell and its child processes, for example `export LANG=...`.
- **`reset`:** restores a broken terminal (garbled output after `cat` of a binary).
- **`systemctl`:** controls systemd services (`status`, `start`, `stop`, `enable`). `service` is the older, simpler wrapper. `systemctl enable` makes a service start at boot, so changes persist.

## 5. Verification

The following commands were used to verify the practice:

```bash
du -h bandit/
grep -n -i "user" task3-file.txt
tr -cd 'a-z'
sed -e '1,5 s/linux/LINUX/gi' file.txt
awk 'END{print NR}' std.txt
sort file.txt | uniq
comm file1.txt file2.txt
curl -I https://example.com/
wget -b https://example.com
xxd -s -4 file.txt
ps -ef --forest
```

**Expected Results:**

- Directory sizes were read with `du`, and timestamps and ownership were checked with `stat`.
- Matching lines were found with `grep`, including line numbers, case-insensitive matches and recursive searches.
- Characters were deleted, squeezed and translated with `tr`.
- Fields and totals were calculated with `awk`.
- Text was replaced only in the selected line range with `sed`.
- Arguments were passed to commands with `xargs`, and NUL-safe handling was shown with `find -print0`.
- Files were compared byte by byte with `cmp`, line by line with `comm`, and changes were shown with `diff`.
- HTTP responses, headers and redirects were inspected with `curl`, and downloads were logged, retried and rate-limited with `wget`.
- Hex and binary views of a file were checked with `xxd`.
- Listening sockets and processes were inspected with `ss`, `netstat` and `ps`, and processes were stopped with `kill`.

## 6. Key Takeaways

- `du`, `stat` and `grep -n` answer "where is it, how big is it, and when did it change".
- `grep -E` takes one extended pattern, `grep -e` takes many patterns, and `grep -F` matches fixed strings.
- `tr` works on characters, `awk` works on fields and records, and `sed` edits text in a stream.
- `xargs -0` with `find -print0` handles filenames safely.
- `cmp` compares bytes, `comm` compares sorted lines, and `diff` explains what changed.
- `wget` is for downloads with retries and logs; `curl` is for inspecting and sending HTTP requests.
- `xxd -r` reverts a hex dump; `xxd -s` seeks to an offset.
- `ss` replaces `netstat`, `pgrep` finds PIDs, and `kill` signals processes. Try `-15` before `-9`.

## 7. Achievement

Practised the tools covered in the Linux Modules room on a Kali Linux VM, with screenshots for the flags used in each task.
![du -a](assets/achievement.png)

## 8. References

- [TryHackMe Linux Modules](https://tryhackme.com/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [GNU Grep Manual](https://www.gnu.org/software/grep/manual/)
- [GNU Sed Manual](https://www.gnu.org/software/sed/manual/)
- [GNU Wget Manual](https://www.gnu.org/software/wget/manual/)
- [curl Manual](https://curl.se/docs/manpage.html)
