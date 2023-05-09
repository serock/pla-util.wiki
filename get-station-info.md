The `get-station-info` command retrieves information about a HomePlug AV adapter, including hardware, firmware, and uptime information.

## Sample Usage
```
$ pla-util get-station-info
Chip Version:                    BCM60500_B0 (Full Id: 0x1024e17f)
Hardware Version:                0x80400001
Firmware Version:                CONCORDE 3.1.8 (svn: 10417)
ROM Version:                     14.5.63
Param Config Version (built-in): 10101
Param Config Version (NVM):      10101
Flash Model:                     GD25Q16B
HomePlug Version:                2.0
Maximum Bit Rate:                1800 Mbps
Uptime:                          10 02:14:07
Firmware Boot Message:

Version 3.1.8 (branch 0 svn 10417) - compiled on Thu Dec 11 18:00:49 CET 2014     by svcplcprod01@bcaplc-jenkins:/tmp/jenkins_duna_firepath/build/duna_B0_no_diag (-DRELEASE -DRELEASE_BCM960500  -DRELEASE_NONE)
```

## Request Message
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| ODA | 0 &ndash; 5 | 6 | Original Destination Address |
| OSA | 6 &ndash; 11 | 6 | Original Source Address |
| MTYPE | 12 &ndash; 13 | 2 | IEEE-assigned Ethertype (`0x8912`) |
| MMV | 14 | 1 | Management Message Version (`0x02`) |
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa04c`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | 19 &ndash; 22 | 4 | Management Message Entry |
| MME PAD | 23 &ndash; 59 | 37 | MME padding (`0x00` &hellip; `0x00`) |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number |

### Sample Packet Capture of Request Message
```
No.     Time           Source                Destination           Protocol    Length Info
      1 0.504595211    4c:ed:fb:00:01:02     c4:12:f5:03:04:05     MEDIAXTREAM 60     Station Info request

Frame 1: 60 bytes on wire (480 bits), 60 bytes captured (480 bits) on interface eth0, id 0
Ethernet II, Src: 4c:ed:fb:00:01:02, Dst: c4:12:f5:03:04:05
    Destination: c4:12:f5:03:04:05
    Source: 4c:ed:fb:00:01:02
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Station Info request (0xa04c)
        .... .... .... ..00 = Two LSBs: request (0)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2

0000  c4 12 f5 03 04 05 4c ed  fb 00 01 02 89 12 02 4c   ......L. .......L
0010  a0 00 00 00 1f 84 02 00  00 00 00 00 00 00 00 00   ........ ........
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
| MMTYPE | 15 &ndash; 16 | 2 | Management Message Type (`0xa04d`) |
| FMI | 17 &ndash; 18 | 2 | Fragmentation Management Information (`00:00`) |
| MME | &ndash; | &ndash; | Management Message Entry |

### MME Details
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| OUI | 19 &ndash; 21 | 3 | Organizationally Unique Identifier (`00:1f:84` &ndash; Gigle Semiconductor) |
| Seq Num | 22 | 1 | Sequence Number (matches request sequence number) |
| Chip Ver | 23 &ndash; 26 | 4 | Chip Version |
| HW Ver | 27 &ndash; 30 | 4 | Hardware Version |
| FW Rev | 31 &ndash; 34 | 4 | Firmware Revision |
| Full Id | 35 &ndash; 38 | 4 | Chip Full Id |
| ROM Ver | 35 &ndash; 36 | 2 | ROM Version |
| PC BI | 39 &ndash; 42 | 4 | Param Config Version (built-in) |
| PC NVM | 43 &ndash; 46 | 4 | Param Config Version (NVM) |
| NumUcodes | 47 | 1 | Number of uCodes (N) |
| UcodeInfo[1] | 48 &ndash; 52 | 5 | Information for first uCode |
| &vellip; | | | |
| UcodeInfo[N] | &ndash; | 5 | Information for last uCode |
| Uptime | &ndash; | 4 | Station uptime in seconds |
| FW Msg Len | &ndash; | 1 | Length of Firmware Boot Message (L) |
| FW Msg | &ndash; | L | Firmware Boot Message |
| FW Ver | &ndash; | 4 | Firmware Version |
| FW Feat | &ndash; | 4 | Firmware Features |
| Flash Mdl | &ndash; | 4 | Flash Model Id (see table below) |
| HomePlug Ver | &ndash; | 1 | HomePlug Version<br />`0x00` : 1.1<br />`0x01` : 2.0 |
| MBR | &ndash; | 1 | Max Bit Rate<br />`0x00` : 200 Mbps<br />`0x01` : 1000 Mbps<br />`0x02` : 1800 Mbps |

