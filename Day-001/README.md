# Day 001 — Linux User Management: Login-Disabled Shell

**Challenge:** KodeKloud 100 Days of DevOps  
**Difficulty:** Beginner  
**Topics:** Linux fundamentals, SSH, jump hosts, service accounts, login shells, sudo, user management  
**Status:** Learning notes and proposed solution documented; execution and lab result not yet verified.

## Table of contents

- [Challenge objective](#challenge-objective)
- [Servers and jump hosts](#1-servers-and-jump-hosts)
- [Linux terminal fundamentals](#2-linux-terminal-fundamentals)
- [Secure Shell (SSH)](#3-secure-shell-ssh)
- [Linux users and service accounts](#4-linux-users-and-service-accounts)
- [Shells and interactive access](#5-shells-and-interactive-access)
- [Administrative privileges and sudo](#6-administrative-privileges-and-sudo)
- [Creating Linux users](#7-creating-linux-users)
- [Where Linux stores account information](#8-where-linux-stores-account-information)
- [Solution](#9-solution)
- [Verification](#10-verification)
- [Troubleshooting](#11-troubleshooting)
- [Real-world and data engineering applications](#12-real-world-and-data-engineering-applications)
- [Knowledge check and takeaways](#13-knowledge-check-and-takeaways)

## Challenge objective

A backup agent requires a dedicated Linux user that cannot open a normal interactive login shell. Create the user `ravi` on App Server 3 with a login-disabled shell.

| Requirement | Value |
| --- | --- |
| Target server | App Server 3 |
| Hostname | `stapp03` |
| User to create | `ravi` |
| Login shell | `nologin` (use the executable path on the target server) |
| Starting point | `thor@jump-host` |
| Remote access | SSH using the existing app server account |
| Privilege elevation | `sudo` |

The task does not specify a password, custom UID, home directory policy or system-account UID range. Do not add unrelated configuration.

## 1. Servers and jump hosts

A server is a computer or software system that provides functionality to other computers or applications. Servers often run continuously and are administered remotely.

| Server type | Responsibility |
| --- | --- |
| Application server | Runs application code and business logic |
| Database server | Stores and serves data |
| Backup server | Stores copies of important data |
| Web server | Serves web content or handles HTTP requests |
| Jump host | Provides a controlled entry point to other machines |

A **jump host**, sometimes called a jump server or bastion host, is an intermediate machine used to access servers on a network. Organizations can use jump hosts to limit direct access to internal systems.

```mermaid
flowchart TD
    U[Engineer] --> J[Jump host: thor@jump-host]
    J --> A[App Server 1]
    J --> B[App Server 2]
    J -->|SSH| C[App Server 3: stapp03]
    C --> D[Create ravi account]
```

The initial KodeKloud terminal is already connected to the jump host. Creating the user there would not satisfy the challenge: each server generally has its own local account database.

## 2. Linux terminal fundamentals

An example terminal prompt is:

```text
thor@jump-host ~$ 
```

| Component | Meaning |
| --- | --- |
| `thor` | Currently logged-in user |
| `@` | Separator |
| `jump-host` | Current machine's hostname |
| `~` | Typically represents the current user's home directory |
| `$` | Typically a regular-user prompt (`#` often indicates root) |

Prompts are customizable, so verify the actual identity and hostname with commands rather than relying solely on the prompt.

| Command | Purpose |
| --- | --- |
| `whoami` | Print the effective username |
| `hostname` | Print the system hostname |
| `pwd` | Print the working directory |
| `ls` | List directory contents |
| `clear` | Clear the terminal screen |
| `exit` | End the current shell or SSH session |

## 3. Secure Shell (SSH)

SSH stands for **Secure Shell**. It provides encrypted remote access to a computer. The SSH client connects to an SSH server, usually on TCP port 22, and authenticates using a supported method such as a password or SSH key.

General syntax:

```bash
ssh username@hostname
```

Example (not the challenge server):

```bash
ssh john@database01
```

Here, `john` is an existing account on `database01`. After a successful login, commands execute on the remote machine.

On first connection, SSH may ask whether to trust the server's host key. Verify its fingerprint against trusted infrastructure information when available before accepting it. In a real production environment, never blindly accept an unexpected or changed host key.

When entering a password, the terminal generally displays no characters, not even asterisks. This is expected. Never commit passwords or SSH private keys to GitHub.

Run `exit` to return to the originating machine.

## 4. Linux users and service accounts

Linux is a multi-user operating system. User identities allow the operating system to control which files and resources processes can access.

| User type | Description | Examples |
| --- | --- | --- |
| Root | Superuser; normally UID 0 | `root` |
| Regular user | Account generally intended for a person | `john`, `thor` |
| Service account | Identity intended for a program or automated task | `nginx`, `postgres`, `backup_agent` |

A user has a username, numerical user ID (UID), primary group ID (GID), home directory field and configured login shell. Linux permissions use these identities to control resource access.

A backup process may need access to specific files and backup destinations, but a human does not necessarily need to log in as the backup account. A service can be launched under that identity by a service manager or an authorized administrator without an interactive login.

**Principle of least privilege:** grant only the access needed for the task. Disabling normal shell login is one measure, not a substitute for restricting file permissions, group memberships or other authentication and service access paths.

## 5. Shells and interactive access

A terminal is an interface used to enter commands and display results. A shell is a program that interprets those commands and launches programs. The operating system manages processes and resources.

```mermaid
flowchart TD
    U[User] --> T[Terminal]
    T --> S[Shell such as Bash]
    S --> O[Commands and operating system]
```

| Program | Common path | Purpose |
| --- | --- | --- |
| Bash | `/bin/bash` | General-purpose command shell |
| sh | `/bin/sh` | Standard shell interface |
| Zsh | `/bin/zsh` or `/usr/bin/zsh` | General-purpose shell |
| Fish | `/usr/bin/fish` | Interactive-oriented shell |
| nologin | `/sbin/nologin` or `/usr/sbin/nologin` | Refuses normal shell login |
| false | `/bin/false` | Exits with a failure status |

Paths and installed programs vary by Linux distribution.

An **interactive shell** accepts commands from a person, displays results, and waits for further input. A **non-interactive shell** in the technical sense can still execute commands or scripts without human interaction, for example `bash script.sh`. In this challenge, the term means a **login-disabled account**, commonly implemented using `nologin`. It normally prints a message such as `This account is currently not available.` and exits unsuccessfully.

The account can still own files and run processes when launched through authorized mechanisms. Setting `nologin` does not automatically disable every possible service or authentication path.

Useful checks:

```bash
echo "$SHELL"       # Usually the configured login shell of the current user
command -v nologin  # Locate nologin in the current PATH
```

`$SHELL` does not necessarily identify the currently running shell. `command -v` may find nothing if the administrative binary directory is not on PATH; check `/sbin/nologin` and `/usr/sbin/nologin` in that case.

## 6. Administrative privileges and sudo

Creating accounts modifies protected system databases. A regular user usually cannot do this directly. The root account has administrative privileges.

`sudo` lets an authorized user run a command with elevated privileges, normally as root. It may require the invoking user's password.

Example:

```bash
sudo useradd alice
```

Use `sudo` only where needed and confirm the target machine before making privileged changes. Successful commands may produce no output.

## 7. Creating Linux users

`useradd` creates a user account. The general syntax is:

```bash
useradd [options] username
```

| Option | Purpose |
| --- | --- |
| `-s` | Set the login shell |
| `-m` | Create a home directory |
| `-M` | Do not create a home directory |
| `-d` | Set a custom home directory path |
| `-u` | Specify a UID |
| `-g` | Specify an existing primary group |
| `-r` | Create a system account (typically using the system UID range) |
| `-c` | Add descriptive account information |

Example: create an account named `alice` with Bash as its login shell.

```bash
sudo useradd -s /bin/bash alice
```

| Token | Meaning |
| --- | --- |
| `sudo` | Run with administrative privileges |
| `useradd` | Create a Linux user |
| `-s` | Set the login shell |
| `/bin/bash` | Path of the desired shell |
| `alice` | New account name |

Home directory creation and UID assignment can depend on distribution defaults. A service account is not required to use `-r` unless the task or organizational policy specifies a system account UID range.

Discover options using the built-in documentation:

```bash
useradd --help
man useradd
```

Press `q` to leave the manual pager. The `man` command may not be installed in minimal containers.

## 8. Where Linux stores account information

The local account database is `/etc/passwd`. It stores account metadata, not normally the password hashes themselves. Local password hashes are commonly stored in the restricted `/etc/shadow` file.

```bash
cat /etc/passwd
```

Example record:

```text
alice:x:1002:1002::/home/alice:/bin/bash
```

| Field | Example | Meaning |
| --- | --- | --- |
| Username | `alice` | Login name |
| Password placeholder | `x` | Password data stored separately |
| UID | `1002` | Numerical user ID |
| GID | `1002` | Primary group ID |
| Comment (GECOS) | empty | Account description |
| Home directory | `/home/alice` | Configured home path, not proof that it exists |
| Login shell | `/bin/bash` | Program used for normal shell login |

`cat` prints file contents. `grep` searches for matching text. `getent` queries configured system databases, including accounts from sources other than local files when applicable.

```bash
id alice                     # UID, GID and groups
getent passwd alice          # Account record from configured name services
grep '^alice:' /etc/passwd    # Local record only; ^ matches start of line
```

Prefer account-management commands to manually editing protected system databases.

## 9. Solution

The following is a proposed implementation based on the lab requirements. The actual app server login name, shell path and command output have not been provided or independently verified.

### Step 1 — Find the existing administrator account

In the KodeKloud lab, open **Details of all Users and Servers**. Locate App Server 3 (`stapp03`) and its existing username and password. The existing SSH login account is not the new `ravi` account.

### Step 2 — Connect to App Server 3

From the jump host, replace `APP_SERVER_USER` with the username shown in the lab:

```bash
ssh APP_SERVER_USER@stapp03
```

Authenticate using the credentials supplied by the lab. Confirm the remote machine:

```bash
whoami
hostname
```

The short hostname should be `stapp03` (a fully qualified hostname may also appear). If the target is incorrect, do not create the user.

### Step 3 — Inspect the login-disabled shell and account

```bash
command -v nologin
getent passwd ravi
```

If the account query returns an entry, inspect it before changing anything. If `nologin` is not found on PATH, check the common locations:

```bash
ls -l /sbin/nologin /usr/sbin/nologin
```

### Step 4 — Create the account

If the executable is `/sbin/nologin` and the account does not exist:

```bash
sudo useradd -s /sbin/nologin ravi
```

If the target system instead provides `/usr/sbin/nologin`, use that path:

```bash
sudo useradd -s /usr/sbin/nologin ravi
```

Run **only one** of these creation commands, using the available path on the target machine.

The `-s` option sets the login shell to a program that refuses normal interactive login. No password needs to be assigned for the stated task.

## 10. Verification

Check both the identity and its configured login shell on `stapp03`:

```bash
hostname
id ravi
getent passwd ravi
```

An illustrative account entry (not captured lab output) is:

```text
ravi:x:1002:1002::/home/ravi:/sbin/nologin
```

The UID, GID, home field and exact `nologin` path may differ. The important checks are that `ravi` exists on the correct server and the final field contains the available `nologin` path.

To inspect the local account record specifically:

```bash
grep '^ravi:' /etc/passwd
```

Optionally, an administrator authorized to switch identities can test the default login shell locally:

```bash
sudo su - ravi
```

Expected behavior: normal shell login is refused, often with `This account is currently not available.` A missing home directory warning may also appear depending on account defaults. This test is not necessary if the account record already confirms the required configuration, and it does not prove that all forms of remote access are disabled.

Finally, submit the task in KodeKloud to confirm its own validation. The actual lab result has not yet been supplied.

## 11. Troubleshooting

| Symptom | Possible reason | Action |
| --- | --- | --- |
| SSH reports permission denied | Wrong username, password or access policy | Check the existing App Server 3 credentials in the lab |
| SSH cannot resolve hostname | Typo or wrong network context | Confirm `stapp03` and that you are on the jump host |
| `useradd` reports permission denied | Missing administrative privileges | Use authorized `sudo` access |
| `useradd` says user already exists | The account was already created | Inspect `getent passwd ravi`; do not recreate or delete it blindly |
| Login shell is `/bin/bash` | `-s` was omitted or set incorrectly | Inspect the record and correct the shell if authorized |
| `nologin` is not found | Different path or missing executable | Check common locations and executable availability |
| Lab validation fails | Wrong server, username or shell | Verify each requirement before retrying |

If the user already exists with the wrong shell and the lab authorizes updating it, use `usermod` with the correct path. Example:

```bash
sudo usermod -s /sbin/nologin ravi
getent passwd ravi
```

`usermod` changes an existing account; `useradd` creates a new one. Avoid modifying pre-existing accounts in production without checking ownership and change authorization.

## 12. Real-world and data engineering applications

Dedicated service identities help isolate workloads. Examples include:

| Service | Potential use of a dedicated identity |
| --- | --- |
| PostgreSQL | Own database files and run the database process |
| Kafka | Run broker processes and access their logs and data |
| Airflow or Dagster | Run orchestration services and access relevant configuration |
| Backup agent | Read approved data and write to a backup location |

In cloud or container environments, similar principles apply to workload identities, container users and IAM service accounts, although these mechanisms are not identical to local Linux accounts.

A Linux service manager such as systemd can start a service under a specified user without an interactive login. In a real deployment, configure resource permissions and secrets separately rather than assuming a login-disabled shell provides complete isolation.

## 13. Knowledge check and takeaways

| Question | Answer |
| --- | --- |
| Where does the lab terminal start? | Jump host |
| What protocol supports encrypted remote shell access? | SSH |
| Why disable shell login for a service account? | Reduce unnecessary interactive access |
| Which `useradd` option sets a login shell? | `-s` |
| Why use `sudo` to create an account? | Account management requires elevated privileges |
| Where are local user account records stored? | `/etc/passwd` |

The main lesson is that DevOps is not just executing commands: it is understanding the target system, controlling access, applying the smallest necessary change, and verifying its result.

### Further learning

On a Linux system, consult `man ssh`, `man sudo`, `man useradd`, `man usermod`, `man passwd`, `man getent`, `man id` and `man nologin` for the distribution-specific behavior of these commands and files.
