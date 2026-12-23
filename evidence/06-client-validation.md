# E06 — Client-side domain connectivity

Checks run from the domain-joined Windows 11 workstation. Internal addresses, hostname, domain and GUID are withheld.

## DNS SRV lookup

```text
Name                           Type TTL Section NameTarget Priority Weight Port
_ldap._tcp.[lab-domain]         SRV  600 Answer  [DC]       0        100    389
```

## TCP LDAP reachability

```text
RemotePort       : 389
InterfaceAlias   : Ethernet 2
TcpTestSucceeded : True
```

## Forced domain controller discovery

```text
Flags: PDC GC DS LDAP KDC TIMESERV GTIMESERV WRITABLE DNS_DC DNS_DOMAIN DNS_FOREST CLOSE_SITE FULL_SECRET WS DS_8 DS_9 DS_10 KEYLIST
The command completed successfully
```

The tests establish explicit internal DNS resolution, TCP reachability and DC discovery; they do not by themselves prove all authentication, Group Policy, or external DNS paths are healthy.
