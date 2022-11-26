# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).Constructor

## Method Signature
```realbasic
 Protected Sub Constructor(ItemStruct As Ptr, Owner As libcURL.MultipartForm)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ItemStruct|Ptr|A pointer to the form element structure|
|Owner|MultipartForm|The form that owns the structure|

## Remarks
Generally, you should not construct instances of this class. Use the value returned from [MultipartForm.GetElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.GetElement), [MultipartFormElement.NextElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.NextElement), or [MultipartFormElement.MoreFiles](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.MoreFiles) instead.