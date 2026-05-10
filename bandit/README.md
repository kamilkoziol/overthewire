# Bandit

Bandit is a beginner-friendly wargame at [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/) aimed at people who are new to the command line. Each level gives you SSH credentials and a goal: find the password for the next level. The game covers Linux basics, file manipulation, networking, cryptography, and git.

**Connection:** `ssh -p 2220 banditN@bandit.labs.overthewire.org`  
**Helper script:** `./login N` (connects as banditN)

Passwords are stored in `solution` (one per line, line N = password for banditN).

---

## Level-by-level summary

### Level 0 → 1: SSH, reading a file
- Connect via SSH; read `readme` in the home directory.
- **Commands:** `ssh`, `cat`
- **Concepts:** SSH login, basic file reading

### Level 1 → 2: Files named with a dash (`-`)
- The file is literally named `-`. A bare `-` means stdin to most tools.
- **Commands:** `cat ./-`
- **Concepts:** Escaping special filenames with `./`

### Level 2 → 3: Filenames with spaces
- The file is named `spaces in this filename`.
- **Commands:** `cat "spaces in this filename"` or `cat spaces\ in\ this\ filename`
- **Concepts:** Quoting / escaping spaces in shell

### Level 3 → 4: Hidden files
- Password is in a hidden file inside `inhere/`.
- **Commands:** `ls -la`, `cat .hidden`
- **Concepts:** Files starting with `.` are hidden; `ls -a` reveals them

### Level 4 → 5: Finding the human-readable file
- Multiple files in `inhere/`; only one is ASCII text.
- **Commands:** `file inhere/*`, `cat inhere/-file07`
- **Concepts:** `file` command identifies file type without relying on extension

### Level 5 → 6: find with size and permissions
- File is human-readable, 1033 bytes, non-executable.
- **Commands:** `find inhere/ -readable -size 1033c ! -executable`
- **Concepts:** `find` flags `-size` (c=bytes), `-readable`, `!` negation

### Level 6 → 7: find by owner/group across filesystem
- File is owned by user `bandit7`, group `bandit6`, 33 bytes.
- **Commands:** `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`
- **Concepts:** `find` with `-user`, `-group`; redirect stderr with `2>/dev/null`

### Level 7 → 8: grep for a specific word
- Password is next to the word `millionth` in `data.txt`.
- **Commands:** `grep millionth data.txt`
- **Concepts:** `grep` for searching text in files

### Level 8 → 9: Finding the unique line
- Password is the only line that appears exactly once in `data.txt`.
- **Commands:** `sort data.txt | uniq -u`
- **Concepts:** `sort` + `uniq -u` (unique lines only); `uniq` requires sorted input

### Level 9 → 10: strings in a binary file
- Password is in `data.txt` (binary), preceded by `=` signs.
- **Commands:** `strings data.txt | grep ===`
- **Concepts:** `strings` extracts human-readable text from binary files

### Level 10 → 11: base64 decoding
- `data.txt` is base64-encoded.
- **Commands:** `base64 -d data.txt`
- **Concepts:** base64 encoding/decoding; `-d` flag for decode

### Level 11 → 12: ROT13
- `data.txt` has all letters rotated 13 positions (ROT13).
- **Commands:** `cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'`
- **Concepts:** `tr` for character translation; ROT13 is its own inverse

### Level 12 → 13: Repeated compression layers
- `data.txt` is a hex dump of a file compressed multiple times (gzip, bzip2, tar).
- **Commands:** `xxd -r data.txt > data`, then repeatedly `file data` and decompress:
  - gzip: `mv data data.gz && gzip -d data.gz`
  - bzip2: `mv data data.bz2 && bzip2 -d data.bz2`
  - tar: `tar xf data`
- **Concepts:** `xxd -r` reverses a hex dump; `file` identifies compression type; layered decompression

### Level 13 → 14: SSH with a private key
- No password; instead, there's `sshkey.private` for bandit14.
- **Commands:** `ssh -i sshkey.private -p 2220 bandit14@localhost`
- **Concepts:** SSH key authentication with `-i`; key stored as `bandit14_sshkey.private` locally

### Level 14 → 15: Submitting to a local port
- Submit the current password to `localhost:30000` to get the next one.
- **Commands:** `echo <password> | nc localhost 30000`
- **Concepts:** `nc` (netcat) for TCP connections; piping to network services