#### Rom Ver Format
| Field | Octet Number | Field Size (Octets) | Bits (LSB&nbsp;0) | Definition |
| --- | :---: | :---: | :---: | --- |
| ROM Ver Major | 0 &ndash; 1 | 4 bits | 15 &ndash; 12 | ROM Version &ndash; Major |
| ROM Ver Minor | 0 &ndash; 1 | 6 bits | 11 &ndash; 6 | ROM Version &ndash; Minor |
| ROM Ver Build | 0 &ndash; 1 | 6 bits | 5 &ndash; 0 | ROM Version &ndash; Build |

#### UcodeInfo Format
| Field | Octet Number | Field Size (Octets) | Definition |
| --- | :---: | :---: | --- |
| Modified | 0 | 1 | uCode Modified<br />`0x00` : No<br />`0x01` : Yes |
| Version | 1 &ndash; 4 | 4 | uCode Version |

#### FW Ver Format
| Field | Octet Number | Field Size (Octets) | Bits (LSB&nbsp;0) | Definition |
| --- | :---: | :---: | :---: | --- |
| FW Ver Build | 0 | 1 | | Firmware Version &ndash; Build |
| FW Ver Minor | 1 | 1 | | Firmware Version &ndash; Minor |
| FW Ver Major | 2 | 1 | | Firmware Version &ndash; Major |
| FW Ver Name | 3 | 3 bits | 2 &ndash; 0 | Firmware Version &ndash; Name |

## Flash Models
| Id | Flash Model |
| --- | --- |
| `0x00000000` | `UNKNOWN` |
| `0x00000001` | `DEFAULT` |
| `0x00014015` | `S25FL216K` |
| `0x001c3114` | `EN25F80` |
| `0x00bf2541` | `SST25VF016B` |
| `0x00bf254a` | `SST25VF032B` |
| `0x00bf258e` | `SST25VF080B` |
| `0x00c22014` | `MX25L8006E` |
| `0x00c22015` | `MX25L1606E` |
| `0x00c22016` | `MX25L3206E` |
| `0x00c84014` | `GD25Q80B` |
| `0x00c84015` | `GD25Q16B` |
| `0x00c84016` | `GD25Q32B` |
| `0x00ef4014` | `W25Q80BV` |
| `0x00ef4015` | `W25Q16BV` |
| `0x00ef4016` | `W25Q32BV` |
| `0x00f83215` | `FM25S16` |

