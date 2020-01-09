The `get-network-info` command retrieves information about HomePlug AV networks from the connected adapter.
The command accepts one argument:

* `member` - return information about only the networks in which the connected adapter is a member
* `any` - return information about any networks

## Request Payload
The request payload used to retrieve information about only the member networks is:
```
         04          08          12  ...  46
02 28 a0 00 00 00 1f 84 01 00 00 00  ...  00
```

The request payload used to retrieve information about any networks is:
```
         04          08          12  ...  46
02 28 a0 00 00 00 1f 84 01 00 01 00  ...  00
```
## Response Payload
The number of networks is returned in byte 10.
If no networks were found, the response payload would be:

```
         04          08          12  ...  46
02 29 a0 00 00 00 1f 84 01 00 00 00  ...  00
```

If one or more networks were found, a list of network information data structures begins at byte 11.
Each data structure is 19 bytes:

Field | Size
--- | ---
Network Identifier (NID)| 7 bytes
Short Network Identifier (SNID) | 1 byte
Terminal Equipment Identifier (TEI) | 1 byte
Station Role | 1 byte
Central Coordinator (CCo) MAC Address | 6 bytes
Network Kind | 1 byte
Number of Coordinating Networks | 1 byte
Status | 1 byte

A list of Backup Central Coordinator (BCCo) MAC addresses follows the list of network information data structures.
Each MAC address is 6 bytes.
The first MAC address is associated with the first network information data structure,
the second MAC address is associated with the second network information data structure, etc.

If one network was found, the response payload would be:

```
         04          08          12          16          20          24          28          32          36  ...  46
02 29 a0 00 00 00 1f 84 01 01 ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## 00  ...  00
```

### Station Role

Station Role | Byte Value
--- | ---
UNASSOC\_STA | 0
UNASSOC\_CCO | 1
STA | 2
CCO | 3
BACKUP\_CCO | 4

### Network Kind

Network Kind | Byte Value
--- | ---
IN\_HOME\_NETWORK | 0
ACCESS\_NETWORK | 1

### Status

Status | Byte Value
--- | ---
JOINED | 0
NOT\_JOINED\_HAVE\_NMK | 1
NOT\_JOINED\_NO\_NMK | 2