### Level 15 → 16: SSL/TLS connection
- Same as level 14 but the port uses SSL.
- **Commands:** `echo <password> | openssl s_client -connect localhost:30001 -quiet`
- **Concepts:** `openssl s_client` for SSL/TLS connections; `-quiet` suppresses handshake output

### Level 16 → 17: Port scanning + SSL
- One port in range 31000–32000 speaks SSL and returns the next credential (an SSH key).
- **Commands:** `nmap -p 31000-32000 --open -sV localhost`, then `openssl s_client -connect localhost:<port> -quiet`
- **Concepts:** `nmap` for port/service scanning; combining SSL client with discovered ports

### Level 17 → 18: diff between two files
- Password is the only line changed between `passwords.old` and `passwords.new`.
- **Commands:** `diff passwords.old passwords.new`
- **Concepts:** `diff` shows line-level differences; `<` = old, `>` = new

### Level 18 → 19: SSH with an inline command (bypassing `.bashrc`)
- `.bashrc` logs you out immediately on interactive login.
- **Commands:** `ssh -p 2220 bandit18@bandit.labs.overthewire.org cat readme`
- **Concepts:** Passing a command to `ssh` runs it non-interactively, skipping `.bashrc`

### Level 19 → 20: SUID binaries
- `bandit20-do` is a SUID binary that runs commands as bandit20.
- **Commands:** `./bandit20-do cat /etc/bandit_pass/bandit20`
- **Concepts:** SUID bit (`s` in `ls -l`); binary runs with owner's privileges regardless of who executes it

### Level 20 → 21: Netcat listener + SUID client
- `suconnect` connects to a local port, reads a password, and replies with the next one if correct.
- **Commands:** `echo <current_pass> | nc -l -p 1234 &` then `./suconnect 1234`
- **Concepts:** `nc -l` listen mode; backgrounding with `&`; two processes communicating via local TCP

### Level 21 → 22: Cron jobs
- A cron job runs a script and writes the next password to `/tmp/`.
- **Commands:** `cat /etc/cron.d/cronjob_bandit22`, then read the script it references
- **Concepts:** Cron job files in `/etc/cron.d/`; following the chain from cron config → script → output file

### Level 22 → 23: Cron script analysis
- Cron script creates a filename from an `md5sum` of the username.
- **Commands:** `echo I am user bandit23 | md5sum | cut -d ' ' -f 1`, then `cat /tmp/<hash>`
- **Concepts:** Understanding shell scripts; predicting output by running the same logic manually

### Level 23 → 24: Writing a cron-executed script
- A cron job runs every script dropped in `/var/spool/bandit24/foo/` as bandit24.
- **Steps:** Write a script that copies `/etc/bandit_pass/bandit24` to a world-writable `/tmp/` dir; make it executable; wait for cron.
- **Concepts:** World-writable directories; cron as a different user; file permissions (`chmod`)

### Level 24 → 25: Brute-forcing a 4-digit PIN
- Daemon on port 30002 needs the current password + a 4-digit PIN.
- **Commands:** Generate all 10000 combos and pipe to nc:
  ```bash
  for i in $(seq -w 0000 9999); do echo "<password> $i"; done | nc localhost 30002 | grep -v Wrong
  ```
- **Concepts:** Shell loop brute force; `seq -w` for zero-padded numbers; filtering nc output with grep

### Level 25 → 26: Escaping a restricted shell via `more`
- bandit26's shell is `/usr/bin/showtext` (a script that runs `more`). Make the terminal small so `more` pauses, then press `v` to open `vi`.
- **Commands (inside vi):** `:e /etc/bandit_pass/bandit26`
- **Concepts:** Identifying a user's shell (`/etc/passwd`); `more` pager escape to editor; `vi` as a shell escape vector

### Level 26 → 27: Shell escape from vi + SUID
- Still in `vi` from previous level. Set shell and escape, then use a SUID binary.
- **Commands (inside vi):** `:set shell=/bin/bash` then `:shell`, then `./bandit27-do cat /etc/bandit_pass/bandit27`
- **Concepts:** `vi` `:set shell` and `:shell` commands; chaining shell escapes with SUID binaries

### Level 27 → 28: git clone
- Password is in a git repository on localhost.
- **Commands:** `git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo`
- **Concepts:** `git clone` over SSH with custom port; reading repo contents

