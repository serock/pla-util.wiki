The `check-nmk` command compares the Network Membership Key (NMK) generated from a pass phrase to the NMK retrieved from the connected adapter.
The pass phrase entered by the user can have up to 64 ASCII characters where the allowed set of characters corresponds to ASCII codes 32 through 127.

The length of the NMK is 16 bytes (128 bits).
A single request retrieves the NMK.

##Request Payload
The request payload used to retrieve the NMK is:
```
         04          08          12  ...  46
02 5c a0 00 00 00 1f 84 02 24 00 00  ...  00
```
##Response Payload
There is one response returned for the request.
The response payload returns the NMK in bytes 13 through 28.

```
         04          08          12          16          20          24          28          32  ...  46
02 5d a0 00 00 00 1f 84 02 01 10 00 ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## 00 00 00 00  ...  00
```

###Example
If bytes 13 through 28 in the response payload were

```
50 d3 e4 93 3f 85 5b 70 40 78 4d f8 15 aa 8d b7
```

then the NMK would be `50d3e4933f855b7040784df815aa8db7`.
