##Retrieving definitions using the DICT protocol
The [DICT](https://en.wikipedia.org/wiki/DICT) protocol is for requesting the definition of words over the Internet. 

This example performs a [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) DICT request on the calling thread for the word "antediluvian":

```vbnet
  Dim c As New cURLClient
  If Not c.Get("dict://dict.org/d:antediluvian") Then Raise New libcURL.cURLException(c.EasyItem)
  Dim definition As String = c.GetDownloadedData
```