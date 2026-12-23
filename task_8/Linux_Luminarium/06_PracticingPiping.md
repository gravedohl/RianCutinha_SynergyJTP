## 1. Redirecting Output

**Objective:** Write `PWN` to a file named `COLLEGE` using output redirection.

**Command used:**
```bash
echo PWN > COLLEGE
```

**Approach:** Redirected the output of `echo` into `COLLEGE`.

**What I learnt:** `>` writes standard output to a file, replacing any existing contents.

**Practical application:** Saving command output in a file.

## 2. Redirecting More Output

**Objective:** Save the program's output in `myflag`.

**Commands used:**
```bash
/challenge/run > myflag
cat myflag
```

**Approach:** Redirected the output into `myflag`, then read the file.

**Difficulty encountered:** Running the program without redirection failed. Added `> myflag`.

**What I learnt:** Standard output and standard error are separate. Redirecting output does not automatically redirect error messages.

**Practical application:** Saving results while keeping feedback visible in the terminal.

## 3. Appending Output

**Objective:** Add output to a file without overwriting existing data.

**Commands used:**
```bash
/challenge/run >> /home/hacker/the-flag
cat /home/hacker/the-flag
```

**Approach:** Used `>>` to keep both parts of the output in the file.

**Difficulty encountered:** Using `>` caused part of the data to be overwritten. Switched to `>>`.

**What I learnt:** `>>` adds output to the end of a file.

**Practical application:** Adding new results to an existing log.

## 4. Redirecting Errors

**Objective:** Save standard output and standard error in separate files.

**Commands used:**
```bash
/challenge/run > myflag 2> instructions
cat myflag
```

**Approach:** Sent standard output to `myflag` and standard error to `instructions`.

**What I learnt:** `>` redirects standard output, while `2>` redirects standard error.

**Practical application:** Keeping program results separate from error messages.

## 5. Redirecting Input

**Objective:** Give the program a file containing `COLLEGE` as input.

**Commands used:**
```bash
echo COLLEGE > PWN
/challenge/run < PWN
```

**Approach:** Created the input file, then redirected it into the program.

**Difficulty encountered:** Initially attached the input redirection to `echo`. Fixed it by using `< PWN` with `/challenge/run`.

**What I learnt:** `<` makes a program read standard input from a file.

**Practical application:** Supplying saved input instead of typing it manually.

## 6. Grepping Stored Results

**Objective:** Save a large output and search it for the required line.

**Commands used:**
```bash
/challenge/run > /tmp/data.txt
grep "pwn.college" /tmp/data.txt
```

**Approach:** Stored the output in a file, then searched for the known prefix.

**What I learnt:** Redirection and `grep` can be combined to search saved results.

**Practical application:** Finding useful information in large log files.

## 7. Grepping Live Output

**Objective:** Search program output directly without saving it first.

**Command used:**
```bash
/challenge/run | grep pwn.college
```

**Approach:** Piped the program's output directly into `grep`.

**What I learnt:** `|` sends one command's standard output to another command's standard input.

**Practical application:** Filtering command output immediately.

## 8. Grepping Errors

**Objective:** Search text sent through standard error.

**Command used:**
```bash
/challenge/run 2>&1 | grep pwn.college
```

**Approach:** Combined standard error with standard output, then piped both into `grep`.

**What I learnt:** `2>&1` sends standard error to the same destination as standard output.

**Practical application:** Searching error messages directly from a running command.

## 9. Filtering with grep -v

**Objective:** Remove lines containing `DECOY`.

**Command used:**
```bash
/challenge/run 2>&1 | grep -v DECOY
```

**Approach:** Used `grep -v` to exclude unwanted lines.

**What I learnt:** `grep -v` displays lines that do not match the pattern.

**Practical application:** Removing unwanted messages from output or logs.

## 10. Duplicating Piped Data with tee

**Objective:** Inspect data between two commands and find the required argument.

**Commands used:**
```bash
/challenge/pwn | tee data.txt | /challenge/college
cat data.txt
/challenge/pwn --secret UIl4IqKg | /challenge/college
```

**Approach:** Used `tee` to save a copy of the piped data. Read the instructions in that copy, then reran the command with the required value.

**Difficulty encountered:** Initially used `/challenge/college` as a filename argument to `tee`. Fixed it by placing `tee` between the two commands using pipes.

**What I learnt:** `tee` saves input to a file while also passing it to standard output.

**Practical application:** Inspecting and saving intermediate output when debugging a pipeline.
