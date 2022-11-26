# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLHandle

## Class Declaration
```realbasic 
 Protected Class cURLHandle
```

## Remarks
Versions of libcURL prior to 7.15.2 require that `curl_global_init` and `curl_global_cleanup` be called exactly once. Multiple calls may cause strange behavior and should be avoided. Newer versions do not have this problem, however multiple calls still ought to be avoided.

This is an abstract class that wraps these calls in the Constructor and Destructor methods.

In addition, this class provides read and write access to certain libcURL variables common to all subclasses such as the curl handle and last error values.

## Subclasses
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)
  * [FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard)
* [ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr)
* [MIMEMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage)
* [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle)
* [MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm)
* [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle)
* [URLParser](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser)

## Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Destructor)
* [Flags](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Flags)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
