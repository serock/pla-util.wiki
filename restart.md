The `restart` command restarts an adapter.

## Request Payload
The request payload used to restart an adapter is:
```
         04          08          12  ...  46
02 20 a0 00 00 00 1f 84 01 01 00 00 00 00 00
```

## Response Payload
The expected response payload is provided below.

```
         04          08          12  ...  46
02 21 a0 00 00 00 1f 84 01 00 00 00  ...  00
```
