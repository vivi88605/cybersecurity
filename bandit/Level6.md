# Bandit Level 5 → Level 6

### Level Goal

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

- human-readable
- 1033 bytes in size
- not executable

### Commands you may need to solve this level

ls , cd , cat , file , du , find

## STEPS

```shell
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

```shell
cd inhere
```

```shell
ls -la
```

```shell
cd maybehere07
```

### ANS

```shell
cat .file2
```

## CLAUDE

is there a faster solution for this? I just cd and ls -la through all the directories

---

Yes, and it's `find`, the last command on that level's list. The level says the file is somewhere under inhere, human-readable, 1033 bytes, and not executable, and `find` can filter on most of that in one go:

```
find inhere -type f -size 1033c ! -executable
```

- `-size 1033c`: the `c` means bytes. Without it, find counts in 512-byte blocks, which is a classic trap.
- `! -executable`: the `!` flips the test.
- "Human-readable" is the one part find can't really check. If more than one file turns up, run `file` on them and keep the one that says ASCII text.

Doing `cd` and `ls -la` by hand still counts, by the way. You found it with knee-scooting, and now you've got the bike.
