libcurl has extensive and robust support for performing two or more independent transfers simultaneously, in fact that is one of its greatest strengths. However, the cURLClient class can only handle one transfer at a time and doesn't share handles. For this reason, it is recommended that you forego using the cURLClient class if you need to accommodate large numbers of transfers.

This example downloads 3 files over HTTP. Notice how the MultiHandle class is used to manage the individual transfers (represented by the EasyHandle class):

```vbnet
  Dim transfer1 As New libcURL.EasyHandle
  Dim transfer2 As New libcURL.EasyHandle
  Dim transfer3 As New libcURL.EasyHandle
  
  ' set up first transfer
  transfer1.URL = "http://www.example.com/file1.zip"
  Dim t1 As BinaryStream = BinaryStream.Create(SpecialFolder.Desktop.Child("file1.zip"), False)
  transfer1.DownloadStream = t1
  ' second
  transfer2.URL = "http://www.example.com/file2.zip"
  Dim t2 As BinaryStream = BinaryStream.Create(SpecialFolder.Desktop.Child("file2.zip"), False)
  transfer2.DownloadStream = t2
  ' third
  transfer3.URL = "http://www.example.com/file3.zip"
  Dim t3 As BinaryStream = BinaryStream.Create(SpecialFolder.Desktop.Child("file3.zip"), False)
  transfer3.DownloadStream = t3
  
  ' add the transfers to a MultiHandle
  Dim m As New libcURL.MultiHandle
  If Not m.AddItem(transfer1) Then Raise New libcURL.cURLException(transfer1)
  If Not m.AddItem(transfer2) Then Raise New libcURL.cURLException(transfer2)
  If Not m.AddItem(transfer3) Then Raise New libcURL.cURLException(transfer3)
  
  ' perform the transfers
  Do Until Not m.PerformOnce()
    App.YieldToNextThread
  Loop
  ' clean up
  t1.Close
  t2.Close
  t3.Close

```