### Level 28 → 29: git log / commit history
- Password was in a file but was "fixed" (replaced with `x`s) in a later commit.
- **Commands:** `git log --oneline`, `git show <commit-hash>`
- **Concepts:** `git log` to browse history; `git show` to inspect a specific commit's diff

### Level 29 → 30: git branches
- Password is not in master but in a `dev` branch.
- **Commands:** `git branch -a`, `git checkout dev`, `cat README.md`
- **Concepts:** Remote-tracking branches; `git branch -a` shows all branches including remotes

### Level 30 → 31: git tags
- No useful history or branches; password is stored in a git tag.
- **Commands:** `git tag`, `git show secret`
- **Concepts:** Lightweight git tags can store arbitrary data; `git show <tag>` reveals it

### Level 31 → 32: git push with .gitignore bypass
- Must push `key.txt` with content `May I come in?` to master, but `.gitignore` excludes `*.txt`.
- **Commands:** `git add -f key.txt`, `git commit -m "add key"`, `git push origin master`
- **Concepts:** `git add -f` force-adds ignored files; `.gitignore` is advisory, not a hard lock

### Level 32 → 33: Uppercase shell escape
- The "uppercase shell" converts all input to uppercase, breaking most commands.
- **Commands:** `$0` (expands to the shell name, bypasses uppercase conversion → drops into `/bin/sh`)
- **Concepts:** Special shell variables (`$0`); SUID on the shell binary grants bandit33 privileges

### Level 33: Game complete
- A congratulatory message. The game is finished.

---

## Key tools & concepts reference

### File manipulation
| Command / Concept | Notes |
|---|---|
| `cat ./-` | Read a file named `-` |
| `cat "file with spaces"` | Quote filenames with spaces |
| `ls -la` | Show hidden files |
| `file <path>` | Identify file type |
| `strings <binary>` | Extract readable text from binary |
| `xxd -r` | Reverse a hex dump back to binary |

### Searching
| Command | Notes |
|---|---|
| `grep <pattern> <file>` | Search for text in a file |
| `find / -user X -group Y -size Nc 2>/dev/null` | Find by owner/group/size, suppress permission errors |
| `sort file \| uniq -u` | Find lines that appear exactly once |

### Encoding & encryption
| Command | Notes |
|---|---|
| `base64 -d` | Decode base64 |
| `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | ROT13 via character translation |
| `openssl s_client -connect host:port -quiet` | Connect over SSL/TLS |

### Compression
| Format | Decompress |
|---|---|
| gzip | `gzip -d file.gz` |
| bzip2 | `bzip2 -d file.bz2` |
| tar | `tar xf file.tar` |

### Networking
| Command | Notes |
|---|---|
| `nc host port` | Connect and send/receive |
| `nc -l -p PORT` | Listen on a port |
| `echo data \| nc host port` | Pipe data to a service |
| `nmap -p START-END --open -sV host` | Scan port range, show service versions |
| `openssl s_client -connect host:port` | SSL/TLS client |

### SSH
| Command | Notes |
|---|---|
| `ssh -p PORT user@host` | Connect on non-default port |
| `ssh -i keyfile user@host` | Authenticate with private key |
| `ssh user@host <command>` | Run command without interactive shell |

### Permissions & SUID
| Concept | Notes |
|---|---|
| SUID bit | `s` in `ls -l` — binary runs as its owner |
| `chmod +x file` | Make a file executable |
| `find / -perm /4000` | Find SUID binaries |

### Cron
| Path / Command | Notes |
|---|---|
| `/etc/cron.d/` | System cron job definitions |
| `* * * * * user script` | Format: min hour dom month dow user command |

### Git
| Command | Notes |
|---|---|
| `git clone ssh://user@host:port/path` | Clone over SSH with custom port |
| `git log --oneline` | Compact commit history |
| `git show <hash>` | Show diff and metadata of a commit |
| `git branch -a` | List all branches including remote-tracking |
| `git checkout <branch>` | Switch branch |
| `git tag` | List tags |
| `git show <tag>` | Show tag content |
| `git add -f <file>` | Force-add a file that is gitignored |

### Shell escapes
| Context | Technique |
|---|---|
| `more` pager | Shrink terminal → press `v` to open vi |
| `vi` | `:set shell=/bin/bash` then `:shell` |
| Uppercase shell | Type `$0` to invoke the underlying shell |
| SSH + hostile `.bashrc` | Pass command directly: `ssh user@host cat file` |
