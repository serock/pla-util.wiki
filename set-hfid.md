The `set-hfid` command sets the user Human Friendly Identifier (HFID).

## Request Payload
The request payload provides the HFID starting at byte 15.
The HFID is padded with zeroes to a length of 64 bytes.
```
         04          08          12          16  ...  78
02 58 a0 00 00 00 1f 84 02 25 00 01 40 00 ## ##  ...  ##
```

## Response Payload
The expected response payload is provided below.

```
         04          08          12  ...  46
02 59 a0 00 00 00 1f 84 02 00 00 00  ...  00
```
