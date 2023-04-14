The `check-nmk` command compares the Network Membership Key (NMK) generated from a passphrase to the NMK retrieved from a power line adapter.

The passphrase can have up to 64 ASCII characters from the set of characters corresponding to ASCII codes 32 through 127.

The length of the NMK is 16 bytes (128 bits).
The NMK is generated from the passphrase using the algorithm provided in section 7.10.7.1 of the *HomePlug AV Specification Version 2.1*.

## Sample Usage
```
$ pla-util check-nmk PeoplesaynothingisimpossiblebutIdonothingeveryday
Network Membership Key matches
```

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa05c`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 24 | 6 | Management Message Entry |
| MME PAD | 25 &ndash; 59 | 35 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number |
| Parameter | 23 &ndash; 24 | 2 | User Network Membership Key (`0x0024`) |

### Sample Packet Capture of Request Message
```
No.     Time           Source                Destination           Protocol      Length Info
      1 0.504506949    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM   60     Get Parameter request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Get Parameter request (0xa05c)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Parameter: User NMK (0x0024)

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 5c   ......L. .......\
0010  a0 00 00 00 1f 84 02 24  00 00 00 00 00 00 00 00   .......$ ........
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
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa05d`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 41 | 23 | Management Message Entry |
| MME PAD | 42 &ndash; 59 | 18 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number (matches request sequence number) |
| Elem Size | 23 | 1 | Number of octets per element (`1`) |
| Len | 24 &ndash; 25 | 2 | Number of elements in NMK (`16`) |
| NMK | 26 &ndash; 41 | 16 | Network Membership Key |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol      Length Info
      2 0.505165494    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     MEDIAXTREAM   60     Get Parameter confirmation

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Get Parameter confirmation (0xa05d)
        .... .... .... ..01 = Two LSBs: confirmation (1)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Parameter: 3b 7f d2 8c fe 17 6d 36 bd 52 6d c2 69 f4 6d 00
            Octets per Element: 1
            Number of Elements: 16
            Value: 3b 7f d2 8c fe 17 6d 36 bd 52 6d c2 69 f4 6d 00

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 5d   L....... .......]
0010  a0 00 00 00 1f 84 02 01  10 00 3b 7f d2 8c fe 17   ........ ..;.....
0020  6d 36 bd 52 6d c2 69 f4  6d 00 00 00 00 00 00 00   m6.Rm.i. m.......
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```
