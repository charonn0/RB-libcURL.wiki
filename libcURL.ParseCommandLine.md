#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ParseCommandLine

##Method Signature
```vbnet
 Protected Function ParseCommandLine(cURLCommandLine As String, Client As libcURL.cURLClient) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLCommandLine|String|The [curl command line](http://curl.haxx.se/docs/manpage.html) to parse|
|Client|[`cURLClient`](https://github.com/charonn0/RB-libcURL/wiki/cURLClient)|The `cURLClient` whose options will be set according to the command line|

##Return value
Returns `True` if the entire command line was parsed without error, otherwise returns False.

##Remarks
Parses a curl command line and sets the corresponding options on the passed instance of cURLClient.

##See also
* The [`--libcurl`](http://curl.haxx.se/docs/manpage.html#--libcurl) command line argument in the cURL documentation.