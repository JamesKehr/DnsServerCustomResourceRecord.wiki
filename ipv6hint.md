| Detail | Value |
| -- | -- |
| SvcParamKey | 6 |
| Name | ipv6hint |
| Supported | ✅ |
| RFC | [RFC 9460](https://www.rfc-editor.org/rfc/rfc9460.html#name-ipv4hint-and-ipv6hint) |

ipv6hint is a list of one or more IPv6 addresses that may be used to connect to a service. Use of address hints are optional by the client unless the SvcParamKey is in the mandatory SvcParam.

Please read the RFC for details about when using ipv6hint is most beneficial, and when it will have little to no real value.