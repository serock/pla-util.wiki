The `set-nmk` command generates a Network Membership Key (NMK) from a passphrase and sets the NMK on a power line adapter.

The passphrase can have between 24 and 64 ASCII characters from the set of characters corresponding to ASCII codes 32 through 127.

The length of the NMK is 16 bytes (128 bits).
The NMK is generated from the passphrase using the algorithm provided in section 7.10.7.1 of the *HomePlug AV Specification Version 2.1*.

## Sample Usage
```
$ pla-util set-nmk PeoplesaynothingisimpossiblebutIdonothingeveryday
Network Membership Key set
```

## Request Message (Set Default NID)
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa018`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 40 | 22 | Management Message Entry |
| MME PAD | 41 &ndash; 59 | 19 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number |
| NMK | 23 &ndash; 38 | 16 | Network Membership Key |
| NID Type | 39 | 1 | `0x00` : Default |
| Security | 40 | 1 | `0x00` : Simple Connect<br />`0x01` : Secure |

## Request Message (Set Non-Default NID)<sup>[1]</sup>
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa018`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 62 | 44 | Management Message Entry |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number |
| NMK | 23 &ndash; 38 | 16 | Network Membership Key |
| NID Type | 39 | 1 | `0x01` : Non-default |
| NID | 40 &ndash; 46 | 7 | Non-default NID |
| Unknown | 47 &ndash; 62 | 16 | Unknown |

### Sample Packet Capture of Request Message (Set Default NID)
```
No.     Time           Source                Destination           Protocol      Length Info
      1 49.523898548   4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM   60     Set Key request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Mediaxtream Protocol (request)
    Management Message Version: 2
    Management Message Type: Set Key request (0xa018)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Network Membership Key: 3b 7f d2 8c fe 17 6d 36 bd 52 6d c2 69 f4 6d 00
        NID Type: Default (0)
        Security Level: Secure (1)

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 18   ......L. ........
0010  a0 00 00 00 1f 84 02 3b  7f d2 8c fe 17 6d 36 bd   .......; .....m6.
0020  52 6d c2 69 f4 6d 00 00  01 00 00 00 00 00 00 00   Rm.i.m.. ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

## Confirm Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa019`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 22 | 4 | Management Message Entry |
| MME PAD | 23 &ndash; 59 | 37 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number (matches request sequence number) |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol      Length Info
      2 49.769075948   c4:12:f5:03:04:05     4c:ed:fb:00:01:02     MEDIAXTREAM   60     Set Key confirmation

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Mediaxtream Protocol (confirmation)
    Management Message Version: 2
    Management Message Type: Set Key confirmation (0xa019)
        .... .... .... ..01 = Two LSBs: confirmation (1)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 19   L....... ........
0010  a0 00 00 00 1f 84 02 00  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

---

<sup>[1]</sup> According to the *HomePlug AV Specification*, support for a non-default NID is optional.
It appears that the D-Link DHP-700AV does not support a non-default NID in the request message.
