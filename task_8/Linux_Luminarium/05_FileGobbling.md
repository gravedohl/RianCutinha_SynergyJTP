## 1. Matching with *

**Objective:** Enter `/challenge` using a path of at most four characters.

**Commands used:**
```bash
cd /ch*
/challenge/run
```

**Approach:** Used `*` to match the remaining letters in `/challenge`.

**Difficulty encountered:** `/chal*` and `/cha*` exceeded the character limit. Shortened the path to `/ch*`.

**What I learnt:** `*` matches zero or more characters in a filename.

**Practical application:** Matching several filenames or shortening paths.

## 2. Matching with ?

**Objective:** Enter `/challenge` by replacing `c` and `l` with `?`.

**Commands used:**
```bash
cd /?ha??enge
/challenge/run
```

**Approach:** Replaced each required letter with one `?`.

**What I learnt:** `?` matches exactly one character.

**Practical application:** Matching filenames that differ by a single character.

## 3. Matching with []

**Objective:** Match `file_b`, `file_a`, `file_s`, and `file_h` using one pattern.

**Commands used:**
```bash
cd /challenge/files
/challenge/run file_[bash]
```

**Approach:** Used `[bash]` to match any one of the four listed letters.

**What I learnt:** Square brackets match one character from the set inside them.

**Practical application:** Selecting specific files with similar names.

## 4. Tab Completion

**Objective:** Read a file by completing its name with Tab.

**Input used:** Typed `cat /challenge/pwn`, pressed Tab, then Enter.

**Approach:** Let the shell complete the exact filename before reading it.

**Difficulty encountered:** Typing `/challenge/pwncollege` manually failed because the actual filename included an invisible character. Tab completion supplied the correct name.

**What I learnt:** Tab completion fills in the actual filename, including characters that are hard to see.

**Practical application:** Entering long or unusual filenames accurately.

## 5. Multiple Options for Tab Completion

**Objective:** Find the correct file among several similar names.

**Command used:**
```bash
cat /challenge/files/pwncollege-flag
```

**Keys used:** Tab twice to display matching names.

**Approach:** Viewed the possible completions, narrowed down the filename, then read it with `cat`.

**Difficulty encountered:** Tried using `cd` on the file. Switched to `cat` because it was not a directory.

**What I learnt:** When several names match, pressing Tab twice can list the choices.

**Practical application:** Finding the correct file when several filenames share a prefix.

## 6. Tab Completion on Commands

**Objective:** Complete and run a command using Tab.

**Command used:**
```bash
pwncollege-9496
```

**Approach:** Typed `pwncollege`, pressed Tab to complete the command, then pressed Enter.

**What I learnt:** Tab completion works for command names as well as file paths.

**Practical application:** Running commands with less typing and fewer spelling mistakes.
