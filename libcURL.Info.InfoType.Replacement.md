# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Info](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info).[InfoType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType).Replacement

## Property declaration
```realbasic
 Dim Replacement As InfoType
```

## Remarks
If the infotype is deprecated then this will hold a reference to another `InfoType` for the replacement infotype. If there is no replacement then this value is `Nil`.