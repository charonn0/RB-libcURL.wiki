# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart).SubPart
## Property Declaration
```realbasic
 Dim SubPart As MIMEMessage
```

## Remarks
If the part contains a subordinate message then this property returns a reference to the sub-message, otherwise it returns `Nil`.

## See also
* [MIMEMessage.AddElement(String, MIMEMessage, ListPtr)](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.AddElement#addelementstring-libcurlmimemessage-libcurllistptr)