### Sample Packet Capture of Confirm Message
```
No.     Time           Source                Destination           Protocol    Length Info
      2 0.505115323    c4:12:f5:03:04:05     4c:ed:fb:00:01:02     MEDIAXTREAM 330    Station Info confirmation

Frame 2: 330 bytes on wire (2640 bits), 330 bytes captured (2640 bits) on interface eth0, id 0
Ethernet II, Src: c4:12:f5:03:04:05, Dst: 4c:ed:fb:00:01:02
    Destination: 4c:ed:fb:00:01:02
    Source: c4:12:f5:03:04:05
    Type: Unknown (0x8912)
Mediaxtream Protocol
    Management Message Version: 2
    Management Message Type: Station Info confirmation (0xa04d)
        .... .... .... ..01 = Two LSBs: confirmation (1)
    Fragmentation Management Information: 00:00
        0000 .... = Number of Fragments: 0
        .... 0000 = Fragment Number: 0
        Fragmentation Message Sequence Number: 0
    Management Message Entry
        Organizationally Unique Identifier: 00:1f:84 (Gigle Semiconductor)
        Sequence Number: 2
        Chip Version: BCM60500_B0 (0x117f024e)
        Hardware Version: 0x80400001
        Firmware Revision (svn): 10417
        Chip Full ID: 0x1024e17f
        ROM Version: 14.5.63
            1110 .... .... .... = Major: 14
            .... 0001 01.. .... = Minor: 5
            .... .... ..11 1111 = Build: 63
        Param Config Version (built-in): 10101
        Param Config Version (NVM): 10101
        Number of uCodes: 10
        uCodes
            [1]
                [Name: SC]
                Modified: yes (1)
                Version: 10071
            [2]
                [Name: AGC]
                Modified: yes (1)
                Version: 9772
            [3]
                [Name: FCI]
                Modified: yes (1)
                Version: 9822
            [4]
                [Name: TX_FEC]
                Modified: yes (1)
                Version: 10183
            [5]
                [Name: RX_FEC]
                Modified: yes (1)
                Version: 10148
            [6]
                [Name: SP]
                Modified: yes (1)
                Version: 9588
            [7]
                [Name: BLK]
                Modified: yes (1)
                Version: 9302
            [8]
                [Name: DBLK]
                Modified: yes (1)
                Version: 9569
            [9]
                [Name: PREC]
                Modified: yes (1)
                Version: 10139
            [10]
                [Name: PREC2]
                Modified: yes (1)
                Version: 10139
        Uptime: 872047 seconds
        Firmware Boot Message: \nVersion 3.1.8 (branch 0 svn 10417) - compiled on Thu Dec 11 18:00:49 CET 2014     by svcplcprod01@bcaplc-jenkins:/tmp/jenkins_duna_firepath/build/duna_B0_no_diag (-DRELEASE -DRELEASE_BCM960500  -DRELEASE_NONE)\n\n\
            Firmware Boot Message Length: 213
            Value: \nVersion 3.1.8 (branch 0 svn 10417) - compiled on Thu Dec 11 18:00:49 CET 2014     by svcplcprod01@bcaplc-jenkins:/tmp/jenkins_duna_firepath/build/duna_B0_no_diag (-DRELEASE -DRELEASE_BCM960500  -DRELEASE_NONE)\n\n\n
        Firmware Version: CONCORDE 3.1.8
            .... .000 .... .... .... .... .... .... = Name: CONCORDE (0)
            .... .... 0000 0011 .... .... .... .... = Major: 3
            .... .... .... .... 0000 0001 .... .... = Minor: 1
            .... .... .... .... .... .... 0000 1000 = Build: 8
        Firmware Features: 0x00000011
        Flash Model: GD25Q16B (0x00c84015)
        HomePlug Version: 2.0 (1)
        Maximum Bit Rate: 1800 Mbps (2)

0000  4c ed fb 00 01 02 c4 12  f5 03 04 05 89 12 02 4d   L....... .......M
0010  a0 00 00 00 1f 84 02 4e  02 7f 11 01 00 40 80 b1   .......N .....@..
0020  28 00 00 7f e1 24 10 75  27 00 00 75 27 00 00 0a   (....$.u '..u'...
0030  01 57 27 00 00 01 2c 26  00 00 01 5e 26 00 00 01   .W'...,& ...^&...
0040  c7 27 00 00 01 a4 27 00  00 01 74 25 00 00 01 56   .'....'. ..t%...V
0050  24 00 00 01 61 25 00 00  01 9b 27 00 00 01 9b 27   $...a%.. ..'....'
0060  00 00 6f 4e 0d 00 d5 0a  56 65 72 73 69 6f 6e 20   ..oN.... Version 
0070  33 2e 31 2e 38 20 28 62  72 61 6e 63 68 20 30 20   3.1.8 (b ranch 0 
0080  73 76 6e 20 31 30 34 31  37 29 20 2d 20 63 6f 6d   svn 1041 7) - com
0090  70 69 6c 65 64 20 6f 6e  20 54 68 75 20 44 65 63   piled on  Thu Dec
00a0  20 31 31 20 31 38 3a 30  30 3a 34 39 20 43 45 54    11 18:0 0:49 CET
00b0  20 32 30 31 34 20 20 20  20 20 62 79 20 73 76 63    2014      by svc
00c0  70 6c 63 70 72 6f 64 30  31 40 62 63 61 70 6c 63   plcprod0 1@bcaplc
00d0  2d 6a 65 6e 6b 69 6e 73  3a 2f 74 6d 70 2f 6a 65   -jenkins :/tmp/je
00e0  6e 6b 69 6e 73 5f 64 75  6e 61 5f 66 69 72 65 70   nkins_du na_firep
00f0  61 74 68 2f 62 75 69 6c  64 2f 64 75 6e 61 5f 42   ath/buil d/duna_B
0100  30 5f 6e 6f 5f 64 69 61  67 20 28 2d 44 52 45 4c   0_no_dia g (-DREL
0110  45 41 53 45 20 2d 44 52  45 4c 45 41 53 45 5f 42   EASE -DR ELEASE_B
0120  43 4d 39 36 30 35 30 30  20 20 2d 44 52 45 4c 45   CM960500   -DRELE
0130  41 53 45 5f 4e 4f 4e 45  29 0a 0a 0a 08 01 03 00   ASE_NONE ).......
0140  11 00 00 00 15 40 c8 00  01 02                     .....@.. ..
```