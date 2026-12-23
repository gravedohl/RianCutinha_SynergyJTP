## 1. Translating Characters

**Objective:** Swap uppercase and lowercase letters in the output.

**Command used:**
```bash
/challenge/run | tr 'a-zA-Z' 'A-Za-z'
```

**Approach:** Piped the output into `tr` to reverse the letter casing.

**What I learnt:** `tr` replaces characters with corresponding characters from another set.

**Practical application:** Changing letter case in text.

## 2. Deleting Characters

**Objective:** Remove the extra `^` and `%` characters.

**Command used:**
```bash
/challenge/run | tr -d '^%'
```

**Approach:** Used `tr -d` to delete both unwanted characters.

**What I learnt:** `tr -d` removes the specified characters from input.

**Practical application:** Cleaning unwanted symbols from text.

## 3. Deleting Newlines

**Objective:** Join output split across several lines.

**Command used:**
```bash
/challenge/run | tr -d '\n'
```

**Approach:** Removed newline characters to combine the output into one line.

**What I learnt:** `\n` represents a newline when used with `tr`.

**Practical application:** Converting multiline text into a single line.

## 4. Extracting the First Lines with head

**Objective:** Send only the first seven lines to another program.

**Command used:**
```bash
/challenge/pwn | head -n 7 | /challenge/college
```

**Approach:** Used `head -n 7` between the two programs to limit the output.

**What I learnt:** `head -n` selects a specific number of lines from the beginning.

**Practical application:** Previewing files or limiting long command output.

## 5. Extracting Specific Sections of Text

**Objective:** Extract the second column and join its characters.

**Commands used:**
```bash
/challenge/run
/challenge/run | cut -d ' ' -f2 | tr -d '\n'
```

**Approach:** Checked the output, selected the second space-separated column, then removed newlines.

**What I learnt:** `cut -d` sets the separator, and `-f` selects the field.

**Practical application:** Extracting specific columns from structured text.

## 6. Sorting Data

**Objective:** Sort the file to bring the required line to the top.

**Command used:**
```bash
sort -r /challenge/flags.txt
```

**Approach:** Used reverse sorting because the required line would normally appear last.

**What I learnt:** `sort` orders lines, and `-r` reverses that order.

**Practical application:** Organising text lists in ascending or descending order.
