# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).SSLVersion

## Enum Declaration
```vbnet
Protected Enum SSLVersion
  Default
  TLSv1
  TLSv1_0
  TLSv1_1
  TLSv1_2
  TLSv1_3
  SSLv2
  SSLv3
```

## Remarks
Used in the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) class to control the use of SSL/TLS.

### SSLVersion enum members

|SSLVersion|Comment|
|----|-------|
|`Default`|Let libcURL decide which SSL version to use.|
|`TLSv1`|TLS version 1.x|
|`TLSv1_0`|TLS version 1.0 only (libcURL >=7.34.0)|
|`TLSv1_1`|TLS version 1.1 only (libcURL >=7.34.0)|
|`TLSv1_2`|TLS version 1.2 only (libcURL >=7.34.0)|
|`TLSv1_3`|TLS version 1.3 only (libcURL >=7.52.0)|
|`SSLv2`|SSL version 2.x|
|`SSLv3`|SSL version 3.x|