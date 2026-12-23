## 1. Learning from Documentation

**Objective:** Run the program with the argument given in its documentation.

**Command used:**
```bash
/challenge/challenge --giveflag
```

**Approach:** Read the instructions and ran the program with `--giveflag`.

**What I learnt:** Documentation explains which arguments a program needs.

**Practical application:** Checking instructions to use unfamiliar commands correctly.

## 2. Learning Complex Usage

**Objective:** Use an option that requires a file path.

**Commands used:**
```bash
/challenge/challenge --printfile /challenge/DESCRIPTION.md
/challenge/challenge --printfile /flag
```

**Approach:** Read the description, then passed `/flag` after `--printfile`.

**Difficulty encountered:** Running without arguments failed. Using `flag` also failed because the file was not in the current directory. Using `/flag` fixed it.

**What I learnt:** Some options need an extra value, such as a file path.

**Practical application:** Providing filenames or other values to command options.

## 3. Reading Manuals

**Objective:** Find the required option in the program's manual.

**Commands used:**
```bash
man challenge
/challenge/challenge --fortune
/challenge/challenge --awjnec 175
```

**Approach:** Opened the manual and used the required option with its value.

**Difficulty encountered:** `--fortune` only displayed quotes. Read the manual again and used `--awjnec 175`.

**What I learnt:** `man` displays a command's manual, including its usage and options.

**Practical application:** Looking up how to use commands directly from the terminal.

## 4. Helpful Programs

**Objective:** Use the program's help option to find the correct arguments.

**Commands used:**
```bash
/challenge/challenge --help
/challenge/challenge -p
/challenge/challenge -g 854
```

**Approach:** Read the help message, used `-p` to get the required number, then passed it to `-g`.

**Difficulty encountered:** Tried `-g` without a number and with incorrect values. Fixed it by using the number returned by `-p`.

**What I learnt:** `--help` explains a program's options. Placeholder names like `GIVE_THE_FLAG` must be replaced with actual values.

**Practical application:** Learning how to use a program when a manual is unavailable.

## 5. Help for Builtins

**Objective:** Find instructions for a shell builtin and run it correctly.

**Commands used:**
```bash
help
help challenge
challenge --secret 4aNbLDnm
```

**Approach:** Listed the builtins, read the help for `challenge`, and used the required value.

**Difficulty encountered:** Used `/challenge/challenge`, but the command was a builtin, not a program at that path. Using `challenge` directly worked.

**What I learnt:** Builtins run inside the shell. `help command` shows their instructions.

**Practical application:** Looking up shell commands such as `cd` and `read`.
