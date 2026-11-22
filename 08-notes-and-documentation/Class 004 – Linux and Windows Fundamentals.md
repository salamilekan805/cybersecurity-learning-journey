# Class 004 – Linux and Windows Fundamentals

## 1. Operating Systems (OS)

An operating system is core software that manages a computer's hardware, applications and resources. It connects the user and applications to the physical hardware.

**Basic flow:** User → Application → Operating System → Hardware

### Security relevance
- **Authentication:** Verifies a user's identity, such as with a password or biometrics.
- **Permissions:** Controls what users and applications can access or do.
- **Isolation:** Keeps processes separated and protected.
- **System protection:** Helps prevent unauthorized changes to important system files and settings.

### Why cybersecurity professionals study operating systems
- To understand how computer systems work so they can protect them.
- To secure Windows environments commonly used by organisations.
- To understand Linux systems used in servers, cloud infrastructure and many security workflows.
- To understand accounts, permissions, processes, files and system logs.

## 2. Windows OS

Windows is an operating system developed by Microsoft. Its first release was in 1985.

### Key features
- Graphical User Interface (GUI), using windows, icons, menus and a pointer.
- Supports a wide range of commercial applications and games.
- Examples include Windows 10, Windows 11 and Windows Server.
- Windows file paths commonly use backslashes, for example: `C:\Users\John\Documents`.

### Windows security essentials
- **User Account Control (UAC):** Requests approval before certain system-level changes.
- **Microsoft Defender Antivirus:** Helps detect and block malware and other threats.
- **Windows Firewall:** Filters incoming and outgoing network traffic.
- **Administrator vs Standard User:** Administrators have elevated privileges; standard users have more limited permissions. Using a standard account for everyday tasks can reduce the impact of malware.

## 3. Linux OS

Linux began in 1991, created by Linus Torvalds. It is open-source, meaning its source code can be inspected, modified and redistributed under its licences.

### Key features
- Free to use in many distributions and open-source.
- Offers a powerful command-line interface (CLI), as well as graphical interfaces.
- Highly customizable.
- Widely used in servers, cloud infrastructure, development and cybersecurity.

### Popular distributions
- Kali Linux
- Debian
- Ubuntu

## 4. Linux Filesystem Structure

Linux uses a single filesystem hierarchy that begins at the root directory, `/`.

| Directory | Purpose |
|---|---|
| `/` | Top of the filesystem hierarchy |
| `/home` | Personal directories for ordinary users |
| `/root` | Home directory of the root administrator |
| `/etc` | System-wide configuration files |
| `/var` | Variable data, including many system logs |
| `/bin` | Essential command programs |
| `/usr` | User-space programs, libraries and supporting files |
| `/tmp` | Temporary files |

**Example Linux path:** `/home/john/documents`

Linux filenames are case-sensitive: `file.txt` and `File.txt` are treated as different names.

## 5. Linux File Permissions

Linux permissions are assigned to three categories:
- **Owner (u):** The user who owns the file.
- **Group (g):** Users who belong to the file's group.
- **Others (o):** Everyone else.

### Permission types

| Symbol | Permission | Numeric value |
|---|---|---:|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |

The numeric value is calculated by adding the permissions together.

### Example: `754`
- **Owner – 7:** Read + Write + Execute (`rwx`)
- **Group – 5:** Read + Execute (`r-x`)
- **Others – 4:** Read only (`r--`)

Another example: `640`
- Owner – 6: Read + Write (`rw-`)
- Group – 4: Read only (`r--`)
- Others – 0: No permissions (`---`)

## 6. Windows vs Linux

| Feature | Windows | Linux |
|---|---|---|
| Licensing | Commonly distributed under a proprietary licence | Many distributions are free and open-source |
| Interface | Primarily GUI, with command-line options | CLI and GUI options |
| Example path | `C:\Users\John` | `/home/john` |
| Case sensitivity | Usually case-insensitive by default | Case-sensitive |
| Common uses | Personal computers and business environments | Servers, cloud, development and security |
| Permissions | Uses access control lists and user privileges | Commonly uses owner/group/other permissions such as `rwx` |
| Updates | Windows Update and other supported methods | Usually managed through the distribution's package tools |

## 7. Practical Learning

The class introduced TryHackMe's **Windows Fundamentals 1 and 2** rooms for practical learning. Windows Fundamentals 3 requires paid access.

**Class takeaway:** Understanding operating systems, filesystems, users and permissions is a core part of learning cybersecurity.