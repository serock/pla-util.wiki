The `reset` command resets the adapter's settings to the factory defaults.

## Request Payload
The request payload used to reset an adapter is:
```
         04          08          12  ...  46
02 54 a0 00 00 00 1f 84 01 01 00 00 00 00 00
```

## Response Payload
The expected response payload is provided below.

```
         04          08          12  ...  46
02 55 a0 00 00 00 1f 84 01 00 00 00  ...  00
```
