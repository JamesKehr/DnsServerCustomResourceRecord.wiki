The TargetName indicates whether an alternate service location (i.e. alias) should be used or whether the effective/owner record name should be used.


https://www.rfc-editor.org/rfc/rfc9460.html#name-special-handling-of-in-targ

## ServiceMode

A "." (period/dot) in the TargetName, represented as NULL (00) on the wire, indicates that the effective/owner record should be used.

For example, if the RR name is "svc" in the "example.com" domain, then the effecitve/owner RR would be svc.example.com. A TargetName using "." indicates to the client that they should connect to svc.example.com using the SvcParams defined in the HTTPS RR.

A TargetName with a fully qualified domain name (FQDN) value indicates that the site or service is using an alternate location. The client should use the TargetName value when connecting to the service.

## AliasMode

A "." (period/dot) in the TargetName, represented as NULL (00) on the wire, indicates that there is no alias for the domain. This is used as an advisory and otherwise should have no impact.

A TargetName with a fully qualified domain name (FQDN) value redirects the service to the TargetName RR. An AliasMode HTTPS record can be used at the apex of a domain (i.e. at example.com).

