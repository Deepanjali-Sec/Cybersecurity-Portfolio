# Linux File Permissions

## 1. Introduction

Linux file permissions control who can read, write, and execute files and directories.

## 2. Types of Permissions

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | View file contents |
| Write | `w` | Modify file contents |
| Execute | `x` | Execute a file |

## 3. Permission Categories

- `u` – User/Owner
- `g` – Group
- `o` – Others

## 4. chmod Command

`chmod` stands for Change Mode. It is used to modify file permissions.

### Numeric Method

- `644` – Owner: Read + Write; Group and Others: Read only.
- `755` – Owner: Read + Write + Execute; Group and Others: Read + Execute.

### Symbolic Method

| Command | Purpose |
|---|---|
| `chmod u+x notes.txt` | Add execute permission to owner |
| `chmod g-w notes.txt` | Remove write permission from group |
| `chmod g+w notes.txt` | Add write permission to group |

## 5. Practical Commands

```bash
mkdir -p ~/portfolio-lab/permissions
cd ~/portfolio-lab/permissions
touch notes.txt
ls -l notes.txt
chmod 644 notes.txt
chmod u+x notes.txt
chmod g-w notes.txt
chmod g+w notes.txt
stat -c "%a %n" notes.txt
