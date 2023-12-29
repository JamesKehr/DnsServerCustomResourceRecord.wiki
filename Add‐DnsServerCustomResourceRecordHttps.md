
# Add-DnsServerResourceRecord

## SYNOPSIS
Adds an HTTPS (type 65) resource record to a specified DNS zone.

## SYNTAX

### HTTPS

```
Add-DnsServerCustomResourceRecordHttps [-ZoneName] <String> [-Name] <String> [-TimeToLive <TimeSpan>] [-ReturnRecordData] [-PassThru] 
[-HttpsSvcPriority] <ServiceMode|AliasMode> [-HttpsTargetName] <String> [-HttpsMandatory] <string[]> [-HttpsALPN] <string[]> 
[-HttpsNoDefaultALPN] [-HttpsPort] <int> [-HttpsIPv4Hint] <string[]> [-HttpsIPv6Hint] <string[]>
```

## EXAMPLES

### Example 1: Add an HTTPS ServiceMode record with ALPN values.

#### Command
```powershell
Add-DnsServerCustomResourceRecordHttps -ZoneName "contoso.com" -Name "svc" -HttpsALPN "h2","h3" -PassThru
```

#### Output
```powershell
HostName                  RecordType Type       Timestamp            TimeToLive      RecordData
--------                  ---------- ----       ---------            ----------      ----------
svc                       UNKNOWN    65         0                    01:00:00        00010000010006026832026833
```

This command creates a ServiceMode HTTPS record named "svc" on the "contoso.com" zone. The record contains an array of ALPN values indicating that the service supports http/2 (h2) and http/3 (h3).

### Example 2: Add an HTTPS AliasMode record.

#### Command
```powershell
Add-DnsServerCustomResourceRecordHttps -ZoneName "contoso.com" -Name "@" -HttpsSvcPriority "AliasMode" -HttpsTargetName "svc.contoso.com" -PassThru
```

#### Output
```powershell
HostName                  RecordType Type       Timestamp            TimeToLive      RecordData
--------                  ---------- ----       ---------            ----------      ----------
@                         UNKNOWN    65         0                    01:00:00        00000373766307636F6E746F736F03636F6D00
```

This command creates an AliasMode HTTPS record at the apex (parent/root) of the "contoso.com" zone. This record redirects HTTPS service traffic from domain apex, contoso.com, to svc.contoso.com.

### Example 3: Add an HTTPS ServiceMode record with multiple supported SvcParamKeys using splatting.

#### Command
```powershell
$allKeys = @{
    ZoneName           = "contoso.com"
    Name               = "test"
    HttpsTargetName    = "svc2.contoso.com"
    HttpsMandatory     = "alpn","port"
    HttpsAlpn          = 'h2','h3'
    HttpsNoDefaultALPN = $true
    HttpsPort          = 8080
    HttpsIPv4Hint      = "192.168.100.250", "10.20.30.40"
    HttpsIPv6Hint      = "2006:2007:2008:2009::2", "2006:2007:2008:2009::3"
    PassThru           = $true
}

Add-DnsServerCustomResourceRecordHttps @allKeys
```

#### Output
```powershell
HostName                  RecordType Type       Timestamp            TimeToLive      RecordData
--------                  ---------- ----       ---------            ----------      ----------
test                      UNKNOWN    65         0                    01:00:00        0001047376633207636F6E746F736F03636F6D00000000040…
```

This command creates a ServiceMode HTTPS record named "test" on the "contoso.com" zone. The record uses a TargetName of "svc2.contoso.com" and includes all currently supported SvcParamKeys.

## PARAMETERS

### -HttpsALPN
Adds the alpn SvcParamKey to the HTTPS record. The values must be from the list of IANA approved [TLS Application-Layer Protocol Negotiation (ALPN) Protocol IDs](https://www.iana.org/assignments/tls-extensiontype-values/tls-extensiontype-values.xhtml#alpn-protocol-ids).

```yaml
Type: String[]
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HttpsIPv4Hint
Adds the ipv4hints SvcParamKey to the HTTPS record. The addresses can be a string or [ipaddress] objects.

```yaml
Type: String[]
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HttpsIPv6Hint
Adds the ipv6hints SvcParamKey to the HTTPS record. The addresses can be a string or [ipaddress] objects.

```yaml
Type: String[]
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HttpsMandatory
Adds the mandatory SvcParamKey to the HTTPS record. The acceptable values are: alpn, no-default-alpn, port, ipv4hint, ipv6hint.

```yaml
Type: String[]
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HttpsNoDefaultALPN
Adds the no-default-alpn SvcParamKey to the HTTPS record. There is no value for this parameter. This switch parameter enables no-default-alpn.

```yaml
Type: SwitchParameter
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HttpsPort
Adds the port SvcParamKey to the HTTPS record. The value must be a single integer between 0 and 65535.

```yaml
Type: Int
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Range: 0-65535
Accept pipeline input: False
Accept wildcard characters: False
```

### -HttpsSvcPriority
Sets the service priority, or mode, of the HTTPS record. The default is ServiceMode. The acceptable values are: ServiceMode, AliasMode.

```yaml
Type: String
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: ServiceMode
Values: ServiceMode, AliasMode
Accept pipeline input: False
Accept wildcard characters: False
```

### -HttpsTargetName
Sets the TargetName of the HTTPS record. The default value is "." (period/dot). Please see the [TargetName](https://github.com/JamesKehr/DnsServerCustomResourceRecord/wiki/TargetName) wiki page for usages details.

```yaml
Type: String
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: .
Accept pipeline input: False
Accept wildcard characters: False
```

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

### -PassThru
Returns an object representing the HTTPS record.
By default, this cmdlet does not generate any output.

```yaml
Type: SwitchParameter
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ReturnRecordData
Outputs the raw record data hex stream after creating the record.

```yaml
Type: SwitchParameter
Parameter Sets: 
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TimeToLive
Specifies the Time to Live (TTL) value, in seconds, for a resource record.
Other DNS servers use this length of time to determine how long to cache a record.

```yaml
Type: TimeSpan
Parameter Sets: 
Aliases:

Required: False
Position: Named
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
