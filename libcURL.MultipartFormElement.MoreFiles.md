# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).MoreFiles
## Property Declaration
```vbnet
 Dim MoreFiles As MultipartFormElement
```

## Remarks
If the element contains several file parts then this method returns the first extra file. Use the [NextElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.NextElement) property of the returned `MultipartFormElement` to iterate over the file list.