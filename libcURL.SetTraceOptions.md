# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).SetTraceOptions

## Method Signature
```realbasic
 Protected Sub SetTraceOptions(TraceOptions As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TraceOptions|String|The option string to use.|

## Remarks
This method is only available in libcURL 8.3.0 or newer.

The `TraceOptions` parameter is a comma-delimited list of component names. Names are case-insensitive and unrecognized names are ignored. The special name `"all"` applies to all components. Names may be prefixed with `+` or `-` to enable or disable detailed logging for a component. 

Trace options apply only to transfers where [debug logging is enabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Verbose). 

### Syntax example
This example enables extra logging from all components except TCP:

```vbnet
  libcURL.SetTraceOptions("all,-tcp")
```

## See also
* [EasyHandle.Verbose](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Verbose)
* [EasyHandle.DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DebugMessage)
* [cURLSession.DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.DebugMessage)
* [curl_global_trace](https://curl.se/libcurl/c/curl_global_trace.html) in the libcurl documentation