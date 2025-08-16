# 📁 Basic Linux Commands

This project demonstrates fundamental knowledge of working with **Linux files and directories** — mastering navigation, system exploration, and effective interaction with the Linux file system.

A **Linux command** is a program or utility executed from the **Command Line Interface (CLI)** — a text-based environment where users type instructions and press `Enter` to execute them.

---

## 🧠 Understanding the Linux Command Format

The general syntax for Linux commands is:

```bash
CommandName [option(s)] [parameter(s)]
```

**Example:**

```bash
mkdir photo
```

- `mkdir` – command to make a directory  
- `photo` – the name of the directory to be created

---

## 🔐 The `sudo` Command – Superuser Privileges

The `sudo` command stands for **"superuser do"**. It allows you to run programs or execute commands with the **privileges of the root user**, which is essential for system-level tasks.

---

## 🌐 Connecting to a Remote Linux Server

Before performing commands on a cloud-based Linux server, connect using SSH:

```bash
ssh -i key-pairName.pem ubuntu@public-ip-address
```

If you see an error that says *“Permission denied”*, it likely means the **private key file does not have the correct permissions**.

### 🔒 Fixing Key Pair Permissions

To fix it, run:

```bash
chmod 400 key-pairName.pem
```

> ✅ Ensure you're in the directory where the `.pem` file is stored, or use the full path.

![Private key access denied](privatekey-accessdenied.png)

Once successful, you'll see a confirmation that you're connected:

![Successful server connection](server-connected.png)

---

## 🛑 Attempting to Create a Directory Without `sudo`

Trying to create a folder in the root directory without `sudo`:

```bash
mkdir /root/mo_example
```

This results in an error:

```bash
mkdir: cannot create directory ‘/root/mo_example’: Permission denied
```

![Create Directory Denied](mkdir-denied.png)

This is because **regular users don't have write permissions** in `/root`.

---

## ✅ Using `sudo` to Create the Directory

Run the command with `sudo`:

```bash
sudo mkdir /root/example
```

Verify it exists:

```bash
sudo ls /root
```

Now the directory is created successfully:

![New Directory Created](new-directory.png)

---

## 📌 Essential Linux Commands

Here are some commonly used Linux commands:

| Command | Description |
|--------|-------------|
| `pwd` | Prints the current working directory |
| `/` | Root directory (like `C:` in Windows) |
| `/bin` | Contains essential user commands (binaries) |
| `cd` | Changes directory |
| `/root` | Home directory for the root user |

> The root user has full administrative privileges.

![Common Commands](some-commands.png)

---

### 📝 The `cat` Command

The `cat` command is one of the most frequently used Linux commands. It displays, combines, and writes file contents to the terminal.

**Example:**

```bash
sudo cat /etc/os-release
```

This displays your system’s release information.

![The cat command](cat-command)

---

## 🛠️ More Practice with Directories

### Creating a Directory in `/usr`

1. Enter the root shell:
   ```bash
   sudo -s
   ```

2. Navigate to `/usr`:
   ```bash
   cd /usr
   ```

3. Create a new directory called `photos`:
   ```bash
   mkdir photos
   ```

4. Verify the directory:
   ```bash
   ls
   ```

5. Navigate into `photos`:
   ```bash
   cd photos
   ```

6. Create three more directories inside `photos`:
   ```bash
   mkdir photo1
   mkdir photo2
   mkdir photo3
   ```

7. Confirm contents:
   ```bash
   ls
   ```

![More Directories Created](usr-photo-directories.png)

---

## ✅ Summary

In this project, you’ve learned to:

- Connect to a remote Linux server
- Fix key-pair permission issues
- Use basic Linux commands to create and navigate directories
- Understand file system permissions and the importance of `sudo`
- Practice real-world command-line interactions

This foundational knowledge is essential for system administration, DevOps, and any Linux-based development environment.

---