HTTPS Service Parameters (SvcParam) are used to define the HTTPS service when the RR is in ServiceMode. Each SvcParam has a key value, called the SvcParamKey and optional values. 

The Internet Assigned Numbers Authority (IANA) maintains a list of the assigned and reserved SvcParamKeys. The official list can be found at this link.

https://www.iana.org/assignments/dns-svcb/dns-svcb.xhtml

Table of IANA SvcParamKeys (retrieved 29 Dec 2023):

| Number | Name | Meaning | Supported | Change Controller | Reference |
| -- | -- | -- | -- | -- | -- |
| 0 | [mandatory](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/mandatory) | Mandatory keys in this RR | ✅ | IETF | [RFC9460, Section 8](https://www.iana.org/go/rfc9460) |
| 1 | [alpn](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/alpn) | Additional supported protocols | ✅ | IETF | [RFC9460, Section 7.1](https://www.iana.org/go/rfc9460) |
| 2 | [no-default-alpn](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/no-default-alpn) | No support for default protocol | ✅ | IETF | [RFC9460, Section 7.1](https://www.iana.org/go/rfc9460) |
| 3 | [port](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/port) | Port for alternative endpoint | ✅ | IETF | [RFC9460, Section 7.2](https://www.iana.org/go/rfc9460) |
| 4 | [ipv4hint](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/ipv4hint) | IPv4 address hints | ✅ | IETF | [RFC9460, Section 7.3](https://www.iana.org/go/rfc9460) |
| 5 | [ech](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/ech-(5)) | RESERVED (held for Encrypted ClientHello) | :x: | IETF | [RFC9460](https://www.iana.org/go/rfc9460) |
| 6 | [ipv6hint](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/ipv6hint) | IPv6 address hints | ✅ | IETF | [RFC9460, Section 7.3](https://www.iana.org/go/rfc9460) |
| 7 | [dohpath](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/dohpath-(7)) | DNS over HTTPS path template | :notebook: | IETF | [RFC9461](https://www.iana.org/go/rfc9461) |
| 8 | [ohttp](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/ohttp-(8)) | Denotes that a service operates an Oblivious HTTP target | :x: | IETF | [RFC-ietf-ohai-svcb-config-07, Section 4](https://www.iana.org/go/draft-ietf-ohai-svcb-config-07) |
| 9-65279 | Unassigned |   |   |   |   |
| 65280-65534 | N/A | Reserved for Private Use |  | IETF | [RFC9460](https://www.iana.org/go/rfc9460) |
| 65535 | N/A | Reserved ("Invalid key") |  | IETF | [RFC9460](https://www.iana.org/go/rfc9460) |

✅ - Currently supported.

:notebook: - Support is planned for a future release.

:x: - No support planned until the spec is out of draft.