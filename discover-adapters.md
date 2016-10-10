The `discover-adapters` command returns a list of power adapters.

##Request Payload
The request payload is sent to the broadcast MAC address, `ff:ff:ff:ff:ff:ff`.
The request payload used to discover adapters is:
```
         04          08          12          16          20          24          28  ...  46
01 70 a0 00 00 00 1f 84 01 a3 97 a2 55 53 be f1 fc f9 79 6b 52 14 13 e9 e2 00 00 00       00
```
##Response Payload
One response is returned from each adapter, unless the adapter is
* in power saving mode, or
* in a different network; that is, the adapter has a different Network Membership Key (NMK).

Byte 10 in the response payload identifies the network interface by which the adapter was accessed:

Network Interface | Byte Value
--- | ---
Ethernet (MII1) | 1
Power Line (PLC) | 2

Byte 11 is the length of the user Human Friendly Identifier (HFID). The maximum length is 64 bytes.

The user HFID starts at byte 12.

```
         04          08          12  ...
02 71 a0 00 00 00 1f 84 01 ## ## ##  ...
```

###Example
The example response payload is provided below.

```
         04          08          12          16          20          24          28          32          36          40          44          48          52          56          60
02 71 a0 00 00 00 1f 84 01 01 32 44 48 50 37 30 30 41 56 41 31 5f 46 57 31 30 31 62 30 31 5f 46 57 44 61 74 65 5f 31 32 5f 4d 61 72 5f 32 30 31 35 5f 43 53 5f 33 31 38 31 30 34 31 37
                                  D  H  P  7  0  0  A  V  A  1  _  F  W  1  0  1  B  0  1  _  F  W  D  a  t  e  _  1  2  _  M  a  r  _  2  0  1  5  _  C  S  _  3  1  8  1  0  4  1  7
```
