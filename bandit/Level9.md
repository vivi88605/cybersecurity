# Bandit Level 8 → Level 9

### Level Goal

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

### Commands you may need to solve this level

grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

## NOTE

> linux find duplicate lines in file

### Find duplicate lines in a file and count how many time each line was duplicated?

https://stackoverflow.com/questions/6712437/find-duplicate-lines-in-a-file-and-count-how-many-time-each-line-was-duplicated

## STEPS

```shell
ssh bandit8@bandit.labs.overthewire.org -p 2220
```

```shell
find . -type f -name data.txt 2>/dev/null
```

```shell
# too many outputs
cat ./data.txt
```

### ANS

```shell
sort ./data.txt | uniq -c
```
