
# Get-DnsServerResourceRecordHttps

## SYNOPSIS
Retrieves an HTTPS (type 65) resource record from a specified Windows DNS server zone.

## SYNTAX

### HTTPS

```
Get-DnsServerCustomResourceRecordHttps [-ZoneName] <String> [-Name <String>]
```

## EXAMPLES

### Example 1: Get all HTTPS records in a zone.

Command:
```powershell
Get-DnsServerCustomResourceRecordHttps -ZoneName "contoso.com"
```

Output:
```powershell
HostName    : @
RecordType  : HTTPS
Type        : 65
SvcPriority : AliasMode
TargetName  : svc.contoso.com.

HostName    : svc
RecordType  : HTTPS
Type        : 65
SvcPriority : ServiceMode
TargetName  : .
SvcParam    : mandatory=alpn,port,ipv4hint,ipv6hint alpn="h2,h3" no-default-alpn ipv4hint=192.168.100.250,10.20.30.40 ipv6hint=2006:2007:2008:2009::2,2006:2007:2008:2009::3
```

Both ServiceMode and AliasMode records are returned.

### Example 1: Get a sigle HTTPS record by name.

Command:
```powershell
Get-DnsServerCustomResourceRecordHttps -ZoneName "contoso.com" -Name "svc"
```

Output:
```powershell
HostName    : svc
RecordType  : HTTPS
Type        : 65
SvcPriority : ServiceMode
TargetName  : .
SvcParam    : mandatory=alpn,port,ipv4hint,ipv6hint alpn="h2,h3" no-default-alpn ipv4hint=192.168.100.250,10.20.30.40 ipv6hint=2006:2007:2008:2009::2,2006:2007:2008:2009::3
```

Retrieves svc.contoso.com from the DNS server.


## PARAMETERS

###  -Name
Specifies the name of a DNS server resource record object.

```yaml
Type: String
Parameter Sets: 
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ZoneName

Specifies the name of a DNS zone.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```