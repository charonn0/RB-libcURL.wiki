# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URLParser](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser).Hostname

## Property Declaration
```realbasic
 Dim Hostname As String
```

## Remarks
Gets and sets the domain name or IP address of the URL. IPv6 addresses must be enclosed in square brackets.

### International Domain Names
IDNs can be _**set**_ beginning in libcURL 8.3.0, and will be converted into their Punycode equivalents. To set an IDN without having it Punycoded, use the [SetPartContent](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.SetPartContent) method.

IDNs can be _**get**_ beginning in libcURL 7.88.0, and will be converted into their Punycode equivalents. To retrieve the IDN instead of the Punycode, use the [GetPartContent](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.GetPartContent) method.