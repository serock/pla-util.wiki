The `set-nmk` command generates a Network Membership Key (NMK) from a pass phrase.
The pass phrase can have between 24 and 64 ASCII characters from the set of characters corresponding to ASCII codes 32 through 127.

The length of the NMK is 16 bytes (128 bits).

The NMK is generated from the pass phrase using the algorithm provided in the *HomePlug Green PHY Specification Release Version 1.1.1*.

##Request Payload
The NMK is provided in bytes 10 through 25 of the request payload:
```
         04          08          12          16          20          24          28  ...  46
02 18 a0 00 00 00 1f 84 01 ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## 00 01 00  ...  00
```

##Response Payload
The expected response payload is provided below.

```
         04          08          12  ...  46
02 19 a0 00 00 00 1f 84 01 00 00 00  ...  00
```
