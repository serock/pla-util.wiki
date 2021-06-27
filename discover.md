The `discover` command returns a list of power adapters.

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address (`ff:ff:ff:ff:ff:ff`) |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x01`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa070`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | 19 &ndash; 38 | 20 | Management Message Entry |
| MME PAD | 39 &ndash; 59 | 21 | MME padding (`0x00 .. 0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` - Gigle Semiconductor) |
| UNKNOWN | 22 | 1 | `0x01` |
| SIG | 23 &ndash; 38 | 16 | Gigle Signature<br/>(`0xa3 0x97 0xa2 0x55 0x53 0xbe 0xf1 0xfc 0xf9 0x79 0x6b 0x52 0x14 0x13 0xe9 0xe2`) |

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

0000  ff ff ff ff ff ff 4c ed fb 00 01 02 89 12 01 70   ......L........p
0010  a0 00 00 00 1f 84 01 a3 97 a2 55 53 be f1 fc f9   ..........US....
0020  79 6b 52 14 13 e9 e2 00 00 00 00 00 00 00 00 00   ykR.............
0030  00 00 00 00 00 00 00 00 00 00 00 00               ............
```
## Response Payload
One response is returned from each adapter, unless the adapter is
* in power saving mode, or
* in a different network; that is, the adapter has a different Network Membership Key (NMK).

Byte 10 in the response payload identifies the network interface by which the adapter was accessed:

Byte Value | Network Interface
| --- | --- |
| 0 | MII0 |
| 1 | MII1 |
| 2 | PLC |
| 3 | PLC |
| 4 | SDR |

Byte 11 is the length of the user Human Friendly Identifier (HFID). The maximum length is 64 bytes.

The user HFID starts at byte 12.

```
         04          08          12  ...
02 71 a0 00 00 00 1f 84 01 ## ## ##  ...
```

### Example
An example response payload is provided below.

```
         04          08          12          16          20          24          28          32          36          40          44          48          52          56          60
02 71 a0 00 00 00 1f 84 01 01 32 44 48 50 37 30 30 41 56 41 31 5f 46 57 31 30 31 62 30 31 5f 46 57 44 61 74 65 5f 31 32 5f 4d 61 72 5f 32 30 31 35 5f 43 53 5f 33 31 38 31 30 34 31 37
                                  D  H  P  7  0  0  A  V  A  1  _  F  W  1  0  1  B  0  1  _  F  W  D  a  t  e  _  1  2  _  M  a  r  _  2  0  1  5  _  C  S  _  3  1  8  1  0  4  1  7
```
