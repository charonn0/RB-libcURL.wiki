# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage).Constructor

## Method Signature
```realbasic
 Sub Constructor(Owner As libcURL.EasyHandle, Optional FromDict As Dictionary)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Owner|EasyHandle|The EasyHandle to which this form belongs.|
|FromDict|Dictionary|Optional. If specified then the MIMEMessage will be populated with the contents of the Dictionary.|


## Remarks
Initializes an empty MIME message, optionally pre-filling it with items from a Dictionary. The Dictionary can contain only String and FolderItem values.
