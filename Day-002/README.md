# Day 002 — Linux User Management: Temporary User Accounts

**Level:** Beginner · **Topics:** IAM, account expiration, shadow, chage, Unix Epoch  
**Status:** Notes and proposed solution documented; lab completion not yet verified.

[Home](../README.md) | [Day 001](../Day-001/README.md)

## Challenge

Create a lowercase user named `john` on App Server 3 (`stapp03`) in Stratos Datacenter, with an account expiration date of **2026-12-07**, for a temporary Nautilus project assignment.

> The requested date was already in the past when the lesson was written. Check the lab server's clock and follow the exact challenge date. In production, confirm an unexpectedly past expiration date with the requester.

## 1. Temporary accounts and IAM

Temporary accounts reduce the risk of contractors, interns or auditors retaining access after their assignments end. Account expiration denies normal new logins through authentication mechanisms that enforce it. It does not delete the account, remove files or necessarily terminate active sessions or processes.

```mermaid
flowchart LR
    A[Account created] --> B[Authorized access]
    B --> C[Expiry reached] --> D[New logins denied]
    D --> E[Account and files remain]
```

**Identity and Access Management (IAM)** governs identities and permissions.

| Concept | Meaning |
| --- | --- |
| Authentication | Verify identity |
| Authorization | Determine permitted actions |
| Provisioning | Create accounts and grant access |
| Deprovisioning | Revoke access |
| Time-bound access | Limit the access period |
| Least privilege | Grant only necessary permissions |

Day 1 restricted **how** an account could log in using nologin. Day 2 restricts **how long** normal access is available using expiration. These are independent settings.

## 2. Creating and modifying accounts

Recall [Day 1](../Day-001/README.md): SSH into the correct server using an existing administrator account, check hostname and whoami, then use sudo for authorized changes.

The new useradd option is **-e** (long form --expiredate), accepting YYYY-MM-DD.

```bash
sudo useradd -e 2027-03-15 david
```

This creates david with an expiration date of March 15, 2027. Flags can be combined:

```bash
# Alternative creation example, not a second command for the same user
sudo useradd -m -s /bin/bash -e 2027-03-15 david
```

-m creates a home directory, -s sets the shell, and -e sets account expiration. See Day 1 for other useradd flags. Account creation alone does not configure credentials or guarantee SSH access.

| Command | Purpose |
| --- | --- |
| `useradd` | Create a new user |
| `usermod` | Modify an existing user |
| `userdel` | Delete a user |

```bash
sudo usermod -e 2027-04-30 david  # Extend an existing account
sudo usermod -s /bin/bash david  # Change existing login shell
```

Do not delete and recreate an account just to change one attribute; this can affect ownership, files, jobs and services.

## 3. Account databases and Unix Epoch

| File | Contents |
| --- | --- |
| `/etc/passwd` | Username, UID, GID, comment, home, shell; normally readable |
| `/etc/shadow` | Password hash or lock marker, password aging, account expiry; restricted |

Illustrative shadow record (not real credentials):

```text
david:!:20800:0:99999:7::20892:
```

| Field | Meaning |
| --- | --- |
| 1 | Username |
| 2 | Password hash or lock marker (! in example) |
| 3 | Last password change, days since Epoch |
| 4 / 5 | Minimum / maximum password age |
| 6 | Password expiry warning days |
| 7 | Inactivity days after password expiry |
| 8 | Account expiration, days since Epoch |
| 9 | Reserved |

A locked password does not necessarily disable other authentication methods. Never publish real shadow records or manually edit them when account-management commands suffice.

The **Unix Epoch** is January 1, 1970 at 00:00:00 UTC. Unix timestamps commonly count seconds; shadow stores expiration in **days**. March 15, 2027 corresponds to 20892 days.

```bash
# GNU/Linux example: convert a date to epoch days
echo $(( $(date -u -d '2027-03-15' +%s) / 86400 ))
```

-u uses UTC, -d interprets a date, +%s returns epoch seconds, and shell arithmetic divides by 86,400 seconds/day. useradd performs the conversion automatically. Data engineers should always confirm timestamp units and timezones.

## 4. chage and password aging

`chage` manages password aging and account expiration. Lowercase -l lists settings; uppercase -E sets account expiration.

```bash
sudo chage -l david
sudo chage -E 2027-03-15 david
```

| Command / flag | Purpose |
| --- | --- |
| `useradd -e` | Set expiry when creating a user |
| `usermod -e` | Change existing account expiry |
| `chage -E` | Set existing account expiry |
| `chage -l` | List account and password aging settings |
| `chage -M` / `-m` | Maximum / minimum password age |
| `chage -W` | Password expiration warning days |
| `chage -I` | Inactivity after password expiration |

Options are case-sensitive: -l is a lowercase L, not a digit 1.

**Password expiration** controls password age, potentially requiring a password change. **Account expiration** restricts the account itself; changing its password does not remove this restriction. Do not use passwd -e or chage -M as substitutes for account expiry.

## 5. Solution and verification

**Step 1 — Connect and inspect.** Replace APP_SERVER_USER with the existing account from the lab details.

```bash
ssh APP_SERVER_USER@stapp03
hostname
whoami
date
getent passwd john
```

date shows the server clock; date -u shows UTC. Confirm the hostname and that john does not already exist before creating the account.

**Step 2 — Create the temporary account.**

```bash
sudo useradd -e 2026-12-07 john
```

Use the exact requested date and lowercase username. No additional shell, home directory, group or password changes are requested.

**Step 3 — Verify.**

```bash
id john
getent passwd john
sudo chage -l john
```

id and getent verify identity; chage verifies expiration. Expected relevant output (illustrative, not captured lab output):

```text
Account expires : Dec 07, 2026
```

Submit the challenge in KodeKloud. If john already exists and updating it is authorized, use one of these alternatives, then verify again:

```bash
sudo usermod -e 2026-12-07 john
# OR: sudo chage -E 2026-12-07 john
```

## 6. Troubleshooting

| Problem | What to check |
| --- | --- |
| Wrong server / permission denied | Confirm hostname and authorized sudo access |
| User exists | Inspect it; modify only if authorized |
| Invalid date / wrong expiry | Use YYYY-MM-DD and check chage -l |
| Account cannot log in | Check expiry, credentials and SSH policy |
| Used password expiry | Use useradd -e, usermod -e or chage -E |
| Files or processes remain | Expected; expiry is not deletion or session termination |

## 7. Real-world use and takeaways

A contractor migrating SQL Server to Snowflake may need temporary access to ingestion servers, logs and migration scripts. AWS STS/IAM temporary credentials, Azure Privileged Identity Management and temporary database grants follow the same time-bound access principle through different mechanisms. Production offboarding also needs review of sessions, SSH keys, external identities, tokens and jobs.

<details>
<summary>Practice and quick knowledge check</summary>

Create alice with a June 1, 2027 expiry, extend it to July 1, then verify it. Create bob with a home directory, Bash and the same July expiry.

```bash
sudo useradd -e 2027-06-01 alice
sudo usermod -e 2027-07-01 alice
sudo chage -l alice
sudo useradd -m -s /bin/bash -e 2027-07-01 bob
```

- Where is expiration stored? /etc/shadow, field 8.
- What is the unit? Days since the Unix Epoch.
- Does expiration delete files? No.
- Does a password change remove account expiry? No.

</details>

**Remember:** use useradd -e to create, usermod -e or chage -E to modify, and chage -l to verify. Keep the changes minimal and verify the target server.

Reference: `man useradd`, `man usermod`, `man chage`, `man 5 shadow`, `man 5 passwd`, `man date`, `man ssh`.
