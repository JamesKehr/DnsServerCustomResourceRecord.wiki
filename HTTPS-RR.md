The HTTPS resource record (RR) is defined in RFC 9460. This RR type has two modes, each with a distinct purpose.

## ServiceMode

The HTTPS RR in ServiceMode uses Service Parameters (SvcParam) to define the services offered. This is the figurative [Swiss Army knife](https://www.yourdictionary.com/swiss-army-knife) of DNS record types.

The initial SvcParams are: mandatory, alpn, no-default-alpn, port, ipv4hint, and ipv6hint. Details can be found in the SvcParam section of the wiki.

Additional SvcParams are already defined or in draft stages. The dohpath, for example, is defined in RFC 9462. Two additional SvcParams, ech and ohttp, are in draft. There is room to add up to 65279 SvcParams. The official list is maintained by IANA.

https://www.iana.org/assignments/dns-svcb/dns-svcb.xhtml

## AliasMode

The HTTPS RR in AliasMode creates a safe way to redirect services. AliasMode can be used at the domain apex (i.e. contoso.com) to provide an alternate service location for web services. 

### A bit of history

DNS Servers in the early days of the Internet allowed the use of a CNAME at the domain apex (i.e. example.com). This allowed redirection, at the DNS level, to a service location (i.e. www.example.com). Malicious actors discovered you could redirect an entire domain to their malicious services if they could trick a client or ISP into adding or changing the apex CNAME RR. This is a variant of an attack called DNS Hijacking.

Using an apex CNAME was subsequently banned, but sites still needed a way to redirect the apex of a domain to an alternate service location. More reading on this topic can be found at the links below.

https://kb.isc.org/docs/aa-01640

https://www.ietf.org/archive/id/draft-sury-dnsext-cname-at-apex-00.html

There have been numerous proposals on how to safely alias the domain apex. The most common methods used are CNAME flattening and the ANAME RR. CNAME flattening is difficult to perform, and generally requires specialized DNS services. The [ANAME RR](https://datatracker.ietf.org/doc/draft-ietf-dnsop-aname/) never left the IETF draft stage and was never ratified as an official DNS standard; although, some DNS services offer ANAME records as a solution.

The HTTPS RR AliasMode is designed to resolve the redirtection issue at the domain apex. AliasMode does not redirect the entire domain, but rather sets an alternate service location for clients seeking to access HTTPS services using the domain apex. 

AliasMode HTTPS records are not limited to the domain apex. An AliasMode HTTPS RR can be used to redirect www.example.com to svc.example.com. This can be in addition to using AliasMode to redirect HTTPS services at the apex, example.com, to svc.example.com. This way a client entering example.com or www.example.com into a browser will be redirected to svc.example.com.



