The `get-network-info` command retrieves information about HomePlug AV networks from an adapter.
The command accepts one argument:

* `member` - return information about only those networks that the adapter joined
* `any` - return information about all visible networks

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa028`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | 19 &ndash; 24 | 6 | Management Message Entry |
| MME PAD | 25 &ndash; 59 | 35 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x01`) |
| Unknown | 23 | 1 | Unknown (`0x00`) |
| Scope | 24 | 1 | `0x00` : Member networks<br />`0x01` : All networks |

### Sample Packet Capture of Request Message (Member networks)
```
No.     Time           Source                Destination           Protocol Length Info
      1 0.563979238    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     0x8912   60     Ethernet II

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 0228a00000001f8401000000000000000000000000000000000000000000000000000000…
    [Length: 46]

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 12 89 12 02 28   ......L. .......(
0010  a0 00 00 00 1f 84 01 00  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Request Message (All networks)
```
No.     Time           Source                Destination           Protocol Length Info
      1 0.563979238    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     0x8912   60     Ethernet II

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 0228a00000001f8401000100000000000000000000000000000000000000000000000000…
    [Length: 46]

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 12 89 12 02 28   ......L. .......(
0010  a0 00 00 00 1f 84 01 00  01 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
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
