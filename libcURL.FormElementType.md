# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormElementType

## Enum Declaration
```vbnet
Protected Enum FormElementType
  MemoryBlock
  Stream
  String
  File
  FileArray
```


## Remarks
Used in the [MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement) class to indicate the [type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.Type) of form element.

### Types
|Name|Comment|
|----|-------|
|MemoryBlock|A pointer to a Memoryblock.|
|Stream|A reference to an object which implements the `Readable` interface.|
|String|A string form element (i.e. not a file)|
|File|A FolderItem pointing to a file for upload.|
|FileArray|An [array of files](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.MoreFiles) for upload.|

## See also
* [MultipartForm.AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.AddElement)