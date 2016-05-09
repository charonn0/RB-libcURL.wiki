##Remarks
libcURL can be used to enumerate a remote directory over FTP. To do so, use the [FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard) class and handle the [QueueFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.QueueFile) event. By Returning `True` from this event you can skip the download operation while still getting the remote filename, permissions, and directory/file status.

This example is a console application that prints the name of every file and directory in a remote FTP directory:

```vbnet
Class App
Inherits ConsoleApplication
		Function Run(args() as String) As Integer
		  Dim w As New libcURL.Protocols.FTPWildCard
		  AddHandler w.QueueFile, WeakAddressOf QueueFileHandler
		  Dim c As New cURLClient(w)
		  If Not c.Get("ftp://ftp.example.com/public/*") Then Raise New libcURL.cURLException(w)
		  For i As Integer = 0 To UBound(mList)
		    Print(mList(i))
		  Next
		End Function

		Private Function QueueFileHandler(Sender As libcURL.Protocols.FTPWildCard, RemoteName As String, ByRef LocalFile As FolderItem, IsDirectory As Boolean, UnixPerms As Permissions) As Boolean
		  mList.Append(RemoteName)
		  Return True ' skip the download
		End Function

		Private mList() As String
End Class

```