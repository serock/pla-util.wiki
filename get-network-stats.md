The `get-network-stats` command retrieves average PHY data rates between power line adapters.

## Sample Usage
```
$ pla-util get-network-stats
Number of stations: 1
Station 1:
  Destination Address (DA):  c4:12:f5:03:04:06
  Avg PHY Data Rate to DA:   404 Mbps
  Avg PHY Data Rate from DA: 338 Mbps
```

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa02c`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 30 | 12 | Management Message Entry |
| MME PAD | 31 &ndash; 59 | 29 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number |
| Unknown<sup>[1]</sup> | 23 | 1 | Unknown (`0x00`) |
| NID | 24 &ndash; 30 | 7 | `0x036b6695e6f2b0` : Default NID of `HomePlugAV` network password and Simple Connect security level |

### Sample Packet Capture of Request Message
```
No.     Time           Source                Destination           Protocol      Length Info
      1 0.295963352    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM   60     Network Stats request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Network Stats request (0xa02c)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Unknown: 0x00
        Network Identifier: 0x036b6695e6f2b0
            ..00 .... = Security Level: Simple Connect (0)

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 12 89 12 02 2c   ......L. .......,
0010  a0 00 00 00 1f 84 02 00  b0 f2 e6 95 66 6b 03 00   ........ ....fk..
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
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa02d`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | &ndash; | &ndash; | Management Message Entry |
| MME PAD | &ndash; | &ndash; | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number (matches request sequence number) |
| NumSTAs | 23 | 1 | Number of other STAs (N) |
| NWSTAT[1] | &ndash; | 10 | Network statistics of the first STA |
| &vellip; | | | |
| NWSTAT[N] | &ndash; | 10 | Network statistics of the last STA |

#### NWSTAT Format
| Field | Octet Number | Field Size (Octets) | Bits (LSB&nbsp;0) | Definition |
| --- | :---: | :---: | :---: | --- |
| DA | 0 &ndash; 5 | 6 | | Destination MAC Address of STA |
| TxRate | 6 | 1 | | Average PHY data rate in megabits per second to DA (least significant bits) |
| TxRate | 7 | 3 bits | 2 &ndash; 0 | Average PHY data rate in megabits per second to DA (most significant bits) |
| TxSB | 7 | 1 bit | 3 | Tx Spot Beamforming<br />`0b0` : No SB<br />`0b1` : SB |
| TxSignal | 7 | 2 bits | 5 &ndash; 4 | Tx Signal<br />`0b00` : SISO1<br />`0b01` : SISO2<br />`0b10` : MIMO<br />`0b11` : SISO_ONLY |
| TxSpec | 7 | 2 bits | 7 &ndash; 6 | Tx Specification<br />`0b00` : HPAV 1.1<br />`0b01` : HPAV 2.0<br />`0b10` : IEEE 1901<br />`0b11` : IEEE 1901 |
| RxRate | 8 | 1 | | Average PHY data rate in megabits per second from DA (least significant bits) |
| RxRate | 9 | 3 bits | 2 &ndash; 0 | Average PHY data rate in megabits per second from DA (most significant bits) |
| RxSB | 9 | 1 bit | 3 | Rx Spot Beamforming<br />`0b0` : No SB<br />`0b1` : SB |
| RxSignal | 9 | 2 bits | 5 &ndash; 4 | Rx Signal<br />`0b00` : SISO1<br />`0b01` : SISO2<br />`0b10` : MIMO<br />`0b11` : SISO_ONLY |
| RxSpec | 9 | 2 bits | 7 &ndash; 6 | Rx Specification<br />`0b00` : HPAV 1.1<br />`0b01` : HPAV 2.0<br />`0b10` : IEEE 1901<br />`0b11` : IEEE 1901 |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol      Length Info
      2 0.296379587    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     MEDIAXTREAM   60     Network Stats confirmation

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Network Stats confirmation (0xa02d)
        .... .... .... ..01 = Two LSBs: confirmation (1)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Number of Other Stations: 1
        Station 1
            Destination Address (DA): c4:12:f5:03:04:06
            01.. .... .... .... = Transmit Specification: HPAV 2.0 (1)
            ..10 .... .... .... = Transmit Signal: MIMO (2)
            .... 1... .... .... = Transmit Spot Beamforming: yes (1)
            .... .001 1001 1111 = Transmit Rate to DA: 415 Mbps
            01.. .... .... .... = Receive Specification: HPAV 2.0 (1)
            ..10 .... .... .... = Receive Signal: MIMO (2)
            .... 1... .... .... = Receive Spot Beamforming: yes (1)
            .... .001 0110 0101 = Receive Rate from DA: 357 Mbps

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 2d   L....... .......-
0010  a0 00 00 00 1f 84 02 01  c4 12 f5 03 04 06 9f 69   ........ .......i
0020  65 69 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ei...... ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

---

<sup>[1]</sup> The field appears to be unused. Any value from `0x00` through `0xff` included in a request does not affect the data returned in
a confirmation message.
