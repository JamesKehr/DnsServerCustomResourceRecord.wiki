| Detail | Value |
| -- | -- |
| SvcParamKey | 1 |
| Name | alpn |
| Supported | ✅ |
| RFC | [RFC 9460](https://www.rfc-editor.org/rfc/rfc9460.html#name-alpn-and-no-default-alpn) |

The Application-Layer Protocol Negotiation (alpn) defines a list of supported HTTPS/TLS-based services. The list of supported alpn identifiers is maintained by IANA.

https://www.iana.org/assignments/tls-extensiontype-values/tls-extensiontype-values.xhtml#alpn-protocol-ids

Web sites will typically use h2 (http/2) and/or h3 (http/3) to indicate which version of HTTP is supported. This can shorten connection time latency by informing the client which version of http to use when connecting to a service.

