# Linux Essential Commands

This document contains essential Linux commands, their purpose, and practical examples.

## 1. Navigation

### `pwd`
**Purpose:** Displays the current working directory.

Example:
```bash
pwd
```

### `ls`
**Purpose:** Lists files and directories.

Example:
```bash
ls
```

Useful options:
```bash
ls -l
ls -la
```

### `cd`
**Purpose:** Changes the current directory.

Examples:
```bash
cd /home
cd ..
cd ~
```

## 2. File and Directory Management

### `mkdir`
**Purpose:** Creates a new directory.

Example:
```bash
mkdir test_folder
```

### `touch`
**Purpose:** Creates an empty file.

Example:
```bash
touch notes.txt
```

### `cp`
**Purpose:** Copies files or directories.

Example:
```bash
cp notes.txt backup.txt
```

### `mv`
**Purpose:** Moves or renames files.

Example:
```bash
mv notes.txt new_notes.txt
```

### `rm`
**Purpose:** Removes files.

Example:
```bash
rm new_notes.txt
```

**Warning:** Always check the target before using `rm`. Deleted files may not be recoverable.

## 3. Reading Files

### `cat`
**Purpose:** Displays file contents.

Example:
```bash
cat notes.txt
```

### `less`
**Purpose:** Reads long files page by page.

Example:
```bash
less /etc/passwd
```

## 4. System Information

### `whoami`
**Purpose:** Displays the current username.

Example:
```bash
whoami
```

### `uname`
**Purpose:** Displays system information.

Example:
```bash
uname -a
```

### `df`
**Purpose:** Shows disk space usage.

Example:
```bash
df -h
```

## 5. Help

### `man`
**Purpose:** Opens the manual for a command.

Example:
```bash
man ls
```

### `--help`
**Purpose:** Displays command usage information.

Example:
```bash
ls --help
```

---

## Practical Learning Notes

Commands in this document will be tested in my Kali Linux environment.

I will add explanations, screenshots where appropriate, and practical examples as I progress.

*Portfolio section: Linux Fundamentals.*
