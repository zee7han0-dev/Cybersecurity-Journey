# OverTheWire: Bandit

My personal progress log and command notes for the Bandit wargame.
*Passwords and flags are not written.*

---

### Level 0 → 1
* **Goal:** Log in via SSH and read the `readme` file in the home directory.
* **Command:** `ssh bandit0@bandit.labs.overthewire.org -p 2220`, then `ls` and `cat readme`
* **What I Learned:** How to specify a custom port (`-p 2220`) when connecting over SSH and read basic text files with `cat`.

### Level 1 → 2
* **Goal:** Read a file literally named `-`.
* **Command:** `cat ./-`
* **What I Learned:** A bare `-` tells Linux commands to read from standard input instead of a file, so using `./-` forces it to treat `-` as a file path.

### Level 2 → 3
* **Goal:** Read a file named `--spaces in this filename--`.
* **Command:** `cat "./--spaces in this filename--"`
* **What I Learned:** Filenames with spaces and leading dashes need to be wrapped in quotes and prefixed with `./` so the shell doesn't split the name or parse flags.

### Level 3 → 4
* **Goal:** Find a hidden file inside the `inhere` directory.
* **Command:** `cd inhere && ls -la`, then `cat ...Hiding-From-You`
* **What I Learned:** Files starting with a dot (`.`) are hidden by default; `ls -la` reveals them along with permissions and details.

### Level 4 → 5
* **Goal:** Find the only human-readable file inside `inhere`.
* **Command:** `file ./-file0*`, then `cat ./-file07`
* **What I Learned:** The `file` command inspects a file's actual contents/type instead of trusting its name or extension.

### Level 5 → 6
* **Goal:** Find a file inside `inhere` that is human-readable, exactly 1033 bytes, and not executable.
* **Command:** `find . -type f -size 1033c ! -executable`
* **What I Learned:** Combining `find` flags (`-size`, `c` for bytes, and `!` to negate) filters through nested directories quickly.

### Level 6 → 7
* **Goal:** Find a file anywhere on the server owned by `bandit7`, group `bandit6`, and 33 bytes in size.
* **Command:** `find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null`
* **What I Learned:** Redirecting standard error (`2>/dev/null`) hides all the noisy "Permission denied" errors when searching from root (`/`).

### Level 7 → 8
* **Goal:** Find the password stored next to the word `millionth` in `data.txt`.
* **Command:** `grep "millionth" data.txt`
* **What I Learned:** `grep` pulls matching lines out of huge text files instantly without opening them in an editor.

### Level 8 → 9
* **Goal:** Find the only line in `data.txt` that appears once.
* **Command:** `sort data.txt | uniq -u`
* **What I Learned:** `uniq -u` only works reliably when identical lines are adjacent, so you have to pipe `sort` into it first.

### Level 9 → 10
* **Goal:** Extract the password from a binary-like `data.txt` file where it's preceded by several `=` signs.
* **Command:** `strings data.txt | grep "==="`
* **What I Learned:** `strings` strips out unreadable binary garbage and prints only human-readable text sequences.

### Level 10 → 11
* **Goal:** Decode a Base64-encoded string in `data.txt`.
* **Command:** `base64 -d data.txt`
* **What I Learned:** Base64 is encoding (not encryption), and `base64 -d` reverses it straight from the terminal.

### Level 11 → 12
* **Goal:** Decode text where all letters have been rotated by 13 positions (ROT13).
* **Command:** `cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'`
* **What I Learned:** `tr` translates/shifts character sets cleanly in one line—super handy for simple substitution ciphers like ROT13.

### Level 12 → 13
* **Goal:** Reverse a hex dump and decompress a file that was repeatedly compressed with `gzip`, `bzip2`, and `tar`.
* **Command:** `mkdir /tmp/work && cp data.txt /tmp/work`, then `xxd -r data.txt > data.bin`, checking with `file` at each step and extracting with `gzip -d`, `bzip2 -d`, and `tar -xf`.
* **What I Learned:** You have to work in `/tmp` when the home directory isn't writable, and pairing `file` with the right decompression flag lets you peel back nested archives layer by layer.

### Level 13 → 14
* **Goal:** Log into `bandit14` using the provided SSH private key file instead of a password.
* **Command:** `ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220` (and read `/etc/bandit_pass/bandit14` once logged in)
* **What I Learned:** Key-based SSH authentication uses a private key file (`-i`) instead of a password, which is safer and avoids brute-force attacks.

---

### Level 14 → 15
* **Goal:** 
* **Command:** 
* **What I Learned:** 
