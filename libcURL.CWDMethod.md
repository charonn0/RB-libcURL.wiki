# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).CWDMethod

## Enumeration
```realbasic
Protected Enum CWDMethod
  Multi=1
  None
  Single
```

## Remarks
The CWD method controls how libcURL will traverse FTP directory paths. 

|CWDMethod|Comment|
|----|-------|
|`Multi`|Default, performs separate `CWD` commands for each subdirectory. This is the least efficient but most compatible method|
|`None`|Performs all commands by passing the complete path to each command. This is the most efficient but least compatible method|
|`Single`|Performs a single `CWD` command using the complete path of the directory and then operates on the file normally. This is a middle-ground between the other two methods|

## See also
* [EasyHandle.CWDMethod](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CWDMethod)
* [CURLOPT_FTP_FILEMETHOD in the libcURL documentation](https://curl.haxx.se/libcurl/c/CURLOPT_FTP_FILEMETHOD.html)
