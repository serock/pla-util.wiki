The `get-id-info` command retrieves identification information of a power line adapter.

## Sample Usage
```
$ pla-util get-id-info
HomePlug AV Version: 2.0
MCS:                 MIMO_WITH_BEAM_FORMING
```

## Request Message <sup>[1]</sup>
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x88e1`) |
| MMV | 14 | 1 | Management Message Version (`0x01`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0x6060`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME PAD | 19 &ndash; 59 | 41 | MME padding (`0x00` &hellip; `0x00`) |

### Sample Packet Capture of Request Message
```
No.     Time           Source                Destination           Protocol    Length Info
      1 0.504442250    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     HOMEPLUGAV  60     Get Station Identification Information request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Homeplug AV (0x88e1)
HomePlug AV Protocol
    Management Message Version: 1.1 (1)
    Management Message Type: Get Station Identification Information request (0x6060)
        011. .... .... .... = Three MSBs: Station -- Station (3)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 88 e1 01 60   ......L. .......`
0010  60 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   `....... ........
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
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0x6061`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | &ndash; | &ndash; | Management Message Entry |

### MME Details <sup>[2]</sup>
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| Green PHY Capability | 19 | 1 | Green PHY Capability<br />`0x00` : Not capable<br />`0x01` : Capable |
| Power Save Capability | 20 | 1 | Power Save Capability<br />`0x00` : Not capable<br />`0x01` : Capable |
| GP Preferred Allocation Capability | 21 | 1 | GP Preferred Allocation Capability<br />`0x00` : Not capable<br />`0x01` : Capable |
| Repeating and Routing Capability | 22 | 1 | Repeating and Routing Capability<br />`0x00` : Not capable<br />`0x01` : Capable |
| HomePlug AV Version | 23 | 1 | Version of HomePlug AV supported<br />`0x00` : HP AV 1.1<br />`0x01` : HP AV 2.0<br />`0xff` : Not HP AV |
| EFL | 24 | 1 | Extended Fields Length |
| EF | &ndash; | &ndash; | AV 2.0 Extended Fields |

#### AV 2.0 Extended Fields <sup>[3]</sup>
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| MCS | 25 | 1 | MIMO Capabilities Support<br />`0x00` : Not supported<br />`0x01` : Selection Diversity supported<br />`0x02` : MIMO with Beam Forming supported |
| EFBS | 26 | 1 | Extended Frequency Band Support<br />`0x00` : Not supported<br />`0x01` : Supported |
| IRS | 27 | 1 | Immediate Repeating Support<br />`0x00` : Not supported<br />`0x01` : Supported |
| SDS | 28 | 1 | Short Delimiter Support<br />`0x00` : Not supported<br />`0x01` : Supported |
| TX\_GIL\_MIN | 29 | 1 | Minimum Guard Interval Supported on Transmit<br />`0x00` : 5.56<br />`0x01` : 7.56<br />`0x02` : 47.12<br />`0x03` : 1.6<br />`0x04` : 2.08<br />`0x05` : 2.56<br />`0x06` : 3.92<br />`0x07` : 9.56<br />`0x08` : 11.56<br />`0x09` : 15.56<br />`0x0a` : 19.56<br />`0x0b` : 0.00<br />`0x0c` : 0.92 |
| RX\_GIL\_MIN | 30 | 1 | Minimum Guard Interval Supported on Receive<br />`0x00` : 5.56<br />`0x01` : 7.56<br />`0x02` : 47.12<br />`0x03` : 1.6<br />`0x04` : 2.08<br />`0x05` : 2.56<br />`0x06` : 3.92<br />`0x07` : 9.56<br />`0x08` : 11.56<br />`0x09` : 15.56<br />`0x0a` : 19.56<br />`0x0b` : 0.00<br />`0x0c` : 0.92 |
| MinCarrFreq | 31 &ndash; 32 | 2 | Minimum Carrier Frequency Supported<br />`0x0000` : Carrier # 0 (Central Frequency = 0 kHz)<br />`0x0001` : Carrier #1 (Central Frequency = 24.414 kHz)<br />`0x0002` : Carrier #2 (Central Frequency = 2 &times; 24.414 kHz)<br />&vellip; |
| MaxCarrFreq | 33 &ndash; 34 | 2 | Maximum Carrier Frequency Supported<br />`0x0000` : Carrier # 0 (Central Frequency = 0 kHz)<br />`0x0001` : Carrier #1 (Central Frequency = 24.414 kHz)<br />`0x0002` : Carrier #2 (Central Frequency = 2 &times; 24.414 kHz)<br />&vellip; |
| EEBTM | 35 | 1 | Encoding of Extended Broadcast Tone Mask<br />`0x00` : PN Sequence<br />`0x01` : Frame Control and ROBO Information for Diversity |
| Max\_PB\_SYM | 36 | 1 | Maximum PBs per Symbol<br />`0x00` : The maximum number of PBs that may be present in a symbol<br />`0x02` : 2 PBs<br />&vellip;<br />`0x11` : 17 PBs |
| MPA | 37 | 1 | MIMO Power Allocation<br />`0x00` : 0 dB<br />`0x01` : 0.5 dB<br />`0x02` : 1.0 dB<br />`0x03` : 1.5 dB<br />`0x04` : 2.0 dB<br />`0x05` : 2.5 dB<br /> `0x06` : 3.0 dB<br />`0x07` : 3.5 dB |
| 256FCS | 38 | 1 | 256 bit Frame Control Support<br />`0x00` : Not supported<br />`0x01` : Supported |
| VSINFO\_LEN | 39 &ndash; 40 | 2 | Vendor Specific Information Fields Length |
| VSINFO | &ndash; | &ndash; | Vendor Specific Information |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol    Length Info
      2 0.504730178    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     HOMEPLUGAV  77     Get Station Identification Information confirmation

