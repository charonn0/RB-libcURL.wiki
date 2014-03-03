# Function [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).curlRead

##Method Signature
    Private Function curlRead(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer

##Notes
Do not call this method.

This method is called only by [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback). Raises the [cURLItem.DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DataNeeded) event.
