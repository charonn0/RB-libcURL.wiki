# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).Contents
## Property Declaration
```realbasic
 Dim Contents As String
```

## Remarks
If the form element's [Type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.Type) is `FormElementType.String` or `FormElementType.MemoryBlock`, then this property will return a copy of the form element's contents. If the `Type` is `FormElementType.File` then this property returns the path to the file being used. Otherwise, this property returns an empty string.