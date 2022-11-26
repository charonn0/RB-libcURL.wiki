# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).SerializePart

## Event Signature
```realbasic
 Event Function SerializePart(Data As MemoryBlock, Length As Integer) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|MemoryBlock|A pointer to the serialized form data.|
|Length|Integer|The length, in bytes, of the `Data`.|

## Return value
The number of bytes successfully consumed, which should be equal to the number of bytes provided.

## Remarks
This event handles the [curl_formget_callback](https://curl.haxx.se/libcurl/c/curl_formget.html) callback if `Nil` is passed to the [Serialize(Writeable)](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Serialize) method. This event will be raised one or more times depending on the size of the form.
