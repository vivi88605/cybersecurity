# Bandit Level 1 → Level 2

### Level Goal

The password for the next level is stored in a file called - located in the home directory

### Commands you may need to solve this level

ls , cd , cat , file , du , find

## NOTE

### How can I open a file whose name starts with "-"?

https://serverfault.com/questions/124659/how-can-i-open-a-file-whose-name-starts-with

## STEPS

```shell
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

### ANS

```shell
cat ./-
```
