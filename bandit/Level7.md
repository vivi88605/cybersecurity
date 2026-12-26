# Bandit Level 6 → Level 7

### Level Goal

The password for the next level is stored somewhere on the server and has all of the following properties:

- owned by user bandit7
- owned by group bandit6
- 33 bytes in size

### Commands you may need to solve this level

ls , cd , cat , file , du , find , grep

## NOTE

### 在 Linux 下使用 find 指令查詢目錄與檔案的速查筆記

https://blog.miniasp.com/post/2010/08/27/Linux-find-command-tips-and-notice

## STEPS

```shell
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

```shell
find / -type f -user bandit7 -group bandit6 -size 33c
```

```shell
# hide all the permission denied errors
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### ANS

```shell
cat /var/lib/dpkg/info/bandit7.password
```

## CLAUDE

oh no I'm stuck again, I use `find / -type f -user bandit7 -group bandit6 -size 33c` and got a bunch of permission denied

---

Your command is right. The answer is probably already in that output, buried under all the "Permission denied" lines. `find` complains about every folder it isn't allowed into, and since you're searching the whole server, that's a lot of folders.

To hide the complaints, send the error messages to the void:

```
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

`2>` means "redirect the error stream", and `/dev/null` is Linux's black hole, where anything you send there just disappears. Normal output and errors travel on separate channels, so this removes only the noise.

---

is doing this common?

---

Very common. `2>/dev/null` is one of those idioms everyone ends up typing from muscle memory, especially after `find /`.

The only catch is that it hides _every_ error, not just the boring ones. So if something actually goes wrong, like a typo in a path, you won't see it. That's fine for a quick search, but in scripts people tend to be more careful. If you only want to hide the permission errors:

```
find / ... 2>&1 | grep -v "Permission denied"
```

That merges the two streams and filters out just those lines, so any other error still shows up.
