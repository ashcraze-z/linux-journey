# Bandit Level 1 -> 2

---

## Goal

The password for level 2 is stored in a file called `-` located in the home directory.

---

## Problem

We know that in order to view a file we have to use the `cat` command, but `cat -` won't work.

Before solving this problem let's understand cat command in detail.

---

## Understanding the `cat` Command

`cat` - full form is concatenate.

cat main fucntion is to raed input from somewhere and display it.

If we give it a file it reads it and displays its content, but let's say we don't give cat a file what happens?

you just type `cat` in the command line and instead of crashing it waits for input from us that's called the standard input (stdin).

so you can type Hello and it displays Hello.

Why?

Because cat receives what we type through standard input and displays it back to us.

We can press `ctrl + D` to finish the input.

---

## Why `cat -` Doesn't Work?

So `cat -` also does the same thing it asks for stdin instead of reading the filename.

---

## Solution

We use 2 symbols to solve this.

- `.` = Current directory.
- `/` = Path seperator

### Understanding `./`

`./` = Current directory + Path seperator

So `cat ./-` solves this problem.

Let's break it down.

we are telling cat to find `-` file in our current directory by seperating the path so it looks like this, example:

```text
/home/akash/bandit/-
```

`/home/akash/bandit` is the current directory and `-` is the filename.

Since the filename `-` has speacial fucntion, we have to use this.

---

## Step by step

### 1. List the files

```bash
$ ls
-
```

### 2. Read the file

```bash
$ cat ./-
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
```

<img width="425" height="221" alt="kaiju1" src="https://github.com/user-attachments/assets/7b521196-d407-48e6-8eb1-39978ee10f00" />

---

## Result

We got the password for the next bandit level --> `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`
