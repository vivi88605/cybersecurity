# Bandit Level 2 → Level 3

### Level Goal

The password for the next level is stored in a file called --spaces in this filename-- located in the home directory

### Commands you may need to solve this level

ls , cd , cat , file , du , find

## NOTE

### Spaces in Filename on Linux

https://commandlinux.com/how-to/spaces-in-filename/

## STEPS

```shell
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

### ANS

```shell
cat ./--spaces\ in\ this\ filename--
```
