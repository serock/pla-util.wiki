The `get-network-info` command retrieves information about HomePlug AV networks from an adapter.
The command accepts an optional argument:

* `member` (default) &ndash; return information about only those networks that the adapter joined
* `any` &ndash; return information about all visible networks

## Sample Usage
```
$ pla-util get-network-info
Number of networks: 1
Network 1:
  NID:                             136b6695e6f2b0 (SL-HS)
  SNID:                            7
  TEI:                             22
  CCo MAC Address:                 c4:12:f5:03:04:06
  Backup CCo MAC Address:          00:00:00:00:00:00
  Number of Coordinating Networks: 0
  Station Role:                    STA
  Network Kind:                    IN_HOME_NETWORK
  Status:                          JOINED
```

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa028`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 24 | 6 | Management Message Entry |
| MME PAD | 25 &ndash; 59 | 35 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number |
| Unknown<sup>[1]</sup> | 23 | 1 | Unknown (`0x00`) |
| Scope | 24 | 1 | `0x00` : Member networks<br />`0x01` : All networks |

### Sample Packet Capture of Request Message (Member networks)
```
No.     Time           Source                Destination           Protocol      Length Info
      1 0.563979238    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM   60     Network Info request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Network Info request (0xa028)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Unknown: 0
        Network Scope: Member (0)

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 12 89 12 02 28   ......L. .......(
0010  a0 00 00 00 1f 84 02 00  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Request Message (All networks)
```
No.     Time           Source                Destination           Protocol      Length Info
      1 0.563979238    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM   60     Network Info request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Network Info request (0xa028)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Unknown: 0
        Network Scope: All (1)

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 12 89 12 02 28   ......L. .......(
0010  a0 00 00 00 1f 84 02 00  01 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

## Confirm Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa029`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | &ndash; | &ndash; | Management Message Entry |
| MME PAD | &ndash; | &ndash; | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number (matches request sequence number) |
| NumNWs | 23 | 1 | Number of AVLNs (N) |
| NWINFO[1] | &ndash; | 19 | Network information of the first AVLN |
| &vellip; | | | |
| NWINFO[N] | &ndash; | 19 | Network information of the last AVLN |
| BackupCCoMACAddr[1] | &ndash; | 6 | Backup Central Coordinator MAC address of the first AVLN |
| &vellip; | | | |
| BackupCCoMACAddr[N] | &ndash; | 6 | Backup Central Coordinator MAC address of the last AVLN |

#### NWINFO Format
| Field | Octet Number | Field Size (Octets) | Bits (LSB&nbsp;0) | Definition |
| --- | :---: | :---: | :---: | --- |
| NID | 0 &ndash; 5 | 6 | | Network Identifier (least significant bits) |
| NID | 6 | 6 bits | 5 &ndash; 0 | Network Identifier (most significant bits) |
| SNID | 7 | 1 | | Short Network Identifier |
| TEI | 8 | 1 | | Terminal Equipment Identifier of STA in AVLN |
| StationRole | 9 | 1 | | Role of STA in AVLN<br />`0x00` : UNASSOC\_STA<br />`0x01` : UNASSOC\_CCO<br />`0x02` : STA<br />`0x03` : CCO<br />`0x04` : BACKUP\_CCO |
| CCoMACAddr| 10 &ndash; 15 | 6 | | Central Coordinator MAC address |
| NWKind | 16 | 1 | | Kind of network<br />`0x00` : IN\_HOME\_NETWORK<br />`0x01` : ACCESS\_NETWORK |
| NumCoordNWs | 17 | 1 | | Number of coordinating networks |
| Status | 18 | 1 | | Status of STA in AVLN<br />`0x00` : JOINED<br />`0x01` : NOT\_JOINED\_HAVE\_NMK<br />`0x02` : NOT\_JOINED\_NO\_NMK |

##### NID Format
| Field | Octet Number | Field Size (Octets) | Bits (LSB&nbsp;0) | Definition |
| --- | :---: | :---: | :---: | --- |
| NIDOffset | 0 &ndash; 5 | 6 | | NID Offset (least significant bits) |
| NIDOffset | 6 | 4 bits | 3 &ndash; 0 | NID Offset (most significant bits) |
| SL | 6 | 2 bits | 5 &ndash; 4 | Security Level<br />`0b00` : Simple Connect<br />`0b01` : High Security |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol      Length Info
      2 0.564426318    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     MEDIAXTREAM   60     Network Info confirmation

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Network Info confirmation (0xa029)
        .... .... .... ..01 = Two LSBs: confirmation (1)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Number of HomePlug AV Logical Networks: 1
        Network 1
            Network Identifier: 0x11223344556677
                ..01 .... = Security Level: Secure (1)
            Short Network Identifier: 7
            Terminal Equipment Identifier of Station: 10
            Station Role: Station (2)
            Central Coordinator: c4:12:f5:03:04:06
            Network Kind: In-home (0)
            Number of Coordinating Networks: 0
            Station Status in Network: Joined (0)
        Network 1 Backup Central Coordinator: 00:00:00:00:00:00

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 29   L....... .......)
0010  a0 00 00 00 1f 84 02 01  77 66 55 44 33 22 11 07   ........ wfUD3"..
0020  0a 02 c4 12 f5 03 04 06  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

---

<sup>[1]</sup> The field appears to be unused. Any value from `0x00` through `0xff` included in a request does not affect the data returned in
a confirmation message.
