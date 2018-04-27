# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ConnectionType

## Enum Declaration
```vbnet
Protected Enum ConnectionType
  NoSSL
  AttemptSSL
  SSLControlConnectionOnly
  SSLForceAll
```

## Remarks
Used in the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) class to control the use of opportunistic SSL/TLS.

|ConnectionType|Comment|
|--------------|-------|
|`NoSSL`|Let libcURL decide (default)|
|`AttemptSSL`|Attempt using SSL, proceed without it if unavailable|
|`SSLControlConnectionOnly`|Force FTP control connections to use SSL|
|`SSLForceAll`|Force all connections to use SSL|

## See also
* [EasyHandle.ConnectionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionType)