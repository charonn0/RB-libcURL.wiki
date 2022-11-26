# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart).Constructor

## Method Signature
```realbasic
 Protected Sub Constructor(ItemStruct As Ptr, Owner As libcURL.MIMEMessage)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ItemStruct|Ptr|A pointer to the MIME structure|
|Owner|MIMEMessage|The message that owns the structure|

## Remarks
Generally, you should not construct instances of this class. Use the value returned from [MIMEMessage.GetElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.GetElement) or [MIMEMessagePart.NextPart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.NextPart) instead.