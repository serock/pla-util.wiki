The `set-hfid` command sets the user-set Human Friendly Identifier (HFID).

## Sample Usage
```
$ pla-util set-hfid small-bedroom
User HFID set
$ pla-util --pla c4:12:f5:03:04:06 set-hfid computer-room
User HFID set
```

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa058`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | 19 &ndash; 91 | 73 | Management Message Entry |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x02`) |
| HFID Type | 23 | 1 | `0x25` : User-set |
| Unknown | 24 | 1 | Unknown (`0x00`) |
| Unknown | 25 | 1 | Unknown (`0x01`) |
| Length | 26 &ndash; 27 | 2 | HFID length (`0x0040`) |
| HFID | 28 &ndash; 91 | 64 | HFID padded with NUL characters |

### Sample Packet Capture of Request Message
```
No.     Time           Source                Destination           Protocol Length Info
      1 0.000000000    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     0x8912   92     Ethernet II

Frame 1: 92 bytes on wire (736 bits), 92 bytes captured (736 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (78 bytes)
    Data: 0258a00000001f84022500014000636f6d70757465722d726f6f6d000000000000000000…
    [Length: 78]

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 58   ......L. .......X
0010  a0 00 00 00 1f 84 02 25  00 01 40 00 63 6f 6d 70   .......% ..@.comp
0020  75 74 65 72 2d 72 6f 6f  6d 00 00 00 00 00 00 00   uter-roo m.......
0030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0040  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0050  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```
## Confirm Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa059`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | 19 &ndash; 22 | 4 | Management Message Entry |
| MME PAD | 23 &ndash; 59 | 37 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x02`) |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol Length Info
      2 0.001705505    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     0x8912   60     Ethernet II

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 0259a00000001f8402000000000000000000000000000000000000000000000000000000…
    [Length: 46]

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 59   L....... .......Y
0010  a0 00 00 00 1f 84 02 00  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```