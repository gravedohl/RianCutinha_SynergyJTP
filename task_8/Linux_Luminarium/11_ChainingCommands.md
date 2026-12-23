## 1. Chaining with Semicolons

**Objective:** Run two commands in order using a semicolon.

**Command used:**
```bash
/challenge/pwn; /challenge/college
```

**Approach:** Joined the commands with `;`.

**What I learnt:** `;` runs commands one after another, regardless of whether the first succeeds.

**Practical application:** Running several commands on one line.

## 2. Building on Success

**Objective:** Run the second command only if the first succeeds.

**Command used:**
```bash
/challenge/first-success && /challenge/second
```

**Approach:** Connected the commands using `&&`.

**What I learnt:** `&&` runs the next command only when the previous command exits successfully.

**Practical application:** Running a program only after its setup succeeds.

## 3. Handling Failure

**Objective:** Run the second command only if the first fails.

**Command used:**
```bash
/challenge/first-failure || /challenge/second
```

**Approach:** Connected the commands using `||`.

**What I learnt:** `||` runs the next command when the previous command fails.

**Practical application:** Providing a fallback action when something goes wrong.

## 4. Your First Shell Script

**Objective:** Run two commands from a shell script.

**Commands used:**
```bash
vim x.sh
bash x.sh
```

**Script contents:**
```bash
/challenge/pwn
/challenge/college
```

**Approach:** Saved the commands in `x.sh` and ran it with Bash.

**What I learnt:** A shell script stores commands that can be run together.

**Practical application:** Automating repeated tasks.

## 5. Redirecting Script Output

**Objective:** Send the output of two commands to one program.

**Commands used:**
```bash
vim x.sh
bash x.sh | /challenge/solve
```

**Script contents:**
```bash
/challenge/pwn
/challenge/college
```

**Approach:** Put both commands in a script and piped its output into `/challenge/solve`.

**What I learnt:** A script's output can be redirected or piped like any other command.

**Practical application:** Combining several command outputs for further processing.

## 6. Executable Shell Scripts

**Objective:** Run a script directly without typing `bash`.

**Commands used:**
```bash
vim script.sh
chmod ugo+rwx script.sh
./script.sh
```

**Script contents:**
```bash
/challenge/solve
```

**Approach:** Created the script, added permissions, and ran it using `./script.sh`.

**What I learnt:** Execute permission allows a script to be launched directly. Only adding execute permission was needed here.

**Practical application:** Creating scripts that can be run as commands.

## 7. Understanding Shebangs

**Objective:** Create an executable script with the correct interpreter line.

**Commands used:**
```bash
printf '%s\n' '#!/bin/bash' 'echo "hack the planet"' > /home/hacker/solve.sh
sed -i 's/\r$//' /home/hacker/solve.sh
chmod +x /home/hacker/solve.sh
head -n 1 /home/hacker/solve.sh
/challenge/run
```

**Approach:** Added `#!/bin/bash` as the first line, made the script executable, and checked it.

**Difficulty encountered:** The first script had no shebang. Recreated it with the shebang at the start.

**What I learnt:** A shebang tells Linux which interpreter should run the script.

**Practical application:** Making scripts run with the intended interpreter.

## 8. Scripting with Arguments

**Objective:** Print two arguments in reverse order.

**Script contents — `/home/hacker/solve.sh`:**
```bash
#!/bin/bash
echo "$2 $1"
```

**Commands used:**
```bash
chmod +x /home/hacker/solve.sh
/home/hacker/solve.sh pwn college
/challenge/run
```

**Approach:** Printed the second argument before the first and tested the script.

**What I learnt:** `$1` holds the first argument, and `$2` holds the second.

**Practical application:** Writing reusable scripts that accept different inputs.

## 9. Scripting with Conditionals

**Objective:** Print `college` only when the argument is `pwn`.

**Script contents — `/home/hacker/solve.sh`:**
```bash
#!/bin/bash
if [ "$1" = "pwn" ]; then
    echo "college"
fi
```

**Commands used:**
```bash
chmod +x /home/hacker/solve.sh
/home/hacker/solve.sh pwn
/home/hacker/solve.sh foo
/challenge/run
```

**Approach:** Used an `if` statement and tested matching and non-matching inputs.

**What I learnt:** `if` runs commands only when a condition is true.

**Practical application:** Making scripts respond to specific inputs.

## 10. Scripting with Default Cases

**Objective:** Print `college` for `pwn` and `nope` for other inputs.

**Script contents — `/home/hacker/solve.sh`:**
```bash
#!/bin/bash
if [ "$1" = "pwn" ]; then
    echo "college"
else
    echo "nope"
fi
```

**Commands used:**
```bash
chmod +x /home/hacker/solve.sh
/home/hacker/solve.sh pwn
/home/hacker/solve.sh hack
/challenge/run
```

**Approach:** Added an `else` block to handle other inputs.

**What I learnt:** `else` runs when the `if` condition is false.

**Practical application:** Providing a default response for unexpected input.

## 11. Scripting with Multiple Conditions

**Objective:** Print different messages for several possible arguments.

**Script contents — `/home/hacker/solve.sh`:**
```bash
#!/bin/bash
if [ "$1" = "hack" ]; then
    echo "the planet"
elif [ "$1" = "pwn" ]; then
    echo "college"
elif [ "$1" = "learn" ]; then
    echo "linux"
else
    echo "unknown"
fi
```

**Commands used:**
```bash
chmod +x /home/hacker/solve.sh
/home/hacker/solve.sh hack
/home/hacker/solve.sh pwn
/home/hacker/solve.sh learn
/home/hacker/solve.sh foo
/challenge/run
```

**Approach:** Used `elif` for extra conditions and tested each possible response.

**What I learnt:** `elif` checks another condition when earlier conditions are false.

**Practical application:** Handling several options in one script.

## 12. Reading Shell Scripts

**Objective:** Read a script to find its required input.

**Commands used:**
```bash
file /challenge/run
ls -l /challenge/run
less /challenge/run
echo 'hack the PLANET' | /challenge/run
```

**Approach:** Checked the file type, read the script, and supplied the required text through a pipe.

**What I learnt:** Reading a script reveals its logic and expected input.

**Practical application:** Understanding and debugging existing scripts.