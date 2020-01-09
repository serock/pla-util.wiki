The `get-hfid` command retrieves a Human Friendly Identifier (HFID) from the connected adapter.
The command accepts one argument:

* `manufacturer` - return the manufacturer HFID
* `user` - return the user HFID

## Request Payload
The request payload used to retrieve the manufacturer HFID is:
```
         04          08          12  ...  46
02 5c a0 00 00 00 1f 84 02 1b 00 00  ...  00
```

The request payload used to retrieve the user HFID is:
```
         04          08          12  ...  46
02 5c a0 00 00 00 1f 84 02 25 00 00  ...  00
```
## Response Payload
The response payload returns the HFID starting at byte 13.
The HFID is padded with zeroes to a length of 64 bytes.

```
         04          08          12          16  ...  76
02 5d a0 00 00 00 1f 84 02 01 40 00 ## ## ## ##  ...  ##
```

### Example
The example response payload below includes a user HFID.

```
         04          08          12          16          20          24          28          32          36          40          44          48          52          56          60          64  ...  76
02 5d a0 00 00 00 1f 84 02 01 40 00 44 48 50 37 30 30 41 56 41 31 5f 46 57 31 30 31 62 30 31 5f 46 57 44 61 74 65 5f 31 32 5f 4d 61 72 5f 32 30 31 35 5f 43 53 5f 33 31 38 31 30 34 31 37 00 00  ...  00
                                     D  H  P  7  0  0  A  V  A  1  _  F  W  1  0  1  B  0  1  _  F  W  D  a  t  e  _  1  2  _  M  a  r  _  2  0  1  5  _  C  S  _  3  1  8  1  0  4  1  7
```