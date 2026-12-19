# overthewire bandit notes

just a personal log of commands, flags, and stuff i picked up while going through the bandit wargame on cygwin. no passwords in here obviously (keeping it spoiler-free per otw rules).

env: windows terminal / cygwin (`3855v@NadAvailable`)

---

### bandit 0
connecting over ssh on a custom port. nothing fancy, just `-p 2220`.

```bash
3855v@NadAvailable ~
$ ssh bandit0@bandit.labs.overthewire.org -p 2220

bandit0@bandit:~$ ls
readme
bandit0@bandit:~$ cat readme
```

---

### bandit 1
file is literally named `-`. running `cat -` makes it read from stdin instead of the file. have to prefix with `./` so the shell knows it's a path.

```bash
3855v@NadAvailable ~
$ ssh bandit1@bandit.labs.overthewire.org -p 2220

bandit1@bandit:~$ ls
-
bandit1@bandit:~$ cat ./-
```
*(note: `cat < -` works too)*

---

### bandit 2
filename has spaces in it. either wrap it in quotes or escape the spaces with backslashes. tab completion saves a lot of typing here.

```bash
bandit2@bandit:~$ cat "spaces in this filename"
# or
bandit2@bandit:~$ cat spaces\ in\ this\ filename
```

---

### bandit 3
hidden files start with a dot, so plain `ls` won't show them. used `ls -la` inside the `inhere` directory.

```bash
bandit3@bandit:~$ cd inhere
bandit3@bandit:~/inhere$ ls -la
bandit3@bandit:~/inhere$ cat .hidden
```

---

### bandit 4
bunch of `-file00` through `-file09` files and most are binary garbage. ran `file` on all of them at once to see which one is actually ascii text.

```bash
bandit4@bandit:~/inhere$ file ./-file*
bandit4@bandit:~/inhere$ cat ./-file07
```

---

### bandit 5
looking for a file somewhere inside `inhere` that is human-readable, exactly 1033 bytes, and not executable. `find` does all the heavy lifting.

```bash
bandit5@bandit:~/inhere$ find . -type f -size 1033c ! -executable -exec file {} +
```
![bandit 5 terminal output](./screenshots/bandit5.png)

---

### bandit 6
searching the entire filesystem (`/`) by user, group, and size. lots of permission denied spam so redirecting stderr (`2>/dev/null`) keeps the output clean.

```bash
bandit6@bandit:~$ find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

---

### bandit 7
huge `data.txt` file, just needed to grep for the line next to a specific word.

```bash
bandit7@bandit:~$ grep "millionth" data.txt
```

---

### bandit 8
`uniq` only catches duplicate lines if they're right next to each other, so you have to `sort` first. `-u` prints only the line that appears once.

```bash
bandit8@bandit:~$ sort data.txt | uniq -u
```

---

### bandit 9
binary file again. `strings` pulls out printable characters so i can grep through them for `===`.

```bash
bandit9@bandit:~$ strings data.txt | grep "==="
```

---

### bandit 10
contents are base64 encoded. quick pipe to `base64 -d` decodes it.

```bash
bandit10@bandit:~$ base64 -d data.txt
```

---

### bandit 11
rot13 cipher. `tr` translates character sets easily without writing a script.

```bash
bandit11@bandit:~$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

---

### bandit 12
annoying nested compression wrapped inside a hexdump. copied it to `/tmp` so i actually have write permissions, reversed the hex with `xxd -r`, then kept checking `file` and decompressing (`gzip`, `bzip2`, `tar`) until it was plain text.

```bash
bandit12@bandit:~$ mkdir /tmp/b12 && cp data.txt /tmp/b12/ && cd /tmp/b12
bandit12@bandit:/tmp/b12$ xxd -r data.txt > out
bandit12@bandit:/tmp/b12$ file out
```
![bandit 12 decompression steps](./screenshots/bandit12.png)

---

### bandit 13
instead of a password there's an ssh private key. can log straight into bandit14 with `-i`.

```bash
bandit13@bandit:~$ ssh -i sshkey.private bandit14@localhost -p 2220
```

---

### bandit 14
submit the current password to a service running on localhost port 30000 using netcat.

```bash
bandit14@bandit:~$ nc localhost 30000
```

---

### bandit 15
same idea as 14, except port 30001 uses ssl/tls so plain netcat won't talk to it. used `openssl s_client` instead.

```bash
bandit15@bandit:~$ openssl s_client -connect localhost:30001 -quiet
```

---

### bandit 16
had to scan ports 31000–32000 on localhost to find which ones run ssl and actually return an ssh key when given the password.

```bash
bandit16@bandit:~$ nmap -p 31000-32000 localhost
bandit16@bandit:~$ openssl s_client -connect localhost:<port> -quiet
```

