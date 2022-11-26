# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ProxyErrorType

## Enumeration
```realbasic
Protected Enum ProxyErrorType
  None=0
  BAD_ADDRESS_TYPE=1
  BAD_VERSION=2
  CLOSED=3
  GSSAPI=4
  GSSAPI_PERMSG=5
  GSSAPI_PROTECTION=6
  IDENTD=7
  IDENTD_DIFFER=8
  LONG_HOSTNAME=9
  LONG_PASSWD=10
  LONG_USER=11
  NO_AUTH=12
  RECV_ADDRESS=13
  RECV_AUTH=14
  RECV_CONNECT=15
  RECV_REQACK=16
  REPLY_ADDRESS_TYPE_NOT_SUPPORTED=17
  REPLY_COMMAND_NOT_SUPPORTED=18
  REPLY_CONNECTION_REFUSED=19
  REPLY_GENERAL_SERVER_FAILURE=20
  REPLY_HOST_UNREACHABLE=21
  REPLY_NETWORK_UNREACHABLE=22
  REPLY_NOT_ALLOWED=23
  REPLY_TTL_EXPIRED=24
  REPLY_UNASSIGNED=25
  REQUEST_FAILED=26
  RESOLVE_HOST=27
  SEND_AUTH=28
  SEND_CONNECT=29
  SEND_REQUEST=30
  UNKNOWN_FAIL=31
  UNKNOWN_MODE=32
  USER_REJECTED=33
```


## Remarks
Returned from the [EasyHandle.GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetInfo) method when `libcURL.Info.PROXY_ERROR` is passed as the `InfoType` parameter.

This feature was added in libcurl 7.73.0.

## See also
* [CURLINFO_PROXY_ERROR](https://curl.se/libcurl/c/CURLINFO_PROXY_ERROR.html) in the libcurl documentation.