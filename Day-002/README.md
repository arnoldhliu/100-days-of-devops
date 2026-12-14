# Day 002 — Linux User Management: Temporary User Accounts

**Challenge:** KodeKloud 100 Days of DevOps  
**Difficulty:** Beginner  
**Topics:** Linux user management, SSH, identity and access management (IAM), account expiration, password aging, Unix Epoch  
**Status:** Learning notes and proposed solution documented; lab execution not yet verified.

[Back to the main README](../README.md) | [Day 001 — Login-disabled shell](../Day-001/README.md)

## Table of contents

- [Challenge objective](#challenge-objective)
- [1. Why temporary accounts exist](#1-why-temporary-accounts-exist)
- [2. Security and IAM fundamentals](#2-security-and-iam-fundamentals)
- [3. Connecting to a remote server](#3-connecting-to-a-remote-server)
- [4. Creating users with an expiration date](#4-creating-users-with-an-expiration-date)
- [5. Modifying existing users](#5-modifying-existing-users)
- [6. Where Linux stores expiration information](#6-where-linux-stores-expiration-information)
- [7. Unix Epoch and dates](#7-unix-epoch-and-dates)
- [8. Verifying and managing expiration with chage](#8-verifying-and-managing-expiration-with-chage)
- [9. Account expiration vs password expiration](#9-account-expiration-vs-password-expiration)
- [10. Challenge solution](#10-challenge-solution)
- [11. Common mistakes and troubleshooting](#11-common-mistakes-and-troubleshooting)
- [12. Practice exercises and knowledge check](#12-practice-exercises-and-knowledge-check)
- [13. Real-world applications](#13-real-world-applications)
- [14. Cumulative command reference](#14-cumulative-command-reference)
- [15. Key takeaways](#15-key-takeaways)

## Challenge objective

A developer temporarily assigned to the Nautilus project needs a Linux account with an explicit expiration date. The task is to create the account on the specified server and configure time-bound access.

| Requirement | Value |
| --- | --- |
| Username | `john` (lowercase) |
| Target | App Server 3 |
| Hostname | `stapp03` |
| Datacenter | Stratos |
| Account expiration | `2026-12-07` |
| Date format | YYYY-MM-DD |

The lab's infrastructure details are available through the **Details of all Users and Servers** button. Credentials are deliberately excluded from these public notes.

> Date caveat: The specified expiration date, December 7, 2026, was already in the past when these notes were written on December 13, 2026. The lab clock may differ. Check the target server's date and use the exact requested date for the challenge. In a real production assignment, confirm an unexpectedly past expiration date with the requester before provisioning access.

## 1. Why temporary accounts exist

A server may have many users, but not everyone needs permanent access. Full-time engineers, interns, external contractors and auditors can have different access lifetimes.

If administrators must manually revoke every temporary account, accounts can be forgotten and remain usable after an assignment ends. Linux provides an account expiration setting so authentication systems that enforce it can deny normal new logins after the configured cutoff.

```mermaid
flowchart LR
    A["Account created"] --> B["Access permitted if authenticated and authorized"]
    B --> C["Account expiration date reached"]
    C --> D["Normal new logins denied"]
    D --> E["Account record and files remain"]
```

An expired account is not automatically deleted. Its home directory, files, ownership and user ID remain. Existing sessions or running processes are not necessarily terminated by expiration. Production offboarding may need additional actions.

## 2. Security and IAM fundamentals

Identity and Access Management (IAM) is the discipline of controlling identities and access to systems.

| Concept | Meaning |
| --- | --- |
| Authentication | Verify the identity of a user or application |
| Authorization | Determine which resources or actions that identity may access |
| Provisioning | Create accounts and grant necessary access |
| Deprovisioning | Remove or revoke access when it is no longer needed |
| Time-bound access | Restrict access to a defined period |
| Least privilege | Grant only the access necessary for the task |

### Day 1 vs Day 2

| | Day 1 | Day 2 |
| --- | --- | --- |
| Mechanism | Login-disabled shell | Account expiration |
| Restriction | How an account can interact with the system | How long normal new access remains possible |
| Typical use | Backup agent or service account | Temporary developer or contractor |
| useradd option | `-s` | `-e` |

The two restrictions are independent and can be combined when appropriate. A login-disabled shell is not the same as an expired account.

## 3. Connecting to a remote server

A jump host is an intermediate machine that provides a controlled entry point to internal servers. SSH (Secure Shell) allows encrypted remote access.

```mermaid
flowchart TD
    A["KodeKloud terminal"] --> B["Jump host"]
    B --> C["App Server 1"]
    B --> D["App Server 2"]
    B --> E["App Server 3 — target"]
    style E stroke:#2da44e,stroke-width:3px
```

Generic SSH syntax:

```bash
ssh username@hostname
```

Use an existing authorized administrator's credentials, not the username you are about to create.

After connecting, always verify the server and your identity:

```bash
hostname
whoami
date
```

- `hostname`: shows the current machine's hostname.
- `whoami`: displays your effective username.
- `date`: displays the server's current date, time and timezone.
- `date -u`: displays the date and time in UTC.

The `sudo` command allows an authorized user to execute commands with elevated privileges, normally as root. It does not change which server you are connected to.

## 4. Creating users with an expiration date

From Day 1, the general syntax of the Linux account creation command is:

```bash
sudo useradd [options] username
```

The new flag for Day 2 is lowercase `-e` (long form: `--expiredate`). Supply the date in YYYY-MM-DD format.

### Independent example

Create a contractor account called david that expires on March 15, 2027:

```bash
sudo useradd -e 2027-03-15 david
```

| Component | Purpose |
| --- | --- |
| `sudo` | Execute with administrative privileges |
| `useradd` | Create a local Linux account |
| `-e` | Configure the account expiration date |
| `2027-03-15` | Date at which the account expires |
| `david` | Username |

### Combining command-line options

```bash
sudo useradd -m -s /bin/bash -e 2027-03-15 david
```

This is an alternative example, not a second command to run after creating the same account.

| Flag | Meaning |
| --- | --- |
| `-m` | Explicitly create the home directory |
| `-M` | Do not create a home directory |
| `-s` | Configure the login shell |
| `-e` | Configure account expiration |
| `-u` | Specify a user ID |
| `-g` | Specify a primary group |
| `-c` | Add a descriptive account comment |

Defaults for the login shell and home directory vary by distribution and configuration. The task does not require a specific shell, home directory, password or group; avoid unnecessary changes.

Creating a local account does not automatically grant working SSH access. Authentication credentials and any required access policy must be configured separately when authorized.

## 5. Modifying existing users

| Command | Purpose |
| --- | --- |
| `useradd` | Create a new user |
| `usermod` | Modify an existing user |
| `userdel` | Delete an existing user |

If david already exists and the assignment is extended to April 30, 2027:

```bash
sudo usermod -e 2027-04-30 david
```

Another independent example changes an existing user's login shell:

```bash
sudo usermod -s /bin/bash david
```

There is usually no reason to delete and recreate an account simply to correct an attribute. Deleting a user can have consequences for files, ownership, scheduled jobs and services.

## 6. Where Linux stores expiration information

For traditional local Linux accounts, two files hold complementary account information.

| File | Contents | Access |
| --- | --- | --- |
| `/etc/passwd` | Username, UID, GID, comment, home directory, login shell | Usually readable by ordinary users |
| `/etc/shadow` | Password hash or lock marker, password aging, account expiration | Restricted to privileged users |

```mermaid
flowchart TD
    U["Local Linux user"] --> P["/etc/passwd: identity and shell"]
    U --> S["/etc/shadow: authentication and aging data"]
    S --> E["Account expiration — field 8"]
```

Illustrative passwd record:

```text
david:x:1002:1002::/home/david:/bin/bash
```

Illustrative shadow record (fabricated example, no actual password hash):

```text
david:!:20800:0:99999:7::20892:
```

| Position | Field | Example |
| --- | --- | --- |
| 1 | Username | david |
| 2 | Password hash or lock marker | ! |
| 3 | Last password change (days since Epoch) | 20800 |
| 4 | Minimum password age (days) | 0 |
| 5 | Maximum password age (days) | 99999 |
| 6 | Password expiry warning (days) | 7 |
| 7 | Inactivity after password expiry (days) | Empty |
| 8 | Account expiration (days since Epoch) | 20892 |
| 9 | Reserved | Empty |

The exclamation mark is an illustrative password lock marker, not a password. Password locking is distinct from account expiration. A locked password does not necessarily prevent other authentication methods.

Prefer administration tools such as useradd, usermod and chage over manually editing these files. Never publish real shadow records, passwords or private keys.

## 7. Unix Epoch and dates

The Unix Epoch is January 1, 1970, at 00:00:00 UTC. Unix timestamps often represent seconds since that starting point. The shadow account expiration field instead represents **days** since the Epoch.

For March 15, 2027:

```text
2027-03-15 00:00 UTC → 20892 days since 1970-01-01
```

On a GNU/Linux system, the following illustrates the conversion (GNU date syntax):

```bash
echo $(( $(date -u -d '2027-03-15' +%s) / 86400 ))
```

- `-u`: use UTC.
- `-d`: interpret a supplied date.
- `+%s`: return seconds since the Epoch.
- `$(( ... ))`: shell arithmetic.
- 86,400: seconds in a day.

No manual calculation is needed for the challenge: useradd converts the date automatically.

This is also relevant in data engineering, where timestamps may be stored as seconds, milliseconds, microseconds or days from an epoch. Always confirm the unit and timezone.

## 8. Verifying and managing expiration with chage

The `chage` command displays and changes local password aging and account expiration settings.

List the settings for david using lowercase L:

```bash
sudo chage -l david
```

Illustrative output (other fields depend on the system):

```text
Last password change                                    : Dec 13, 2026
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : Mar 15, 2027
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7
```

The important line is **Account expires**.

Set the expiration for an existing user using uppercase E:

```bash
sudo chage -E 2027-03-15 david
```

| Command | Flag | Purpose |
| --- | --- | --- |
| useradd | -e | Set expiration at creation |
| usermod | -e | Change an existing account's expiration |
| chage | -E | Set account expiration |
| chage | -l | List account and password aging settings |
| chage | -M | Set maximum password age |
| chage | -m | Set minimum password age |
| chage | -W | Set password expiration warning period |
| chage | -I | Set inactivity period after password expiration |

Linux options are case-sensitive. The lowercase l in chage -l is not the digit 1.

To confirm that an account exists, use:

```bash
id david
getent passwd david
```

These display identity and passwd information, but do not show the account expiration date. Use chage -l for that.

## 9. Account expiration vs password expiration

| Property | Password expiration | Account expiration |
| --- | --- | --- |
| Controls | Age of a password | Lifetime of an account's normal login access |
| Example | Change passwords every 90 days | Contractor assignment ends March 15 |
| Typical setting | chage -M | chage -E or usermod -e |
| Can changing the password remove the restriction? | A valid password change can reset password age | No |
| Deletes user files? | No | No |

The challenge asks for **account expiration**, not password expiration. Do not use passwd -e (which expires the password and normally requires a password change) or chage -M as substitutes.

## 10. Challenge solution

The following is the proposed solution, not a record of observed lab execution. Outputs are illustrative.

### Step 1 — Connect to App Server 3

From the jump host, use the existing App Server 3 administrator username from the lab infrastructure details. Replace the placeholder before running the command:

```bash
ssh <administrator_username>@stapp03
```

Enter the supplied lab password when prompted. Password characters are normally not displayed. Do not record the password in GitHub.

### Step 2 — Verify the server and check the date

```bash
hostname
whoami
date
```

Confirm that the hostname corresponds to App Server 3. Remember the challenge date may already be in the past relative to the server clock.

### Step 3 — Check whether john exists

```bash
getent passwd john
```

If no record is returned and the local account does not already exist, proceed with account creation. If an account already exists, investigate rather than blindly creating or deleting it.

### Step 4 — Create the temporary account

```bash
sudo useradd -e 2026-12-07 john
```

This sets the exact requested account expiration date while using the lowercase username john. No password, group, shell or additional access changes are requested.

### Step 5 — Verify the result

```bash
id john
getent passwd john
sudo chage -l john
```

Expected relevant line (format may vary with locale):

```text
Account expires                                         : Dec 07, 2026
```

Confirm the account exists and the expiration is December 7, 2026. If the server date is later, normal new logins should already be denied by expiration-aware authentication.

### Alternative — Set expiration for an existing authorized account

If john already exists and the lab or requester authorizes updating that specific account, use either of the following:

```bash
sudo usermod -e 2026-12-07 john
# OR:
sudo chage -E 2026-12-07 john
```

Verify again with sudo chage -l john. Do not run both alternatives unnecessarily.

### Completion checklist

- [ ] Identify App Server 3 credentials from the lab.
- [ ] Connect and verify the target hostname.
- [ ] Check the server date and whether john already exists.
- [ ] Create or appropriately update the account.
- [ ] Verify identity and account expiry.
- [ ] Submit the task in KodeKloud and confirm the result.

## 11. Common mistakes and troubleshooting

| Issue | Likely cause / action |
| --- | --- |
| User created on jump host | Check hostname before making changes; connect to App Server 3 |
| Permission denied | Use an authorized administrator and sudo |
| User already exists | Inspect the existing account; use usermod or chage if appropriate |
| Invalid date | Use YYYY-MM-DD and verify the actual calendar date |
| Wrong expiry date | Compare chage -l output against the exact challenge requirement |
| Username has uppercase letters | Use the required lowercase john |
| Used password expiry instead | Set account expiration with useradd -e, usermod -e or chage -E |
| Cannot log in after creation | Check whether the account is already expired; account creation alone does not set credentials or SSH policy |
| chage -1 fails | Use lowercase letter l, not digit 1 |
| User still owns files after expiry | Expected; account expiration is not deletion |
| Existing session remains active | Expiration does not necessarily terminate sessions; follow approved offboarding procedures |

## 12. Practice exercises and knowledge check

Try to solve these separately from the challenge. These are study exercises; only create test accounts on a system where you are authorized to do so.

1. Create a user named alice whose account expires on June 1, 2027.
2. Modify alice's expiration to July 1, 2027.
3. Display alice's password and account aging settings.
4. Construct a command for a new user named bob with a home directory, Bash shell and the same July expiry date.

<details>
<summary>Practice answers</summary>

```bash
sudo useradd -e 2027-06-01 alice
sudo usermod -e 2027-07-01 alice
sudo chage -l alice
sudo useradd -m -s /bin/bash -e 2027-07-01 bob
```

</details>

### Knowledge check

1. Why do organizations create temporary accounts?
2. Which useradd flag sets the account expiration date?
3. Which file stores local account expiration information?
4. Which command modifies an existing user?
5. Which command lists account expiration information?
6. What happens to a user's files after account expiration?
7. Which date format should be used in the challenge?
8. Can changing a password automatically remove account expiration?

<details>
<summary>Answers</summary>

1. To restrict access to an authorized period.
2. Lowercase -e.
3. /etc/shadow, field 8.
4. usermod.
5. sudo chage -l username.
6. They remain on the system.
7. YYYY-MM-DD.
8. No; these are separate settings.

</details>

## 13. Real-world applications

Consider a consultant working on a three-month SQL Server to Snowflake migration. They may need limited access to ingestion servers, migration scripts, pipeline logs or processing services. Time-bound accounts help remove unnecessary access after the engagement.

The same principle applies to temporary cloud credentials (such as AWS STS/IAM), Azure Privileged Identity Management, and time-bound database or production access grants. These systems have different enforcement mechanisms, but all aim to limit the duration and scope of access.

In production, an account expiry is only one part of offboarding. Review active sessions, SSH keys, external identity-provider permissions, application tokens, scheduled jobs, service dependencies and audit records as applicable.

## 14. Cumulative command reference

| Command | Purpose | Introduced |
| --- | --- | --- |
| ssh | Connect securely to another server | Day 1 |
| exit | Leave a shell or SSH session | Day 1 |
| whoami | Show effective username | Day 1 |
| hostname | Show machine hostname | Day 1 |
| pwd | Print current working directory | Day 1 |
| ls | List directory contents | Day 1 |
| clear | Clear terminal display | Day 1 |
| sudo | Execute authorized commands with elevated privileges | Day 1 |
| cat | Display file contents | Day 1 |
| grep | Find matching text | Day 1 |
| man | Read command manuals | Day 1 |
| useradd | Create Linux users | Day 1 |
| id | Display user and group identity | Day 1 |
| getent | Query configured system databases | Day 1 |
| usermod | Modify existing users | Day 2 |
| userdel | Delete users | Day 2 |
| chage | Manage password aging and account expiration | Day 2 |
| date | Display or format system date and time | Day 2 |

## 15. Key takeaways

- Temporary accounts implement time-bound access.
- Use useradd -e at creation; use usermod -e or chage -E for authorized changes to existing users.
- Always confirm the remote server before making changes.
- Local expiration data is recorded in /etc/shadow as days since the Unix Epoch.
- Account expiration, password expiration and login shell restrictions are distinct.
- Verify changes with id, getent passwd and chage -l.
- Expiration does not automatically delete files or kill existing sessions.
- Never expose credentials in public documentation.

### Further learning

On the lab system, consult `man useradd`, `man usermod`, `man chage`, `man 5 shadow`, `man 5 passwd`, `man date`, and `man ssh`. Check distribution-specific behavior in the local manuals.