---

### bandit 17
two huge password files, just diff them to see what changed.

```bash
bandit17@bandit:~$ diff passwords.old passwords.new
```

---

### bandit 18
`.bashrc` was modified to log you out immediately on login. passing the command directly to `ssh` runs it without spawning the interactive shell that kicks you out.

```bash
3855v@NadAvailable ~
$ ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"
```

---

### bandit 19
setuid binary in the home dir runs commands as `bandit20`.

```bash
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
```

---

### bandit 20
another suid binary that connects back to a localhost port you specify. spun up a netcat listener in the background, piped the password to it, then triggered the binary.

```bash
bandit20@bandit:~$ echo "<pass>" | nc -lvp 4444 &
bandit20@bandit:~$ ./suconnect 4444
```

---

### bandit 21
checked `/etc/cron.d/` to see what scheduled jobs are running. found a script that copies the password to a readable file in `/tmp`.

```bash
bandit21@bandit:~$ ls /etc/cron.d/
bandit21@bandit:~$ cat /etc/cron.d/cronjob_bandit22
```

---

### bandit 22
another cronjob. it hashes `whoami` with md5 to figure out the temp filename. just replaced `whoami` with `bandit23` to get the exact filename it writes to.

```bash
bandit22@bandit:~$ echo "I am user bandit23" | md5sum | cut -d ' ' -f 1
```

---

### bandit 23
cronjob executes everything inside a specific directory every minute and then deletes it. dropped a quick bash script in there to cat the next password into a file i created in `/tmp`, ran `chmod +x`, and waited a minute.

```bash
bandit23@bandit:~$ mkdir /tmp/myout && chmod 777 /tmp/myout
bandit23@bandit:~$ cat << 'EOF' > /var/spool/bandit24/foo/getpass.sh
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/myout/pass
EOF
bandit23@bandit:~$ chmod +x /var/spool/bandit24/foo/getpass.sh
```
![bandit 23 cron script](./screenshots/bandit23.png)

---

### bandit 24
daemon on port 30002 wants the password + a 4-digit pin. brute-forced all 10000 combinations with a simple bash loop piped into netcat.

```bash
bandit24@bandit:~$ for i in {0000..9999}; do echo "<pass> $i"; done | nc localhost 30002 | grep -v "Wrong!"
```

---

### bandit 25
bandit26's login shell is a script that calls `more`. shrinking the terminal window height forces `more` to paginate instead of exiting right away, then hitting `v` opens `vi`. from there `:set shell=/bin/bash` and `:shell` drops a normal bash shell.

```bash
bandit25@bandit:~$ ssh -i bandit26.sshkey bandit26@localhost -p 2220
# inside vi:
:set shell=/bin/bash
:shell
```

---

### bandit 26
now that i have a shell as bandit26, just ran the suid binary sitting in the home dir.

```bash
bandit26@bandit:~$ ./bandit27-do cat /etc/bandit_pass/bandit27
```

---

### bandit 27
cloned a local git repo over ssh into `/tmp` and read the readme.

```bash
bandit27@bandit:~$ cd /tmp && mkdir b27 && cd b27
bandit27@bandit:/tmp/b27$ git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo
```

---

### bandit 28
password was removed in the latest commit. checked commit history with `git log` and inspected the diff with `git show`.

```bash
bandit28@bandit:/tmp/b28/repo$ git log
bandit28@bandit:/tmp/b28/repo$ git show <commit-hash>
```

---

### bandit 29
not on main. listed all branches including remote ones and checked out `dev`.

```bash
bandit29@bandit:/tmp/b29/repo$ git branch -a
bandit29@bandit:/tmp/b29/repo$ git checkout dev
```

---

### bandit 30
checked branches and logs, nothing. turns out it was hiding inside a git tag.

```bash
bandit30@bandit:/tmp/b30/repo$ git tag
bandit30@bandit:/tmp/b30/repo$ git show secret
```

---

### bandit 31
had to push a file to remote, but `.gitignore` was blocking `.txt` files. forced the add with `-f`, committed, and pushed.

```bash
bandit31@bandit:/tmp/b31/repo$ echo "May I come in?" > key.txt
bandit31@bandit:/tmp/b31/repo$ git add -f key.txt
bandit31@bandit:/tmp/b31/repo$ git commit -m "add key"
bandit31@bandit:/tmp/b31/repo$ git push
```

---

### bandit 32
restricted "uppershell" converts everything you type to uppercase, which breaks every normal command. `$0` expands to the shell binary path regardless of case, dropping straight into a normal `/bin/sh`.

```bash
>> $0
$ cat /etc/bandit_pass/bandit33
```
