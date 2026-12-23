## 1. Terminal Text Editors

### nano

**Purpose:** Create and edit text files.

**Syntax and example:**
```bash
nano notes.txt
```

**Usage:** Type to edit. Press `Ctrl+O`, then Enter to save. Press `Ctrl+X` to exit.

**Practical application:** Quickly editing notes or configuration files.

### vim

**Purpose:** Create and edit files using different editing modes.

**Syntax and example:**
```bash
vim notes.txt
```

**Usage:** Press `i` to enter insert mode and type. Press Esc to return to normal mode.

- `:w` — Save.
- `:q` — Quit.
- `:wq` — Save and quit.
- `:q!` — Quit without saving.

**Practical application:** Editing files directly in a terminal or remote session.

## 2. Reading Files

**Purpose:** View a file without editing it.

**Syntax and examples:**
```bash
less notes.txt
head -n 5 notes.txt
tail -n 5 notes.txt
```

**Usage:** `less` displays a scrollable view; press `q` to exit. `head` shows the first lines, while `tail` shows the last lines.

**Practical application:** Reading long files or checking their beginning and end.

## 3. Real-time Log Monitoring

**Purpose:** Watch new lines being added to a file.

**Syntax and example:**
```bash
tail -f app.log
```

**Usage:** Leave it running to see updates. Press `Ctrl+C` to stop.

**Practice:** In another terminal, run:
```bash
echo "New log entry" >> app.log
```

**Practical application:** Monitoring application activity and errors.

## 4. Counting with wc

**Purpose:** Count lines, words, characters, or bytes.

**Syntax and examples:**
```bash
wc -l notes.txt
wc -w notes.txt
wc -m notes.txt
wc -c notes.txt
```

**Usage:** `-l` counts lines, `-w` words, `-m` characters, and `-c` bytes.

**Practical application:** Checking document length or the number of records in a file.

## 5. Removing Duplicate Lines

**Purpose:** Remove repeated adjacent lines.

**Syntax and examples:**
```bash
uniq names.txt
sort names.txt | uniq
sort names.txt | uniq -c
```

**Usage:** `uniq` removes adjacent duplicates. Sorting first brings matching lines together. `-c` shows how many times each line occurs.

**Practical application:** Creating a unique list or counting repeated entries.

## 6. Environment Configuration

### PATH

**Purpose:** Store the directories searched for commands.

**Example:**
```bash
echo "$PATH"
```

**Practical application:** Understanding where the shell looks for programs.

### which

**Purpose:** Show the path of an executable found through `PATH`.

**Example:**
```bash
which bash
```

**Practical application:** Checking which installed executable will be used.

### export

**Purpose:** Make a variable available to child processes.

**Examples:**
```bash
export PROJECT_NAME="Linux Practice"
export PATH="$HOME/bin:$PATH"
```

**Practical application:** Passing settings to programs and adding a personal command directory.

### .bashrc

**Purpose:** Store settings loaded by interactive non-login Bash shells.

**Examples:**
```bash
nano ~/.bashrc
source ~/.bashrc
```

**Usage:** Add settings such as `export PROJECT_NAME="Linux Practice"` to `.bashrc`. Use `source` to apply them to the current shell.

**Practical application:** Keeping shell settings across terminal sessions.

## 7. Package Management

### apt

**Purpose:** Manage software packages on Debian-based systems, including Ubuntu.

**Syntax and examples:**
```bash
apt search nano
sudo apt update
sudo apt install nano
sudo apt remove nano
```

**Usage:** `update` refreshes package information. `install` adds software, and `remove` uninstalls it.

**Practical application:** Installing and maintaining command-line tools.

### sudo

**Purpose:** Run an authorised command as another user, usually root.

**Syntax:**
```bash
sudo command
```

**Practical application:** Performing administration tasks that require elevated permissions.

## 8. HTTP Requests and Downloads

### curl

**Purpose:** Make HTTP requests and transfer data.

**Syntax and examples:**
```bash
curl https://example.com
curl -I https://example.com
curl -L -o page.html https://example.com
```

**Usage:** The first command displays the response body. `-I` requests headers, `-L` follows redirects, and `-o` saves the response.

**Practical application:** Testing websites or downloading content.

### wget

**Purpose:** Download files from a URL.

**Syntax and example:**
```bash
wget -O page.html https://example.com
```

**Practical application:** Saving online files to the computer.

## 9. Remote Access and File Transfer

### ssh

**Purpose:** Open a secure terminal session on another computer.

**Syntax and examples:**
```bash
ssh username@server
ssh -i ~/.ssh/id_ed25519 username@server
```

**Usage:** The second command selects a private key. Type `exit` to close the remote session.

**Practical application:** Managing an authorised remote server.

### scp

**Purpose:** Copy files securely between computers.

**Syntax and examples:**
```bash
scp notes.txt username@server:/home/username/
scp username@server:/home/username/report.txt .
```

**Usage:** The first uploads a file. The second downloads one to the current directory.

**Practical application:** Transferring documents or project files.

## 10. File Compression and Extraction

### tar

**Purpose:** Combine files into an archive, optionally with compression.

**Syntax and examples:**
```bash
tar -czf backup.tar.gz project/
tar -tzf backup.tar.gz
tar -xzf backup.tar.gz
```

**Usage:** `-c` creates, `-t` lists, `-x` extracts, `-z` uses gzip, and `-f` specifies the archive filename.

**Practical application:** Backing up a project folder.

### zip and unzip

**Purpose:** Create and extract ZIP archives.

**Syntax and examples:**
```bash
zip -r project.zip project/
unzip -l project.zip
unzip project.zip -d extracted/
```

**Usage:** `-r` includes folder contents. `unzip -l` lists files, and `-d` selects the extraction folder.

**Practical application:** Packaging files for sharing.

## 11. System Resource Monitoring

### top

**Purpose:** Display live process and resource information.

**Example:**
```bash
top
```

**Usage:** Press `q` to exit.

**Practical application:** Finding processes using significant CPU or memory.

### df

**Purpose:** Show used and available filesystem space.

**Example:**
```bash
df -h
```

**Practical application:** Checking whether a disk is nearly full.

### du

**Purpose:** Estimate disk space used by files and folders.

**Example:**
```bash
du -sh project/
```

**Usage:** `-s` gives a total, and `-h` uses readable size units.

**Practical application:** Checking the size of a project or backup.

### free

**Purpose:** Show RAM and swap usage.

**Example:**
```bash
free -h
```

**Practical application:** Checking available memory.

## 12. Terminal Shortcuts

| Shortcut | Purpose | Practical example |
|---|---|---|
| `Ctrl+R` | Search command history | Type part of an old command to find it. |
| `Ctrl+L` | Clear the visible terminal screen | Clear clutter while keeping the current command. |
| `Ctrl+A` | Move to the beginning of the command line | Edit the command name. |
| `Ctrl+E` | Move to the end of the command line | Add another argument. |

These shortcuts work in Bash's usual default editing mode.