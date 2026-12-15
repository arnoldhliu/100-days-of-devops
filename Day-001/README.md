# Day 001 — Linux User Management: Login-Disabled Shell

**Level:** Beginner · **Topics:** Linux, SSH, users, shells, sudo  
**Status:** Notes and proposed solution documented; lab completion not yet verified.

[Home](../README.md) | [Day 002](../Day-002/README.md)

## Challenge

Create a user named `ravi` on App Server 3 (`stapp03`) with a login-disabled shell for a backup agent. Start from the jump host and use the existing administrator account listed in the lab's infrastructure details.

## 1. Servers, terminals and SSH

A **server** provides services to other computers: application servers run business logic, database servers store and serve data, web servers handle HTTP requests, and backup servers store copies of data. A **jump host** (bastion) is a controlled entry point to internal servers.

```mermaid
flowchart LR
    U[Engineer] --> J[Jump host]
    J --> A[App Server 1]
    J --> B[App Server 2]
    J -->|SSH| C[App Server 3: stapp03]
```

**SSH (Secure Shell)** provides encrypted remote access, usually over TCP port 22, using passwords or keys. Once connected, commands execute on the remote machine.

```bash
ssh john@database01    # Example remote login
exit                   # Return to the originating machine
```

In the prompt `thor@jump-host ~$ `, thor is the username, jump-host the hostname, ~ the home directory and $ typically a non-root prompt (# often indicates root). Prompts are customizable; verify rather than assume.

| Command | Purpose |
| --- | --- |
| `whoami` | Show effective username |
| `hostname` | Show current machine |
| `pwd` | Show working directory |
| `ls` | List files and directories |
| `clear` | Clear the terminal |
| `exit` | Leave the current session |

Passwords normally do not display characters while typing. Verify SSH host-key fingerprints against trusted information before accepting them; investigate unexpected changes. Never publish credentials.

## 2. Linux users, shells and permissions

Linux uses identities to control resource access.

| Account type | Purpose |
| --- | --- |
| Root (UID 0) | Superuser with administrative privileges |
| Regular user | Human account with assigned permissions |
| Service account | Identity for a program, e.g. postgres, nginx or a backup agent |

Each user has a UID (user ID), GID (primary group ID), home directory and login shell. **Least privilege** means giving each identity only the permissions it needs. A backup process can run under a service identity without a human logging in as that user.

A terminal is the interface for commands; a shell interprets commands and launches programs; the OS manages processes and resources.

```mermaid
flowchart LR
    U[User] --> T[Terminal] --> S[Shell] --> O[Commands and OS]
```

| Shell/program | Common path | Function |
| --- | --- | --- |
| Bash | `/bin/bash` | General command shell |
| sh | `/bin/sh` | Standard shell interface |
| Zsh / Fish | `/bin/zsh`, `/usr/bin/fish` | Alternative shells |
| nologin | `/sbin/nologin` or `/usr/sbin/nologin` | Refuses normal shell login |
| false | `/bin/false` | Exits unsuccessfully |

An **interactive shell** accepts human input. A technically non-interactive shell can still run scripts, e.g. `bash script.sh`. In this challenge, “non-interactive” means login-disabled: use nologin. The user can still own files and run authorized processes; nologin does not block every possible access path.

```bash
echo "$SHELL"       # Configured login shell, not necessarily current shell
command -v nologin  # Locate executable on PATH
```

**sudo** lets an authorized user execute a command with elevated privileges (normally root). Account creation modifies protected files, so administrative access is required.

## 3. Creating and inspecting users

Syntax: `sudo useradd [options] username`.

```bash
sudo useradd -s /bin/bash alice
```

Here useradd creates alice and -s sets her login shell.

| Flag | Purpose |
| --- | --- |
| `-s` | Set login shell |
| `-m` / `-M` | Create / do not create home directory |
| `-d` | Set home directory path |
| `-u` / `-g` | Set UID / primary group |
| `-r` | Create system account |
| `-c` | Set descriptive comment |

Defaults vary across distributions. A service account does not necessarily require -r. Use `useradd --help` or `man useradd` for documentation (q exits the manual).

### Account databases

- `/etc/passwd`: local user metadata, usually readable by regular users.
- `/etc/shadow`: password hashes and aging information, restricted to privileged users.

Example passwd record:

```text
alice:x:1002:1002::/home/alice:/bin/bash
```

The seven colon-separated fields are username, password placeholder (x), UID, GID, comment, home path and login shell. A home path does not prove the directory exists.

```bash
cat /etc/passwd             # Print local account records
id alice                    # UID, GID and groups
getent passwd alice         # Query configured account databases
grep '^alice:' /etc/passwd  # Find local record; ^ means start of line
```

Prefer account-management commands over editing system account files manually.

## 4. Solution and verification

**Step 1 — Connect.** Replace APP_SERVER_USER with the existing account in the KodeKloud infrastructure details.

```bash
ssh APP_SERVER_USER@stapp03
hostname
whoami
```

**Step 2 — Inspect.** Confirm the target hostname, that ravi does not already exist, and the actual nologin path.

```bash
getent passwd ravi
command -v nologin
# If not found on PATH, inspect common locations:
ls -l /sbin/nologin /usr/sbin/nologin
```

**Step 3 — Create.** Use the available executable path; run only one creation command.

```bash
sudo useradd -s /sbin/nologin ravi
# Alternatively, if the available path differs:
# sudo useradd -s /usr/sbin/nologin ravi
```

No password, custom UID, group or home directory policy is requested.

**Step 4 — Verify.**

```bash
id ravi
getent passwd ravi
```

Illustrative output (IDs and path may vary):

```text
ravi:x:1002:1002::/home/ravi:/sbin/nologin
```

Check the username and final field on stapp03. Optionally, an authorized administrator can try `sudo su - ravi` to confirm that the default login shell refuses access. This does not test every possible access path. Submit the lab for validation.

## 5. Troubleshooting

| Problem | What to check |
| --- | --- |
| Wrong server | Verify hostname before making changes |
| SSH fails | Verify lab credentials, hostname and network |
| Permission denied | Use authorized sudo access |
| User exists | Inspect the account; do not blindly delete it |
| Wrong shell | If authorized, use `sudo usermod -s /sbin/nologin ravi` with the correct path |
| nologin not found | Check both common paths and executable availability |

## 6. Real-world use and takeaways

PostgreSQL, Kafka, Airflow, Dagster and backup agents can use dedicated identities to access only approved files, logs and services. A service manager such as systemd can launch a process under an assigned identity without interactive login. Cloud workload identities and container users follow related least-privilege principles.

<details>
<summary>Quick knowledge check</summary>

- Where does the lab start? Jump host.
- How do you connect securely? SSH.
- Which option configures a login shell? useradd -s.
- Why use sudo? Administrative privileges are required.
- Where is the local account record? /etc/passwd.
- Does nologin prevent a service from running? Not when launched by an authorized mechanism.

</details>

**Remember:** verify the target, make the smallest necessary change, and verify the result.

Reference: `man ssh`, `man sudo`, `man useradd`, `man usermod`, `man 5 passwd`, `man getent`, `man id`, `man nologin`.
