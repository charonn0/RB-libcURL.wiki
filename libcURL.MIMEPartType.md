# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).MIMEPartType

## Enum Declaration
```vbnet
Protected Enum MIMEPartType
    None
    Data
    File
    Callback
    Multipart
```


## Remarks
Used in the [MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart) class to indicate the [type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Type) of the message part.

### Types
|Name|Comment|
|----|-------|
|None|Not specified.|
|Data|A string.|
|File|A FolderItem pointing to a file for upload.|
|Callback|A `Readable` stream for upload.|
|Multipart|A nested MIMEMessage.|

## See also
* [MIMEMessage.AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.AddElement)