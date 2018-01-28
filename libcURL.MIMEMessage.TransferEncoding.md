# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage).TransferEncoding

## Enum Declaration
```vbnet
Public Enum TransferEncoding
    Binary
    SevenBit
    EightBit
    Base64
    QuotedPrintable
```


## Remarks
Used in the [MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart) class to indicate the encoding of the message part.

### Types
|Name|Comment|
|----|-------|
|Binary|Not encoded (default)|
|SevenBit|7-bit ASCII|
|EightBit|8-bit ASCII|
|Base64|Base64 encoded|
|QuotedPrintable|Quoted printable encoded|

## See also
* [MIMEMessage.AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.AddElement)