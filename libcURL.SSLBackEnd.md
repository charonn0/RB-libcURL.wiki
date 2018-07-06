# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).SSLBackEnd

## Enum Declaration
```vbnet
Protected Enum SSLBackEnd
  None=0
  OpenSSL=1
  GNUTLS=2
  NSS=3
  GSKit=5
  PolarSSL=6
  WolfSSL=7
  SChannel=8
  DarwinSSL=9
  AXTLS=10
  MBEDTLS=11
```


## Remarks
Used in the [EnumSSLBackEnds](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EnumSSLBackEnds) and [SetSSLBackEnd](https://github.com/charonn0/RB-libcURL/wiki/libcURL.SetSSLBackEnd) methods to indicate the available or requested SSL backend.
