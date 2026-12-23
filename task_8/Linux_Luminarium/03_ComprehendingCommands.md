## 1. Cat: Not the Pet, but the Command!

**Objective:** Read a file in the home directory.

**Command used:**
```bash
cat flag
```

**Approach:** Used `cat` to display the file's contents.

**What I learnt:** `cat` reads and displays text from files.

**Practical application:** Reading text files in the terminal.

## 2. Catting Absolute Paths

**Objective:** Read a file using its absolute path.

**Command used:**
```bash
cat /flag
```

**Approach:** Used `/flag` to read the file stored in the root directory.

**What I learnt:** An absolute path lets us access a file from any directory.

**Practical application:** Reading files without changing directories.

## 3. More Catting Practice

**Objective:** Read a file in another directory without using `cd`.

**Command used:**
```bash
cat /usr/share/gtksourceview-4/flag
```

**Approach:** Passed the given absolute path to `cat`.

**What I learnt:** Commands can access files inside several nested directories.

**Practical application:** Reading files stored deep inside the filesystem.

## 4. Grepping for a Needle in a Haystack

**Objective:** Find a matching line in a large file.

**Command used:**
```bash
grep pwn.college /challenge/data.txt
```

**Approach:** Searched for the known text prefix using `grep`.

**What I learnt:** `grep` displays lines that match a search pattern.

**Practical application:** Finding specific messages in large text files or logs.

## 5. Comparing Files

**Objective:** Find the difference between two files.

**Command used:**
```bash
diff /challenge/decoys_and_real.txt /challenge/decoys_only.txt
```

**Approach:** Compared the files to find the extra line.

**What I learnt:** `diff` shows differences between files line by line.

**Practical application:** Checking changes between two versions of a file.

## 6. Listing Files

**Objective:** Find and run a renamed program.

**Commands used:**
```bash
ls /challenge
/challenge/19528-renamed-run-8168
```

**Approach:** Listed the directory contents, then ran the program using its name.

**What I learnt:** `ls` lists visible files and directories.

**Practical application:** Finding filenames and exploring folders.

## 7. Touching Files

**Objective:** Create two empty files.

**Commands used:**
```bash
/challenge/run
touch /tmp/pwn
touch /tmp/college
/challenge/run
```

**Approach:** Created both required files using `touch`, then ran the program again.

**Difficulty encountered:** The first check failed because the files did not exist. Creating them fixed it.

**What I learnt:** `touch` creates an empty file if it does not already exist.

**Practical application:** Creating files for scripts or other tasks.

## 8. Removing Files

**Objective:** Delete the specified file.

**Commands used:**
```bash
/challenge/check
ls
rm delete_me
/challenge/check
```

**Approach:** Located `delete_me`, removed it, then checked the result.

**Difficulty encountered:** The first check showed that the file still existed. Removed it before checking again.

**What I learnt:** `rm` removes files.

**Practical application:** Cleaning up unwanted files.

## 9. Moving Files

**Objective:** Move a file to the required location.

**Commands used:**
```bash
/challenge/check
ls
mv /flag /tmp/hack-the-planet
/challenge/check
```

**Approach:** Used `mv` to move the file and give it a new name.

**Difficulty encountered:** The first check failed because the destination file did not exist. Moving the file fixed it.

**What I learnt:** `mv` can move or rename files.

**Practical application:** Organising files into different folders.

## 10. Hidden Files

**Objective:** Find and read a hidden file.

**Commands used:**
```bash
ls -a /
cat /.flag-274892722913504
```

**Approach:** Listed hidden files in `/`, then read the required file.

**What I learnt:** Filenames starting with `.` are hidden from normal `ls` output. `ls -a` shows them.

**Practical application:** Finding hidden settings and configuration files.

## 11. An Epic Filesystem Quest

**Objective:** Follow clues across directories to find the final file.

**Commands used (main steps):**
```bash
cd /
ls
cat DISPATCH

cd /usr/lib/x86_64-linux-gnu/perl/5.38.2/auto/Math/BigInt
ls -a
cat .NOTE

ls -a /usr/lib/python3/dist-packages/urllib3/__pycache__
cat /usr/lib/python3/dist-packages/urllib3/__pycache__/BRIEF-TRAPPED

cd /usr/share/perl5/Debian/DebConf
ls -a
cat INFO

ls -a /usr/share/terminfo
cat /usr/share/terminfo/EVIDENCE-TRAPPED

ls /usr/lib/python3/dist-packages/chardet
cat /usr/lib/python3/dist-packages/chardet/CLUE

ls -a /var/cache/man/ja
cat /var/cache/man/ja/BLUEPRINT

cd /usr/lib/x86_64-linux-gnu/perl-base/unicore/lib/QMark
ls -a
cat .NUGGET

cd /usr/lib/x86_64-linux-gnu/perl/5.38.2/auto/Compress/Raw
ls
cat HINT
```

**Approach:** Read each clue and followed its instructions. Used `cd` for delayed clues, absolute paths for trapped clues, and `ls -a` for hidden clues.

**Difficulty encountered:** Tried reading a directory with `cat`, used the invalid option `cat -a`, and typed `LS` instead of `ls`. Corrected these commands to continue.

**What I learnt:** `cd`, `ls`, and `cat` work together to explore directories and read files.

**Practical application:** Finding information spread across several folders.

## 12. Making Directories

**Objective:** Create a directory with a file inside it.

**Commands used:**
```bash
/challenge/run
mkdir /tmp/pwn
cd /tmp/pwn
touch college
/challenge/run
```

**Approach:** Created `/tmp/pwn`, entered it, and created the file `college`.

**Difficulty encountered:** The first check failed because the directory did not exist. Created the directory and file before retrying.

**What I learnt:** `mkdir` creates directories, while `touch` creates empty files.

**Practical application:** Setting up folders and files for a project.

## 13. Finding Files

**Objective:** Find a file named `flag` in an unknown location.

**Commands used (main steps):**
```bash
find / -name flag
cat /usr/lib/python3/dist-packages/pwnlib/flag
```

**Approach:** Searched from `/` and checked the results until the correct file was found.

**Difficulty encountered:** Initially left out the name after `-name`. Some results were directories, and some locations gave permission errors.

**What I learnt:** `find` searches through directories. A name search can match both files and directories.

**Practical application:** Locating files when their folder is unknown.

## 14. Linking Files

**Objective:** Make the program read `/flag` through a symbolic link.

**Commands used:**
```bash
ln -s /flag /home/hacker/not-the-flag
/challenge/catflag
file /home/hacker/not-the-flag
```

**Approach:** Tried creating the link, then ran the program. Used `file` to confirm that the existing path was already a symbolic link to `/flag`.

**Difficulty encountered:** `ln -s` reported that the file already existed. The existing link already pointed to the correct target.

**What I learnt:** A symbolic link points to another path. In `ln -s`, the target comes before the link name.

**Practical application:** Accessing the same file through another path without copying it.
