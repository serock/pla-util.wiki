The `discover` command returns a list of power line adapters.

## Sample Usage
```
$ pla-util discover
c4:12:f5:03:04:05 via MII1 interface, HFID: small-bedroom
c4:12:f5:03:04:06 via PLC interface, HFID: computer-room
```

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address (typically, `ff:ff:ff:ff:ff:ff`) |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x01`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa070`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | 19 &ndash; 38 | 20 | Management Message Entry |
| MME PAD | 39 &ndash; 59 | 21 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x01`) |
| Sig | 23 &ndash; 38 | 16 | Gigle Signature<br />(`0xa3 0x97 0xa2 0x55 0x53 0xbe 0xf1 0xfc 0xf9 0x79 0x6b 0x52 0x14 0x13 0xe9 0xe2`) |

### Sample Packet Capture of Request Message
```
No.     Time           Source                Destination           Protocol Length Info
      1 0.000000000    4c:ed:fb:00:01:02     ff:ff:ff:ff:ff:ff     0x8912   60     Ethernet II

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: ff:ff:ff:ff:ff:ff
    Destination: ff:ff:ff:ff:ff:ff
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 0170a00000001f8401a397a25553bef1fcf9796b521413e9e20000000000000000000000…
    [Length: 46]

0000  ff ff ff ff ff ff 4c ed  fb 00 01 02 89 12 01 70   ......L. .......p
0010  a0 00 00 00 1f 84 01 a3  97 a2 55 53 be f1 fc f9   ........ ..US....
0020  79 6b 52 14 13 e9 e2 00  00 00 00 00 00 00 00 00   ykR..... ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

## Confirm Message
One confirm is returned from each adapter, unless the adapter is
* in power saving mode, or
* in a different network; that is, the adapter has a different Network Membership Key (NMK).

| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa071`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | &ndash; | 6 &ndash; 70 | Management Message Entry |
| MME PAD | &ndash; | 0 &ndash; 35 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x01`) |
| Interface | 23 | 1 | `0x00` : MII0<br />`0x01` : MII1<br />`0x02` : PLC<br />`0x03` : PLC<br />`0x04` : SDR | 
| Len | 24 | 1 | Length of HFID |
| User-set HFID | &ndash; | 0 &ndash; 64 | User-set Human Friendly Identifier |

### Sample Packet Captures of Confirm Messages
```
No.     Time           Source                Destination           Protocol Length Info
      2 0.001705505    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     0x8912   60     Ethernet II

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 0271a00000001f8401010d736d616c6c2d626564726f6f6d000000000000000000000000…
    [Length: 46]

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 71   L....... .......q
0010  a0 00 00 00 1f 84 01 01  0d 73 6d 61 6c 6c 2d 62   ........ .small-b
0020  65 64 72 6f 6f 6d 00 00  00 00 00 00 00 00 00 00   edroom.. ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

```
No.     Time           Source                Destination           Protocol Length Info
      3 0.003109117    c4:12:f5:03:04:06     4c:ed:fb:00:01:02     0x8912   60     Ethernet II

Frame 3: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:06, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:06
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 0271a00000001f8401020d636f6d70757465562d726f6f6d000000000000000000000000…
    [Length: 46]

0000  4c ed fb 00 01 02 c4 12  f5 03 04 06 89 12 02 71   L....... .......q
0010  a0 00 00 00 1f 84 01 02  0d 63 6f 6d 70 75 74 65   ........ .compute
0020  56 2d 72 6f 6f 6d 00 00  00 00 00 00 00 00 00 00   r-room.. ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```