# Bandit Level 0

---

## Goal

We have to log in into the overthewire bandit ssh server.

They gave us the username and password which is `bandit0` for both.

And we have to find the password for the next level inside this level.

---

## First let us know what is SSH

- Secure shell protocal (SSH) is a protocol which is used to securely connect and communicate with remote systems.

  We can access systems somewhere far away in our systems, it's like actually using their system.

  SSH uses multiple encryption like passwords, public-private key pairs to secure the server and connection between systems.

---

## Before getting to it we will learn some basic Linux Command Line operations:

### 1. `ls`

`ls` --> ls command is used to list all the files in a directory (imagine directory as a folder).

We can view alll the existing files inside of it.

---

### 2. `ls -la`

`ls -la` --> this command looks same but with additional -la using this command we can even view hidden files in a directory.

And in linux hidden files start with a . (dot) in the front.

For example:

```text
.notebook.txt
```

---

### 3. `cat`

`cat` --> the cat command reads and displays the content of the file in the terminal which we want to open.

Example:

```bash
cat notebook.txt
```

it will open the .txt file and we can see what's there on it.

---

For now it's enough now we can move to the level

---

## Level Walkthrough

This level is simple we just have to SSH into the bandit server and find the password for level 0 - we have username and password as additional information.

### Syntax to connect to a remote server

```bash
ssh [username]@[hostname or IP address]
```

### Connecting to the Bandit server

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

- bandit0 is the username and we also have the hostname which is bandit.labs.overthewire.org and then the port 2220 we have to use -p to connect to a port

once we enter it asks for password for bandit 0 which we already know is bandit0



<img width="676" height="267" alt="kaiju0" src="https://github.com/user-attachments/assets/2a6e5099-2ee3-4e14-acc5-a824e0ce5cbc" />




You can see in the image that we use the command `ls -la` to view the files in this level and then we see readme with is a text file and we use `cat readme` command to open it and we get the password for next level whihc is this `{6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR }`.

