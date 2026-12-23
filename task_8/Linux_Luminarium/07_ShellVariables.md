# Shell Variables

## 1. Printing Variables

**Objective:** Read the value stored in the `FLAG` variable.

**Commands used:**
```bash
cat FLAG
echo FLAG
cat $FLAG
```

**Approach:** Used `$FLAG` to expand the variable. Its value appeared in the error from `cat`.

**Difficulty encountered:** `cat` treated the value as a filename, while `echo FLAG` printed only the name. The correct way to display the value is `echo "$FLAG"`.

**What I learnt:** `$` accesses a variable's value.

**Practical application:** Displaying values stored in shell variables.

## 2. Setting Variables

**Objective:** Set `PWN` to `COLLEGE`.

**Command used:**
```bash
PWN=COLLEGE
```

**Approach:** Assigned the value using `=` without spaces.

**What I learnt:** Variable assignments have no spaces around `=`. Names and values are case-sensitive.

**Practical application:** Storing values for later use in commands and scripts.

## 3. Multi-word Variables

**Objective:** Store `COLLEGE YEAH` in `PWN`.

**Command used:**
```bash
PWN="COLLEGE YEAH"
```

**Approach:** Put the value inside quotes to keep the words together.

**What I learnt:** Quotes allow variable values to contain spaces.

**Practical application:** Storing messages or paths containing spaces.

## 4. Exporting Variables

**Objective:** Export `PWN=COLLEGE` while keeping `COLLEGE=PWN` unexported.

**Commands used:**
```bash
COLLEGE=PWN
PWN=COLLEGE
export PWN
/challenge/run
```

**Approach:** Set both variables, exported only `PWN`, then ran the program.

**Difficulty encountered:** Setting `PWN` alone was not enough. Also mistyped `export PW` before correcting it to `export PWN`.

**What I learnt:** Exported variables are passed to child processes.

**Practical application:** Sharing settings with programs launched from the shell.

## 5. Printing Exported Variables

**Objective:** Find the required variable in the environment.

**Command used:**
```bash
env
```

**Approach:** Listed the environment variables and located `FLAG`.

**What I learnt:** `env` displays exported variables and their values.

**Practical application:** Checking environment settings used by programs.

## 6. Storing Command Output

**Objective:** Store the program's output in `PWN`.

**Commands used:**
```bash
PWN=$(/challenge/run command)
echo $PWN
```

**Approach:** Captured the output using `$()`, then displayed the variable.

**What I learnt:** Command substitution stores a command's standard output in a variable.

**Practical application:** Saving command results for later steps in a script.

## 7. Reading Input

**Objective:** Set `PWN` to `COLLEGE` using keyboard input.

**Command used:**
```bash
read -p "Enter value for PWN: " PWN
```

**Input entered:** `COLLEGE`

**Approach:** Ran `read` and entered the required value at the prompt.

**What I learnt:** `read` stores input in a variable. `-p` displays a prompt.

**Practical application:** Asking users for information in shell scripts.

## 8. Reading Files

**Objective:** Read the required file into `PWN`.

**Command used:**
```bash
read PWN < /challenge/read_me
```

**Approach:** Redirected the file into `read` to store its first line in `PWN`.

**What I learnt:** `read` can take input from a file instead of the keyboard.

**Practical application:** Loading a line from a file into a shell variable.
