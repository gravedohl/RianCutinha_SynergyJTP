## 1. Listing Processes

**Objective:** Find and run a renamed program using the process list.

**Commands used:**
```bash
ps -ef
ps aux
/challenge/19204-run-1934
```

**Approach:** Listed running processes, found the program's path, then ran it.

**Difficulty encountered:** Some command paths were cut short in the output. `ps auxw` can be used to show wider output.

**What I learnt:** `ps` lists running processes and their process IDs (PIDs). Different options show different details.

**Practical application:** Checking which programs are running and finding their PIDs.

## 2. Killing Processes

**Objective:** Stop the required process before running the challenge.

**Commands used:**
```bash
ps -ef
kill 110
/challenge/run
```

**Approach:** Found the PID of `/challenge/dont_run`, stopped it, then ran the challenge.

**What I learnt:** `kill` sends a signal to a process using its PID. By default, it requests termination.

**Practical application:** Stopping an unwanted running process.

## 3. Interrupting Processes

**Objective:** Interrupt a running program using the keyboard.

**Command used:**
```bash
/challenge/run
```

**Keys used:** `Ctrl+C`.

**Approach:** Started the program, then pressed `Ctrl+C` to interrupt it.

**What I learnt:** `Ctrl+C` sends an interrupt signal (SIGINT) to the foreground process, which usually causes it to exit.

**Practical application:** Stopping a running command and returning to the shell prompt.

## 4. Killing Misbehaving Processes

**Objective:** Stop the decoy process and read the required output from the named pipe.

**Commands:**
```bash
ps -ef 
kill 114
cat /tmp/flag_fifo &
/challenge/run
```

**Approach:** Find the decoy's PID in the second column. Stop the process, start the pipe reader if one is not already running, wait briefly, then run the challenge.

**What I learnt:** `kill` stops a process by its PID. Named pipes pass data between processes, and buffered data may still appear briefly after the writer stops.

**Practical application:** Stopping unwanted processes that interfere with other programs.

## 5. Suspending Processes

**Objective:** Suspend one copy of the program, then launch another.

**Commands used:**
```bash
/challenge/run
# Press Ctrl+Z
/challenge/run
```

**Approach:** Ran `/challenge/run`, pressed `Ctrl+Z` to suspend it, then ran `/challenge/run` again.

**Difficulty encountered:** Typing only `run` gave “command not found.” Used the full path `/challenge/run`.

**What I learnt:** `Ctrl+Z` pauses the foreground process without ending it and returns control to the shell.

**Practical application:** Temporarily pausing a program to run another command.

## 6. Resuming Processes

**Objective:** Suspend a program and resume it in the foreground.

**Commands used:**
```bash
/challenge/run
# Press Ctrl+Z
fg /challenge/run
```

**Approach:** Started the program, suspended it with `Ctrl+Z`, then resumed it using `fg`. Pressed Enter when asked to exit.

**Difficulty encountered:** Adding `/challenge/run` to `fg` produced a job specification warning. Using just `fg` is sufficient for the current job.

**What I learnt:** `fg` resumes a suspended job and brings it to the foreground.

**Practical application:** Continuing work in a program that was temporarily paused.

## 7. Backgrounding Processes

**Objective:** Keep one copy of the program running in the background while launching another.

**Commands used:**
```bash
/challenge/run
# Ctrl+Z
bg
/challenge/run
```

**Approach:** Started the program, suspended it with `Ctrl+Z`, resumed it using `bg`, then launched another copy.

**What I learnt:** `bg` resumes a suspended job in the background, allowing more commands to be entered.

**Practical application:** Keeping a task running while using the terminal for other work.

## 8. Foregrounding Processes

**Objective:** Bring a background process back to the foreground.

**Commands used:**
```bash
/challenge/run
# Ctrl+Z
bg
fg /challenge/run
```

**Approach:** Suspended the program, resumed it with `bg`, then brought it to the foreground using `fg`. Pressed Enter when prompted.

**Difficulty encountered:** Adding `/challenge/run` to `fg` produced a warning. Using just `fg` is sufficient for the current job.

**What I learnt:** `fg` brings a running background job back to the foreground without needing to suspend it again.

**Practical application:** Returning to a background task when it needs keyboard input.

## 9. Starting Backgrounded Processes

**Objective:** Start a program directly in the background.

**Command:**
```bash
/challenge/run &
```

**Approach:** Add `&` at the end of the command to launch it in the background.

**What I learnt:** `&` starts a background job without needing `Ctrl+Z` or `bg`.

**Practical application:** Running a task while keeping the terminal available for other commands.

## 10. Process Exit Codes

**Objective:** Retrieve a program's exit code and submit it.

**Commands used:**
```bash
/challenge/get-code
/challenge/submit-code $?
```

**Approach:** Ran `/challenge/get-code`, then immediately passed its exit code to `/challenge/submit-code` using `$?`.

**What I learnt:** `$?` stores the previous command's exit code. Usually, `0` means success and a non-zero value means failure.

**Practical application:** Checking command results and handling failures in shell scripts.
