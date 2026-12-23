## 1. The Root

**Objective:** Run a program using its absolute path.

**Command used:**
```bash
/pwn
```

**Approach:** Entered `/pwn` to run the program stored in the root directory.

**What I learnt:** `/` is the root of the Linux filesystem. An absolute path starts from `/`.

**Practical application:** Using an absolute path to run a program from any directory.

## 2. Program and Absolute Paths

**Objective:** Run a program inside a directory using its absolute path.

**Command used:**
```bash
/challenge/run
```

**Approach:** Ran `run` inside the `/challenge` directory using its full path.

**What I learnt:** Slashes separate directory and file names in a path. `/challenge/run` points to `run` inside `/challenge`.

**Practical application:** Running programs inside other directories without changing the current directory.

## 3. Position thy self

**Objective:** Run the program from the required directory.

**Commands used:**
```bash
cd /etc
/challenge/run
```

**Approach:** Moved to `/etc` using `cd`, then ran `/challenge/run`.

**What I learnt:** `cd` changes the current working directory.

**Practical application:** Moving between folders and running programs from a specific location.

## 4. Position elsewhere

**Objective:** Run the program from five required directories.

**Commands used:**
```bash
cd /etc
/challenge/run
cd /usr/bin
/challenge/run
cd /etc/apt/sources.list.d
/challenge/run
cd /sys
/challenge/run
cd /usr/include
/challenge/run
```

**Approach:** Moved to each requested directory using `cd` and ran `/challenge/run`.

**What I learnt:** A program's absolute path stays the same even when the current directory changes.

## 5. Implicit Relative Paths, from /

**Objective:** Run the program using a relative path from `/`.

**Commands used:**
```bash
cd /
challenge/run
```

**Approach:** Moved to `/`, then ran `challenge/run` without a starting slash.

**What I learnt:** Relative paths start from the current directory, while absolute paths start from `/`.

**Practical application:** Using shorter paths to access files and programs from the current directory.

## 6. Explicit Relative Paths, from /

**Objective:** Run the program using a relative path starting with `.`.

**Commands used:**
```bash
cd /
/challenge/run
././challenge/run
```

**Approach:** Moved to `/`, then used `././challenge/run` to run the program.

**Difficulty encountered:** `/challenge/run` was rejected because it is an absolute path. Using `././challenge/run` worked.

**What I learnt:** `.` refers to the current directory. Repeating `./` still refers to the same location.

**Practical application:** Using `./` to specify a path starting from the current directory.

## 7. Implicit Relative Path

**Objective:** Run a program from its own directory using `./`.

**Commands used:**
```bash
cd /challenge
./run
```

**Approach:** Moved to `/challenge`, then used `./run` to execute the program.

**What I learnt:** The shell does not normally search the current directory for commands. `./run` tells it to run the program in the current directory.

**Practical application:** Running local programs and scripts using `./`.

## 8. Home Sweet Home

**Objective:** Give the program a file path inside the home directory using three characters or fewer.

**Command used:**
```bash
/challenge/run ~/a
```

**Approach:** Used `~/a`, which expands to `/home/hacker/a`, as the output file path.

**Difficulty encountered:** Initially used an incorrect program path. Fixed it by using `/challenge/run` and separating the file argument with a space.

**What I learnt:** `~` represents the home directory. The shell expands `~/a` into an absolute path.

**Practical application:** Using short paths to access or save files in the home directory.
