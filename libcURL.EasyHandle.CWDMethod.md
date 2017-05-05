# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).CWDMethod

## Property Declaration
```vbnet
 Dim CWDMethod As libcURL.CWDMethod
```

## Remarks
The CWD method is how libcURL will traverse FTP directory paths. 

### libcURL.CWDMethod enum members

|Name|Comment|
|----|-------|
|`CWDMethod.Multi`|Default, performs separate `CWD` commands for each subdirectory. This is the least efficient but most compatible method|
|`CWDMethod.None`|Performs all commands by passing the complete path to each command. This is the most efficient but least compatible method|
|`CWDMethod.Single`|Performs a single `CWD` command using the complete path of the directory and then operates on the file normally. This is a middle-ground between the other two methods|

## See also
* [CURLOPT_FTP_FILEMETHOD in the libcURL documentation](https://curl.haxx.se/libcurl/c/CURLOPT_FTP_FILEMETHOD.html)
