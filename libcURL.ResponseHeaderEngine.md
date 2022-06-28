# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ResponseHeaderEngine

## Class Declaration
```xojo
 Protected Class ResponseHeaderEngine
```

## Remarks
This class presents an interface to libcURL's response headers API (the "response header engine"). Each instance of `EasyHandle` has its own proxy engine. Use this class to query the response headers from the most recent transfer. 

Generally, you should not create your own instances of this class. Instead use the [ResponseHeaderEngine reference](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ResponseHeaderEngine) belonging to the EasyHandle whose response headers you want to query.

## Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine.Constructor)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine.Count)
* [GetHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine.GetHeader)
* [GetHeaders](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine.GetHeaders)
* [HasHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine.HasHeader)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine.Operator_Convert)
* [Owner](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine.Owner)

## See also
* [ResponseHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeader) class
* [cURLSession.ResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.ResponseHeaders)
