The `get-discover-list` command retrieves the discovered station list and discovered network list of a power line adapter.

## Sample Usage
```
$ pla-util get-discover-list
Number of stations: 1
Station 1:
  MAC Address:         c4:12:f5:ad:62:ea
  TEI:                 70
  Same Network:        YES
  SNID:                10
  CCo:                 YES
  PCo:                 NO
  Backup CCo:          NO
  Signal Level:        -10 dB < SL <= 0 dB
Number of Networks: 0
```

## Request Message <sup>[1]</sup>
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x88e1`) |
| MMV | 14 | 1 | Management Message Version (`0x01`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0x0014`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME PAD | 19 &ndash; 59 | 41 | MME padding (`0x00` &hellip; `0x00`) |

### Sample Packet Capture of Request Message
```
No.     Time           Source                Destination           Protocol    Length Info
      1 0.504442250    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     HOMEPLUGAV  60     Get Discover List request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Homeplug AV (0x88e1)
HomePlug AV Protocol
    Management Message Version: 1.1 (1)
    Management Message Type: Get Discover List request (0x0014)
        000. .... .... .... = Three MSBs: Station -- Central Coordinator (0)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 88 e1 01 14   ......L. ........
0010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

## Confirm Message <sup>[1]</sup>
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x88e1`) |
| MMV | 14 | 1 | Management Message Version (`0x01`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0x0015`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | &ndash; | &ndash; | Management Message Entry |

### MME Details <sup>[2]</sup>
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| NumStation | 19 | 1 | Number of STAs discovered (=M) |
| StationInfo[1] | 20 | 12 | Information about the first STA discovered |
| &vellip; | | | |
| StationInfo[M] | &ndash; | 12 | Information about the last STA discovered |
| NumNetwork | &ndash; | 1 | Number of networks discovered (=N) |
| NetworkInfo[1] | &ndash; | 1 | Information about the first network discovered |
| &vellip; | | | |
| NetworkInfo[N] | &ndash; | 1 | Information about the last network discovered |

#### Station Info <sup>[3]</sup>
| Field | Octet Number | Field Size (Octets) | Bits (LSB&nbsp;0) | Definition |
| --- | :---: | :---: | :---: | --- |
| MACAddr | 0 &ndash; 5 | 6 | | MAC address of discovered STA |
| TEI | 6 | 1 | | TEI of discovered STA |
| SameNetwork | 7 | 1 | | `0x00` : Discovered STA in different network<br />`0x01` : Discovered STA in same network |
| Access | 8 | 4 bits | 7 &ndash; 4 | `0b0000` : In-home network<br />`0b0001` : Access network |
| SNID | 8 | 4 bits | 3 &ndash; 0 | Short Network Identifier |
| Reserved | 9 | 1 bit | 0 | Reserved |
| CCo Capability | 9 | 2 bits | 2 &ndash; 1 | `0b00` : Level-0<br />`0b01` : Level-1<br />`0b10` : Level-2<br />`0b11` : Level-3 |
| Proxy Networking Capability | 9 | 1 bit | 3 | `0b0` : Not supported<br />`0b1` : Supported |
| Backup CCo Capability | 9 | 1 bit | 4 | Reserved |
| CCo Status | 9 | 1 bit | 5 | `0b0` : STA is not CCo<br />`0b1` : STA is CCo |
| PCo Status | 9 | 1 bit | 6 | `0b0` : STA is not a PCo<br />`0b1` : STA is a PCo |
| Backup CCo Status | 9 | 1 bit | 7 | `0b0` : STA is not a Backup CCo<br />`0b1` : STA is a Backup CCo |
| Signal Level | 10 | 1 | | `0x00` : Unavailable<br />`0x01` : -10 dB < level <= 0 dB<br />`0x02` : -15 dB < level <= -10 dB<br />&vellip;<br />`0x0e` : -75 dB < level <= -70 dB<br />`0x0f` : level <= -75 dB |
| Average BLE Mant | 11 | 5 bits | 7 &ndash; 3 | Average Bit Loading Estimate Mantissa |
| Average BLE Exp | 11 | 3 bits | 2 &ndash; 0 | Average Bit Loading Estimate Exponent |

#### Network Info <sup>[4]</sup>
| Field | Octet Number | Field Size (Octets) | Bits (LSB&nbsp;0) | Definition |
| --- | :---: | :---: | :---: | --- |
| NID | 0 &ndash; 6 | 7 | | Network Identifier |
| Access | 7 | 4 bits | 7 &ndash; 4 | `0b0000` : In-home network<br />`0b0001` : Access network |
| SNID | 7 | 4 bits | 3 &ndash; 0 | Short Network Identifier |
| HM | 8 | 1 | | Hybrid Mode<br />`0x00` : AV Only Mode<br />`0x01` : Shared CSMA Hybrid Mode<br />`0x02` : Fully Hybrid Mode<br />`0x03` : Hybrid Delimiters, frame lengths incompatible with HomePlug 1.0 |
| NumSlots | 9 | 1 | | Number of Beacon Slots<br />`0x00` : One beacon slot<br />`0x01` : Two beacon slots<br />&vellip;<br />`0x07` : Eight beacon slots |
| CoordinatingStatus | 10 | 1 | | CCo Coordinating Status<br />`0x00` : Unknown<br />`0x01` : Non-Coordinating Network<br />`0x02` : Coordinating, Group status unknown<br />`0x03` : Coordinating Network in the same Group as this CCo<br />`0x04` : Coordinating Network not in the same Group as this CCo |
| Offset | 11 &ndash; 12 | 2 | | Offset between Beacon Region of discovered network and Beacon Region of STA's network<br />`0x0000` : zero or in same Group<br />`0x0001` : one AllocationTimeUnit<br />&vellip; |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol    Length Info
      2 0.504730178    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     HOMEPLUGAV  60     Get Discover List confirmation

Frame 2: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Homeplug AV (0x88e1)
HomePlug AV Protocol
    Management Message Version: 1.1 (1)
    Management Message Type: Get Discover List confirmation (0x0015)
        000. .... .... .... = Three MSBs: Station -- Central Coordinator (0)
        .... .... .... ..01 = Two LSBs: confirmation (1)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Number of Stations Discovered: 1
        Station 1
            MAC Address: c4:12:f5:03:04:06
            Terminal Equipment Identifier: 70
            Same Network: yes (1)
            0000 .... = Network Type: In-home (0)
            .... 1010 = Short Network Identifier: 10
            0... .... = Backup Central Coordinator: no (0)
            .0.. .... = Proxy Coordinator: no (0)
            ..1. .... = Central Coordinator: yes (1)
            ...1 .... = Backup Central Coordinator Capability: yes (1)
            .... 1... = Proxy Coordinator Capability: yes (1)
            .... .01. = Central Coordinator Capability: QoS and TDMA in uncoordinated mode only (1)
            .... ...0 = Reserved: 0
            Signal Level: > -10 dB, but <= 0 dB (1)
            Average Bit Loading Estimate: 198 bits per microsecond
                1000 1... = Mantissa: 17
                .... .110 = Exponent: 6
        Number of Networks Discovered: 0

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 88 e1 01 15   L....... ........
0010  00 00 00 01 c4 12 f5 03  04 06 46 01 0a 3a 01 8e   ........ ..F..:..
0020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
0030  00 00 00 00 00 00 00 00  00 00 00 00               ........ ....
```

---

<sup>[1]</sup> (2014). *HomePlug AV Specification Version 2.1*. (pp. 647&ndash;650, 656). Retrieved from <https://docbox.etsi.org/Reference/homeplug_av21/homeplug_av21_specification_final_public.pdf>.

<sup>[2]</sup> (2014). *HomePlug AV Specification Version 2.1*. (p. 670).

<sup>[3]</sup> (2014). *HomePlug AV Specification Version 2.1*. (p. 232, pp. 294&ndash;295, pp. 309&ndash;310, pp. 671&ndash;672).

<sup>[4]</sup> (2014). *HomePlug AV Specification Version 2.1*. (p. 673).