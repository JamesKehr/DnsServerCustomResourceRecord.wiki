| Detail | Value |
| -- | -- |
| SvcParamKey | 4 |
| Name | ipv4hint |
| Supported | ✅ |
| RFC | [RFC 9460](https://www.rfc-editor.org/rfc/rfc9460.html#name-ipv4hint-and-ipv6hint) |

ipv4hint is a list of one or more IPv4 addresses that may be used to connect to a service. Use of address hints are optional by the client unless the SvcParamKey is in the mandatory SvcParam.

Please read the RFC for details about when using ipv4hint is most beneficial, and when it will have little to no real value.

