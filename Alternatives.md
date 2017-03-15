## How this project compares to the alternatives

|       |CURLSMBS   |Xojo<sup>1</sup>      |RB-libcURL |
|-------|-----------|-----------|-----------|
|**License**|Proprietary|Proprietary|Open Source|
|**libcURL is linked<sup>2</sup>**|Statically|N/A|Dynamically|
|**HTTP(S)/1.0**|Yes|Yes|Yes|
|**HTTP forms (URL Encoded)**|Yes|Yes|Yes|
|**HTTP forms (Multipart Encoded)**|Yes|No|Yes|
|**Cookie management**|Yes|No|Yes|
|**SSL Certificate validation**|Yes|No|Yes|
|**Synchronous**|Yes|No<sup>3</sup>|Yes|
|**Asynchronous**|Yes|Yes|Yes|
|**Threading (cooperative)**|Yes|Yes|Yes|
|**Threading (preemptive)**|Yes|No|No|
|**HTTP decompression**|Yes|No|Yes<sup>5</sup>|
|**HTTP(S)/1.1**|Yes|No<sup>4</sup> |Yes|
|**HTTP(S)/1.1 Pipelining**|Yes|No|Yes|
|**HTTP/2**|No|No|Yes<sup>5</sup>|
|**HTTP/2 Multiplexing**|No|No|Yes<sup>5</sup>|
|**International Domain Names**|Yes|No|Yes<sup>5</sup>|
|**FTP(S)**|Yes|No|Yes|
|**SFTP**|Yes|No|Yes|
|**SMTP(S)**|Yes|Yes|Yes|
|**POP3(S)**|Yes|Yes|Yes|

### Footnotes
1. Includes "classic" and new framework Xojo socket types (HTTPSocket, HTTPSecureSocket, SMTPSocket, etc.)
2. Both static linking and dynamic linking have advantages and disadvantages, but dynamic linking means you don't have to recompile your app or wait for the plugin maintainer in order to update libcURL.
3. Applies to the new framework only.
4. The Xojo HTTPSocket is a modified HTTP/1.0 client, not a true HTTP/1.1 client.
5. Depends on a build-time decision and/or a minimum version of libcURL