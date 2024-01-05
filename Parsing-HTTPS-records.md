There are many ways to view the contents of an HTTPS resource record: Get-DnsServerCustomResourceRecordHttps, dig, and Wireshark

# Get-DnsServerCustomResourceRecordHttps

This cmdlet is part of [DnsServerCustomResourceRecord](https://github.com/JamesKehr/DnsServerCustomResourceRecord). See the [wiki page](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/Get%E2%80%90DnsServerCustomResourceRecordHttps) for details on how to use it.

# dig

This is a BIND9 tool developed and maintained by the Internet Systems Consortium (ISC).

## Syntax

```bash
dig <domain> -t TYPE65 @<dns server>
```

Example:

```bash
dig cloudflare.com -t TYPE65 @1.1.1.1
```

## Install

The Windows version of BIND9 and dig has been officially deprecated. There are ways to use dig from "inside" Windows.

1. [Install WSL2](https://learn.microsoft.com/en-us/windows/wsl/install), which is supported on Windows 10, 11, Server 2022, and newer. Run dig from the WSL2 console.
    -  To install dig on Debian-based distros (i.e. Ubuntu):  ```sudo apt-get install dnsutils```
    -  To install dig on Fedora-based distros (i.e. Red Hat): ```sudo dnf install bind-utils```
    -  To install dig on distros using the yum installer:     ```sudo yum install bind-utils```

2. [Install Git SCM for Windows](https://git-scm.com/download/win), which includes Git Bash.
    - To install via winget: ```winget install git.git```
    - Dig is included, but it may not parse the record data's hex stream into a human readable format.

# Wireshark

[Wireshark](https://wireshark.org) is the industry standard network capture and analysis tool. The packet dissection engine of Wireshark can parse HTTPS resource records.

https://www.wireshark.org/docs/wsug_html/#ChapterWork

This capture filter (used when starting a packet capture) will collect only DNS packets.

```
udp port 53 || tcp port 53
```

Use this display filter to show only the DNS queries and responses for HTTPS records (type 65).

```
dns.qry.type == 65
```

Expand the packet details to see the HTTPS RR details.

Example:

```
Domain Name System (response)
    Transaction ID: 0x2eee
    Flags: 0x8580 Standard query response, No error
    Questions: 1
    Answer RRs: 1
    Authority RRs: 0
    Additional RRs: 1
    Queries
    Answers
        svc.contoso.com: type HTTPS, class IN
            Name: svc.contoso.com
            Type: HTTPS (65) (HTTPS Specific Service Endpoints)
            Class: IN (0x0001)
            Time to live: 3600 (1 hour)
            Data length: 71
            SvcPriority: 1
            TargetName: <Root>
            SvcParam: alpn=h2,h3
                SvcParamKey: alpn (1)
                SvcParamValue length: 6
                ALPN length: 2
                ALPN: h2
                ALPN length: 2
                ALPN: h3
            SvcParam: no-default-alpn
                SvcParamKey: no-default-alpn (2)
                SvcParamValue length: 0
            SvcParam: port=8080
                SvcParamKey: port (3)
                SvcParamValue length: 2
                Port: 8080
            SvcParam: ipv4hint=192.168.100.250,10.20.30.40
                SvcParamKey: ipv4hint (4)
                SvcParamValue length: 8
                IP: 192.168.100.250
                IP: 10.20.30.40
            SvcParam: ipv6hint=2006:2007:2008:2009::2,2006:2007:2008:2009::3
                SvcParamKey: ipv6hint (6)
                SvcParamValue length: 32
                IP: 2006:2007:2008:2009::2
                IP: 2006:2007:2008:2009::3
```


# Online

This is a list of known DNS lookup sites that support the HTTPS record. This will only work on public facing HTTPS records!

https://www.nslookup.io/https-lookup/
