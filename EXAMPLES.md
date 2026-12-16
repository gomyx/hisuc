# hisuc examples

Worked examples for hisuc: each one shows a small input with a unix wrap problem and the exact report it produces.

## Example 1

```
$ hisuc sample1.txt
hisuc: timestamp 1: fix (unix wrap)
```

Exit status: 1.

## Example 2

```
$ hisuc sample2.txt
hisuc: timestamp 2: warn (unix wrap)
```

Exit status: 1.

## Example 3

```
$ hisuc sample3.txt
hisuc: timestamp 3: ok (unix wrap)
```

Exit status: 0.

