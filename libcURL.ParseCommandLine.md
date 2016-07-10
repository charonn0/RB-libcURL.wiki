#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ParseCommandLine

##Method Signature
```vbnet
 Protected Sub ParseCommandLine(cURLCommandLine As String, Client As libcURL.cURLClient)
 Protected Function ParseCommandLine(cURLCommandLine As String, Client As libcURL.cURLClient) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLCommandLine|String|The [curl command line](http://curl.haxx.se/docs/manpage.html) to parse|
|Client|[`cURLClient`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient)|The `cURLClient` whose options will be set according to the command line|

##Return value
The version of this method that returns a value will return `True` if the entire command line was parsed without error, otherwise returns False. The version that does not return a value will raise an exception on parse error.

##Remarks
Parses a curl command line and sets the corresponding options on the passed instance of cURLClient. Only those command line options which directly correspond to a libcURL API call are supported. Options which are implemented by curl but not libcURL (for example, `--limit-rate`) are not supported and will cause the parse operation to fail.

If you specify the URL in the command line then you may pass the empty string as the URL parameter to the Get, Head, Put, Post, and Perform methods of the cURLClient instance. An empty string tells the cURLClient to re-use the most recently specified URL.

Before parsing, all previously set options for the cURLClient instance will be [reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Reset) to their default values.

##Example
This example parses the curl command line `curl -L -H "X-Test-Header: testvalue" https://www.example.com/` then performs the transfer:

```vbnet
  Dim c As New cURLClient
  If Not libcURL.ParseCommandLine("curl -k -L -H ""X-Test-Header: testvalue"" https://www.example.com/", c) Then
    MsgBox("Error while parsing command line")
  End If
  
  If Not c.Get("") Then Raise New libcURL.cURLException(c.EasyItem)
  Dim data As String = c.GetDownloadedData
```

This example uses the version that raises an exception to give more details about a failure:

```vbnet
  Try
    libcURL.ParseCommandLine(CmdLine.Text, Self.Client)
  Catch Err
    Call MsgBox(Err.Message, 16, "Unable to parse!")
    Return
  End Try
  If Not c.Get("") Then Raise New libcURL.cURLException(c.EasyItem)
  Dim data As String = c.GetDownloadedData

```
##See also
* The [`--libcurl`](http://curl.haxx.se/docs/manpage.html#--libcurl) command line argument in the cURL documentation.