## 1. Changing Permissions

**Objective:** Make the required file readable.

**Commands used:**
```bash
cat /flag
ls -l /flag
chmod o+r /flag
cat /flag
```

**Approach:** Checked the permissions, then added read access for other users.

**Difficulty encountered:** Reading the file initially gave “Permission denied.” Adding read permission fixed it.

**What I learnt:** `chmod` changes permissions. `o+r` adds read access for other users.

**Practical application:** Controlling who can read a file.

## 2. Executable Files

**Objective:** Add execute permission and run the program.

**Commands used:**
```bash
/challenge/run
ls -l /challenge/run
chmod u+x /challenge/run
/challenge/run
```

**Approach:** Checked the file permissions and added execute access for its owner.

**Difficulty encountered:** The program could not run because execute permission was missing. Added it using `u+x`.

**What I learnt:** `x` allows a program to be executed. `u` refers to the file owner.

**Practical application:** Making scripts and programs executable.

## 3. Permission Tweaking Practice

**Objective:** Complete eight rounds of permission changes.

**Commands used (main steps):**
```bash
/challenge/run
chmod u-rw,o-r /challenge/pwn
chmod u+w,g+w /challenge/pwn
chmod u-w,g-rw /challenge/pwn
chmod u+rwx,o+rwx /challenge/pwn
chmod g+rx,g-w /challenge/pwn
chmod g+w /challenge/pwn
chmod g+x /challenge/pwn
chmod u+r /flag
cat /flag
```

**Approach:** Compared the current and required permissions, then added or removed the necessary access each round.

**Difficulty encountered:** Some pasted commands contained extra characters. Also used the invalid mode `ugw+wxr`. Retyped the commands and used `u+r` for the final file.

**What I learnt:** `+` adds permissions, `-` removes them, and commas combine changes.

**Practical application:** Adjusting specific permissions without replacing all existing permissions.

## 4. Permission Setting Practice

**Objective:** Set exact permissions for eight rounds.

**Commands used:**
```bash
/challenge/run
chmod u=rx,g=xr,o=- /challenge/pwn
chmod u=wx,g=wxr,o=rw /challenge/pwn
chmod u=-,g=r,o=w /challenge/pwn
chmod u=rx,g=rw,o=rx /challenge/pwn
chmod u=rwx,g=w,o=r /challenge/pwn
chmod u=rwx,g=wx,o=w /challenge/pwn
chmod u=rw,g=wr,o=w /challenge/pwn
chmod u=rw,g=r,o=x /challenge/pwn
chmod u+r /flag
cat /flag
```

**Approach:** Set the requested permissions for the owner, group, and other users in each round.

**What I learnt:** `=` replaces permissions for the selected category. `u`, `g`, and `o` mean owner, group, and others.

**Practical application:** Setting precise access permissions for files.