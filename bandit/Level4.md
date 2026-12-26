# Bandit Level 3 → Level 4

### Level Goal

The password for the next level is stored in a hidden file in the inhere directory.

### Commands you may need to solve this level

ls , cd , cat , file , du , find

## STEPS

```shell
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

```shell
cd  inhere
```

```shell
ls -la
```

### ANS

```shell
cat ...Hiding-From-You
```
