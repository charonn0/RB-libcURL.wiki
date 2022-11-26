# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).HeaderOriginType

## Enumeration
```realbasic
Protected Enum HeaderOriginType
  Header=1
  Trailer=2
  Connect=4
  Intermediate_1XX=8
  Pseudo=16
  Any=31
```

## Remarks
Used by the [ResponseHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeader) and [ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine) classes to indicate where a header originated.
