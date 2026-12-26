# Bandit Level 7 → Level 8

### Level Goal

The password for the next level is stored in the file data.txt next to the word millionth

### Commands you may need to solve this level

man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

## NOTE

### Find a file by name using command-line

https://askubuntu.com/questions/144698/find-a-file-by-name-using-command-line

### Find Lines Containing Specific Words in Linux

https://www.atlantic.net/dedicated-server-hosting/find-lines-containing-specific-words-in-linux/

## STEPS

```shell
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

```shell
find / -type f -name data.txt 2>/dev/null
```

```
/home/bandit10/data.txt
/home/bandit9/data.txt
/home/bandit11/data.txt
/home/bandit8/data.txt
/home/bandit12/data.txt
/home/bandit7/data.txt
```

### ANS

```shell
grep 'millionth' /home/bandit7/data.txt
```
