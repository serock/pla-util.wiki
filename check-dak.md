The `check-dak` command compares the Device Access Key (DAK) generated from a plc pass phrase to the DAK retrieved from the connected adapter.
The plc pass phrase is printed on the back of each DHP-700AV adapter.
The pass phrase is labeled "PLC PWD" and is 19 characters long, having 4 groups of 4 letters separated by hyphens.
For example, `ABCD-EFGH-IJKL-MNOP`.

The length of the DAK is 16 bytes (128 bits).
Four different requests retrieve the complete DAK. Each request retrieves 4 bytes of the DAK.

## Request Payloads
The 4 request payloads used to retrieve the DAK are:
```
         04          08          12  ...  46
02 5c a0 00 00 00 1f 84 02 09 00 00  ...  00
02 5c a0 00 00 00 1f 84 03 0a 00 00  ...  00
02 5c a0 00 00 00 1f 84 04 0b 00 00  ...  00
02 5c a0 00 00 00 1f 84 05 0c 00 00  ...  00
```
## Response Payloads
One response is returned for each request.
Each response payload returns 4 bytes of the DAK in bytes 13 through 16.

```
         04          08          12          16          20  ...  46
02 5d a0 00 00 00 1f 84 02 04 01 00 ## ## ## ## 00 00 00 00  ...  00
02 5d a0 00 00 00 1f 84 03 04 01 00 ## ## ## ## 00 00 00 00  ...  00
02 5d a0 00 00 00 1f 84 04 04 01 00 ## ## ## ## 00 00 00 00  ...  00
02 5d a0 00 00 00 1f 84 05 04 01 00 ## ## ## ## 00 00 00 00  ...  00
```

### Example
If bytes 13 through 16 in the 4 response payloads were

```
04 03 02 01
08 07 06 05
0c 0b 0a 09
10 0f 0e 0d
```

then the complete DAK would be `0102030405060708090a0b0c0d0e0f10`.
