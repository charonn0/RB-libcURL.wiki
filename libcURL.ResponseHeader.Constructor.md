# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ResponseHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeader).Constructor

## Method Signature
```xojo
 Protected Sub Constructor(Owner As libcURL.EasyHandle, Header As curl_header)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Owner|EasyHandle|The EasyHandle whose proxy settings are to be manipulated|
|Header|curl_header|The header struct.|

## Remarks
Creates a new instance of `ResponseHeader` for the `EasyHandle` whose response headers are being queried.