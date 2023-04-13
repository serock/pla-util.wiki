The `get-hfid` command retrieves a Human Friendly Identifier (HFID) from a power line adapter.
The command accepts an optional argument:

* `manufacturer` &ndash; return the manufacturer-set HFID
* `user` (default) &ndash; return the user-set HFID

## Sample Usage
```
$ pla-util get-hfid
small-bedroom
$ pla-util --pla c4:12:f5:03:04:06 get-hfid
computer-room
$ pla-util get-hfid manufacturer
DHP700AVA1_FW101b01_FWDate_12_Mar_2015_CS_31810417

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
| MME | 19 &ndash; 23 | 5 | Management Message Entry |
| MME PAD | 24 &ndash; 59 | 36 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number |
| Parameter | 23 &ndash; 24 | 2 | `0x001b` : Manufacturer-set HFID<br />`0x0025` : User-set HFID |

### Sample Packet Capture of Request Message for Manufacturer-set HFID
```
No.     Time           Source                Destination           Protocol      Length Info
      1 0.000000000    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM   60     Get Parameter request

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
        Parameter: Manufacturer STA HFID (0x001b)

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 5c   ......L. .......\
0010  a0 00 00 00 1f 84 02 1b  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Request Message for User-set HFID
```
No.     Time           Source                Destination           Protocol      Length Info
      1 0.000000000    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM   60     Get Parameter request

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
        Parameter: User STA HFID (0x0025)

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 5c   ......L. .......\
0010  a0 00 00 00 1f 84 02 25  00 00 00 00 00 00 00 00   .......% ........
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
| MME | 19 &ndash; 89 | 71 | Management Message Entry |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number (matches request sequence number) |
| Elem Size | 23 | 1 | Number of octets per element (`1`) |
| Len | 24 &ndash; 25 | 2 | Number of elements in HFID (`64`) |
| HFID | 26 &ndash; 89 | 64 | HFID padded with NUL characters |

### Sample Packet Capture of Confirm Message for Manufacturer-set HFID
```
No.     Time           Source                Destination           Protocol      Length Info
      2 0.001705505    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     MEDIAXTREAM   90     Get Parameter confirmation

Frame 2: 90 bytes on wire (720 bits), 90 bytes captured (720 bits) on interface eth0, id 0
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
        Parameter: DHP700AVA1_FW101b01_FWDate_12_Mar_2015_CS_31810417\n
            Octets per Element: 1
            Number of Elements: 64
            Value: DHP700AVA1_FW101b01_FWDate_12_Mar_2015_CS_31810417\n

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 5d   L....... .......]
0010  a0 00 00 00 1f 84 02 01  40 00 44 48 50 37 30 30   ........ @.DHP700
0020  41 56 41 31 5f 46 57 31  30 31 62 30 31 5f 46 57   AVA1_FW1 01b01_FW
0030  44 61 74 65 5f 31 32 5f  4d 61 72 5f 32 30 31 35   Date_12_ Mar_2015
0040  5f 43 53 5f 33 31 38 31  30 34 31 37 0a 00 00 00   _CS_3181 0417....
0050  00 00 00 00 00 00 00 00  00 00                     ........ ..
```

### Sample Packet Capture of Confirm Message for User-set HFID
```
No.     Time           Source                Destination           Protocol      Length Info
      2 0.001705505    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     MEDIAXTREAM   90     Get Parameter confirmation

Frame 2: 90 bytes on wire (720 bits), 90 bytes captured (720 bits) on interface eth0, id 0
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
        Parameter: small-bedroom
            Octets per Element: 1
            Number of Elements: 64
            Value: small-bedroom

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 5d   L....... .......]
0010  a0 00 00 00 1f 84 02 01  40 00 73 6d 61 6c 6c 2d   ........ @.small-
0020  62 65 64 72 6f 6f 6d 00  00 00 00 00 00 00 00 00   bedroom. ........
0030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0040  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0050  00 00 00 00 00 00 00 00  00 00                     ........ ..
```
