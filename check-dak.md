The `check-dak` command compares the Device Access Key (DAK) generated from a PLC passphrase to the DAK retrieved from an adapter.
The PLC passphrase is printed on the back of each DHP-700AV adapter.
The passphrase is labeled "PLC PWD" and is 19 characters long, with 4 groups of 4 letters separated by hyphens (e.g., `ABCD-EFGH-IJKL-MNOP`).
A DAK is generated from a passphrase using the algorithm provided in section 7.10.7.1 of the *HomePlug AV Specification Version 2.1*.

The length of the DAK is 16 bytes (128 bits).
Four different requests retrieve the complete DAK, with each request retrieving 4 octets of the DAK.

## Sample Usage
```
$ pla-util check-dak BARK-MEOW-OINK-ROAR
Device Access Key matches
```

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa05c`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | 19 &ndash; 23 | 5 | Management Message Entry |
| MME PAD | 24 &ndash; 59 | 36 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details for Request Message 1
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x02`) |
| Unknown | 23 | 1 | Unknown (`0x09`) |

### MME Details for Request Message 2
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x03`) |
| Unknown | 23 | 1 | Unknown (`0x0a`) |

### MME Details for Request Message 3
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x04`) |
| Unknown | 23 | 1 | Unknown (`0x0b`) |

### MME Details for Request Message 4
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x05`) |
| Unknown | 23 | 1 | Unknown (`0x0c`) |

### Sample Packet Capture of Request Message 1
```
No.     Time           Source                Destination           Protocol Length Info
      1 0.504556732    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     0x8912   60     Ethernet II

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025ca00000001f8402090000000000000000000000000000000000000000000000000000…
    [Length: 46]

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 5c   ......L. .......\
0010  a0 00 00 00 1f 84 02 09  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Request Message 2
```
No.     Time           Source                Destination           Protocol Length Info
      3 0.505032154    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     0x8912   60     Ethernet II

Frame 3: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025ca00000001f84030a0000000000000000000000000000000000000000000000000000…
    [Length: 46]

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 5c   ......L. .......\
0010  a0 00 00 00 1f 84 03 0a  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Request Message 3
```
No.     Time           Source                Destination           Protocol Length Info
      5 0.505487599    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     0x8912   60     Ethernet II

Frame 5: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025ca00000001f84040b0000000000000000000000000000000000000000000000000000…
    [Length: 46]

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 5c   ......L. .......\
0010  a0 00 00 00 1f 84 04 0b  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Request Message 4
```
No.     Time           Source                Destination           Protocol Length Info
      7 0.505946797    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     0x8912   60     Ethernet II

Frame 7: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025ca00000001f84050c0000000000000000000000000000000000000000000000000000…
    [Length: 46]

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 5c   ......L. .......\
0010  a0 00 00 00 1f 84 05 0c  00 00 00 00 00 00 00 00   ........ ........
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
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`0x0000`) |
| MME | 19 &ndash; 29 | 11 | Management Message Entry |
| MME PAD | 30 &ndash; 59 | 30 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details for Confirm Message 1
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x02`) |
| ElementSize | 23 | 1 | Number of octets per element (`0x04`) |
| Length | 24 &ndash; 25 | 2 | Number of elements in Partial Device Access Key (`0x0001`) |
| PartialDAK | 26 &ndash; 29 | 4 | Partial DAK |

### MME Details for Confirm Message 2
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x03`) |
| ElementSize | 23 | 1 | Number of octets per element (`0x04`) |
| Length | 24 &ndash; 25 | 2 | Number of elements in Partial Device Access Key (`0x0001`) |
| PartialDAK | 26 &ndash; 29 | 4 | Partial DAK |

### MME Details for Confirm Message 3
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x04`) |
| ElementSize | 23 | 1 | Number of octets per element (`0x04`) |
| Length | 24 &ndash; 25 | 2 | Number of elements in Partial Device Access Key (`0x0001`) |
| PartialDAK | 26 &ndash; 29 | 4 | Partial DAK |

### MME Details for Confirm Message 4
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`001f84` &ndash; Gigle Semiconductor) |
| Unknown | 22 | 1 | Unknown (`0x05`) |
| ElementSize | 23 | 1 | Number of octets per element (`0x04`) |
| Length | 24 &ndash; 25 | 2 | Number of elements in Partial Device Access Key (`0x0001`) |
| PartialDAK | 26 &ndash; 29 | 4 | Partial DAK |

### Sample Packet Capture of Confirm Message 1
```
No.     Time           Source                Destination           Protocol Length Info
      2 0.504941921    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     0x8912   60     Ethernet II

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025da00000001f8402040100df001de60000000000000000000000000000000000000000…
    [Length: 46]

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 5d   L....... .......]
0010  a0 00 00 00 1f 84 02 04  01 00 df 00 1d e6 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Confirm Message 2
```
No.     Time           Source                Destination           Protocol Length Info
      4 0.505399469    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     0x8912   60     Ethernet II

Frame 4: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025da00000001f84030401003ffaa7bc0000000000000000000000000000000000000000…
    [Length: 46]

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 5d   L....... .......]
0010  a0 00 00 00 1f 84 03 04  01 00 3f fa a7 bc 00 00   ........ ..?.....
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Confirm Message 3
```
No.     Time           Source                Destination           Protocol Length Info
      6 0.505857166    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     0x8912   60     Ethernet II

Frame 6: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025da00000001f8404040100e972843a0000000000000000000000000000000000000000…
    [Length: 46]

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 5d   L....... .......]
0010  a0 00 00 00 1f 84 04 04  01 00 e9 72 84 3a 00 00   ........ ...r.:..
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

### Sample Packet Capture of Confirm Message 4
```
No.     Time           Source                Destination           Protocol Length Info
      8 0.506313587    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     0x8912   60     Ethernet II

Frame 8: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Data (46 bytes)
    Data: 025da00000001f84050401008849d98b0000000000000000000000000000000000000000…
    [Length: 46]

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 5d   L....... .......]
0010  a0 00 00 00 1f 84 05 04  01 00 88 49 d9 8b 00 00   ........ ...I....
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```