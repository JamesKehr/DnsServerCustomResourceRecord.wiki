There are three ways to view the contents of an HTTPS resource record: Get-DnsServerCustomResourceRecordHttps, dig, and Wireshark

# Syntax

```bash
dig <domain> -t TYPE65 @<dns server>
```

Example:

```bash
dig cloudflare.com -t TYPE65 @1.1.1.1
```

# Get-DnsServerCustomResourceRecordHttps

This cmdlet is part of [DnsServerCustomResourceRecord](https://github.com/JamesKehr/DnsServerCustomResourceRecord). See the wiki for details on how to use it.

# dig

This is a BIND9 tool developed and maintained by the Internet Systems Consortium (ISC). The Windows version of BIND9 and dig has been officially deprecated.

There are ways to use dig from "inside" Windows.

1. [Install WSL2](https://learn.microsoft.com/en-us/windows/wsl/install), which is supported on Windows 10, 11, Server 2022, and newer. Run dig from the WSL2 console.
    -  To install dig on Debian-based distros (i.e. Ubuntu):  ```sudo apt-get install dnsutils```
    -  To install dig on Fedora-based distros (i.e. Red Hat): ```sudo dnf install bind-utils```
    -  To install dig on distros using the yum installer:     ```sudo yum install bind-utils```

2. [Install Git SCM for Windows](https://git-scm.com/download/win), which includes Git Bash.
    - To install via winget: ```winget install git.git```
    - Dig is included, but it may not parse the record data's hex stream into a human readable format.


# Online

This is a list of known DNS lookup sites that support the HTTPS record. This will only work on public facing HTTPS records!

https://www.nslookup.io/https-lookup/