Frame 2: 77 bytes on wire (616 bits), 77 bytes captured (616 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Homeplug AV (0x88e1)
HomePlug AV Protocol
    Management Message Version: 1.1 (1)
    Management Message Type: Get Station Identification Information confirmation (0x6061)
        011. .... .... .... = Three MSBs: Station -- Station (3)
        .... .... .... ..01 = Two LSBs: confirmation (1)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Green PHY Capability: no (0)
        Power Save Capability: yes (1)
        Green PHY Preferred Allocation Capability: no (0)
        Repeating and Routing Capability: no (0)
        HomePlug AV Station Type: HomePlug AV 2.0 station (1)
        Extended Fields Length: 49
        Extended Fields
            MIMO Capability: Beam forming (2)
            Extended Frequency Band Capability: yes (1)
            Immediate Repeating Capability: no (0)
            Short Delimiter Capability: no (0)
            Minimum Transmit Guard Interval: 0.92 (12)
            Minimum Receive Guard Interval: 0.92 (12)
            Minimum Carrier Frequency: 1.806636 MHz
            Maximum Carrier Frequency: 86.108178 MHz
            Encoding of Extended Broadcast Tone Mask: Pseudo noise sequence (0)
            Maximum PHY Blocks per Symbol: The maximum number based on physical parameters (0)
            MIMO Power Allocation: 0.0 dB (0)
            256-bit Frame Control Capability: no (0)
            Vendor-Specific Information Length: 36
            Vendor-Specific Information
                Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
                Vendor Defined: 01:08:00:10:00:20:00:40:00:60:00:80:00:c0:00:00:01:40:01:80:01:c0:01:00:…

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 88 e1 01 61   L....... .......a
0010  60 00 00 00 01 00 00 01  31 02 01 00 00 0c 0c 4a   `....... 1......J
0020  00 c7 0d 00 00 00 00 24  00 00 1f 84 01 08 00 10   .......$ ........
0030  00 20 00 40 00 60 00 80  00 c0 00 00 01 40 01 80   . .@.`.. .....@..
0040  01 c0 01 00 02 80 02 00  03 5c 03 00 04            ........ .\...
```

---

<sup>[1]</sup> (2014). *HomePlug AV Specification Version 2.1*. (pp. 647&ndash;650, 662). Retrieved from <https://docbox.etsi.org/Reference/homeplug_av21/homeplug_av21_specification_final_public.pdf>.

<sup>[2]</sup> (2014). *HomePlug AV Specification Version 2.1*. (pp. 795&ndash;796).

<sup>[3]</sup> (2014). *HomePlug AV Specification Version 2.1*. (pp. 756, 796&ndash;800).
