## 1. Detaching and Attaching (tmux)

**Objective:** Detach from a tmux session and return to it later.

**Commands required:**
```bash
tmux
/challenge/run
tmux attach
```

**Keys used:** `Ctrl+B`, then `d` to detach.

**Approach:** Start tmux, detach, run `/challenge/run` outside the session, then reattach to view the result.

**What I learnt:** Detaching leaves the tmux session running. Attaching opens it again.

**Practical application:** Leaving terminal work running and returning to it later.

## 2. Switching Windows (tmux)

**Objective:** Switch to window 0 in an existing tmux session.

**Command used:**
```bash
tmux attach
```

**Keys used:** `Ctrl+B`, then `0` to select window 0.

**Approach:** Attached to the session and switched to window 0 to view the result.

**What I learnt:** A tmux session can contain multiple windows that can be selected by number.

**Practical application:** Managing several terminal tasks in one session.
