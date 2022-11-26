# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[HTTPAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods).SetOnly

## Method Signature
```realbasic
 Sub SetOnly(AuthMethod As libcURL.CURLAUTH)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|AuthMethod|[CURLAUTH](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CURLAUTH)|The authentication method to exclusively enable.

## Remarks
A convenience method that enables only the specified authentication method; all others are disabled.