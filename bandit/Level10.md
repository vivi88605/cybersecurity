# Bandit Level 9 → Level 10

### Level Goal

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

### Commands you may need to solve this level

grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

## NOTES

> linux grep human readable

## STEPS

```shell
ssh bandit9@bandit.labs.overthewire.org -p 2220
```

```shell
find . -type f -name data.txt 2>/dev/null
```

```shell
# nevermind
cat /home/bandit9/data.txt
```

### ANS

```shell
strings /home/bandit9/data.txt | grep '=='
```

## CLAUDE

I'm stuck again here's what I've tried but what kind of condition is this ugh

````markdown
```
grep '=' /home/bandit7/data.txt
```

```
grep -P '^[[:ascii:]]*$' /home/bandit9/data.txt
```

```
LC_ALL=C sed -r ':a;N;s|^([\d0-\d127]+)\n([\d0-\d127]+)$|\1 / \2|;ta' /home/bandit7/data.txt
```
````

---

That condition is basically telling you the file is binary junk with a few readable bits buried in it. That's why plain grep acts strange on it: it either says "binary file matches" or prints garbage.

The level's suggested commands include one made for exactly this: `strings`. It pulls out the human-readable parts of a binary file and drops everything else. Then grep can do its job:

```
strings data.txt | grep '=='
```

Two `=` signs are enough to skip stray single ones. Also, your first command points at `/home/bandit7/` while you're on bandit9 now, so it was searching last level's file. No wonder nothing made sense.

The sed attempt is ambitious, though. You were trying to build `strings` by hand out of a regex.
