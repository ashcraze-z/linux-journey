# Bandit Level 2 -> 3

---

## Goal

The password for level 3 is inside a file named `--spaces in this filename--` which is located in home directory `~/`

---

## Problem 1: Spaces in the Filename

If you notice, we have spaces in the filename.

The shell treats these spaces as seperators between different arguments.

**Exmaple:**

```bash
cat --spaces in this filename--
```

The shell interprets this as:

- `--spaces` --> First argument
- `in` --> Second argument
- `this` --> Third argument
- `filename--` --> Fourth argument

But we want the entire thing to be ONE filename.

---

## Problem 2: Filename Starting with `--`

command like `cat` can interpret arguments beginning with `--` as command-line option rather than filename.

<img width="512" height="235" alt="kaiju2" src="https://github.com/user-attachments/assets/5d783a11-3bea-49fb-b79b-0c7f4df3336c" />

---

## Solution

There are 2 solution for this problem

### Solution 1: Using quotation marks and `./`

```bash
cat "./--spaces in this filename--"
```

we use `""` so linux takes it as a single file and since we got the `--` problem we will use the same solution as level-01.

We use `./` infront of the file.

Combining this we get `"./--spaces in this filename--"`

<img width="512" height="235" alt="kaiju2" src="https://github.com/user-attachments/assets/049f2806-750d-48e1-9192-30a7cc2f583a" />

---

### Solution 2: Using backslah and `./`

```bash
cat ./--spaces\ in\ this\ filename--
```

by using backslash `\` we are negating the spaces in the filename by also combining the `./`

<img width="500" height="100" alt="kaiju4" src="https://github.com/user-attachments/assets/86cba36f-a641-4155-a670-4d92fb1b9ab7" />

---

### Solution 3:

```bash
cat -- "--spaces in this filename--"
```

`--` tells cat command that don't interpret the following as option, treat it as filename.

And the quotation makes sure it treats the entire thing as a single filename.

---

## Result

we got the password for level 3 which is `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

