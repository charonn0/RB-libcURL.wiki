##Remarks
The [DICT](https://en.wikipedia.org/wiki/DICT) protocol is for requesting the definition of words over the Internet. 

##Examples
###Synchronoous
This example performs a [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) DICT request on the calling thread for the word "antediluvian":

```vbnet
  Dim c As New cURLClient
  If Not c.Get("dict://dict.org/d:antediluvian") Then Raise New libcURL.cURLException(c.EasyItem)
  Dim definition As String = c.GetDownloadedData
```

###Asynchronous
This example performs an asynchronous DICT lookup request in a console application, and prints the output directly to the screen. The `Get` method accepts an optional `Writeable` object to which downloaded data should be written. Because this is a console application an event loop must be supplied for the asynchronous transfers to run on:

```vbnet
  Dim curl As New cURLClient
  curl.Get("dict://dict.org/d:antediluvian", stdout)
  Do
    App.DoEvents() ' async transfers require an event loop!
  Loop Until curl.IsTransferComplete
  
  If curl.LastError <> 0 Then
    Print("curl error: " + Str(curl.LastError))
  End If
```