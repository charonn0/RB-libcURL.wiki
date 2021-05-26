## Remarks
This table lists the various curl command line options and their equivalents in this libcurl binding. Not all command line options have equivalents, and not all features of libcurl can be expressed in terms of a command line.

|Command line option|Binding equivalent|
|-----------|------------|
|`--abstract-unix-socket`|`SetOption(libcURL.Opts.ABSTRACT_UNIX_SOCKET, "/tmp/foo.sock")`| | 
|`--alt-svc`|N/A|Application-defined behavior.| 
|`--anyauth`, `--basic`, `--digest`|cURLManager.HTTPAuthenticationMethod|
|`-a`, `--append`|`SetOption(libcURL.Opts.APPEND, True)`|
|`--aws-sigv4`|`SetOption(libcURL.Opts.AWS_SIGV4, "provider1:provider2")`|
|`--cacert`, `--capath`|EasyHandle.CA_ListFile|
|`--cert-status`|`SetOption(libcURL.Opts.SSL_VERIFYSTATUS, True)`|
|`--cert-type`|`SetOption(libcURL.Opts.SSLCERTTYPE, "PEM")`|
|`-E`, `--cert`|`SetOption(libcURL.Opts.SSLCERT, ClientCertFile)`|
|`--ciphers`|`SetOption(libcURL.Opts.SSL_CIPHER_LIST, "TLSv1")`|
|`--compressed-ssh`|`SetOption(libcURL.Opts.SSH_COMPRESSION, True)`|
|`--compressed`|EasyHandle.HTTPCompression|
|`-K`, `--config`|N/A|Application-defined behavior.| 
|`--connect-timeout`|EasyHandle.ConnectionTimeout|
|`--connect-to`|TBD|
|`-C`, `--continue-at`|TBD|
|`-c`, `--cookie-jar`|CookieEngine|
|`-b`, `--cookie`|CookieEngine|
|`--create-dirs`|N/A|Application-defined behavior.| 
|`--create-file-mode`|`SetOption(libcURL.Opts.NEW_FILE_PERMS, &o744)`|
|`--crlf`|N/A|Application-defined behavior.| 
|`--crlfile`|`SetOption(libcURL.Opts.CRLFILE, theFile)`|
|`--curves`|`SetOption(libcURL.Opts.SSL_EC_CURVES, "X25519:P-521")`|
|`--data-ascii`, `--data-binary`, `--data-raw`, `--data-urlencode`, `-d`, `--data`|Various|Uploaded data can be supplied in a number of ways.| 
|`--delegation`|TBD|
|`--disable-eprt`|`SetOption(libcURL.Opts.FTP_USE_EPRT, False)`|
|`--disable-epsv`|`SetOption(libcURL.Opts.FTP_USE_EPSV, False)`|
|`-q`, `--disable`|N/A|Application-defined behavior.| 
|`--disallow-username-in-url`|N/A|Application-defined behavior.| 
|`--dns-interface`|`SetOption(libcURL.Opts.DNS_INTERFACE, "eth0")`|
|`--dns-ipv4-addr`|`SetOption(libcURL.Opts.DNS_LOCAL_IP4, "192.168.0.14")`|
|`--dns-ipv6-addr`|`SetOption(libcURL.Opts.DNS_LOCAL_IP6, "fe80::a9ff:fe46:b619")`|
|`--dns-servers`|`SetOption(libcURL.Opts.DNS_SERVERS, "192.168.1.100:53,192.168.1.101")`|
|`--doh-cert-status`|TBD|
|`--doh-insecure`|TBD|
|`--doh-url`|TBD|
|`-D`, `--dump-header`|N/A|Application-defined behavior.| 
|`--egd-file`|`SetOption(libcURL.Opts.EGDSOCKET, "/var/egd.socket")`|
|`--engine`|libcURL.SetSSLBackend|
|`--etag-compare`|N/A|Application-defined behavior.|
|`--etag-save`|N/A|Application-defined behavior.|
|`--expect100-timeout`|`SetOption(libcURL.Opts.EXPECT_100_TIMEOUT_MS, 3000)`|
|`--fail-early`|N/A|Application-defined behavior.| 
|`--fail-with-body`|N/A|Application-defined behavior.| 
|`-f`, `--fail`|EasyHandle.FailOnServerError|
|`--false-start`|`SetOption(libcURL.Opts.SSL_FALSESTART, True)`|
|`--form-string`, `-F`, `--form`|cURLClient.Post, EasyHandle.SetFormData|
|`--ftp-account`|`SetOption(libcURL.Opts.FTP_ACCOUNT, "human-resources")`|
|`--ftp-alternative-to-user`|`SetOption(libcURL.Opts.FTP_ALTERNATIVE_TO_USER, "two users")`|
|`--ftp-create-dirs`|`SetOption(libcURL.Opts.FTP_CREATE_MISSING_DIRS, True)`|TBD|
|`--ftp-method`|EasyHandle.CWDMethod|
|`--ftp-pasv`|N/A|Default behavior.| 
|`-P`, `--ftp-port`|`SetOption(libcURL.Opts.FTPPORT, "-")`|
|`--ftp-pret`|`SetOption(libcURL.Opts.FTP_USE_PRET, True)`|
|`--ftp-skip-pasv-ip`|`SetOption(libcURL.Opts.FTP_SKIP_PASV_IP, True)`|
|`--ftp-ssl-ccc-mode`, `--ftp-ssl-ccc`|`SetOption(libcURL.Opts.FTP_SSL_CCC, 2)`|
|`-G`, `--get`|cURLManager.SetRequestMethod|
|`-g, --globoff`|N/A|Application-defined behavior.| 
|`--happy-eyeballs-timeout-ms`|`SetOption(libcURL.Opts.HAPPY_EYEBALLS_TIMEOUT_MS, 300)`|
|`--haproxy-protocol`|`SetOption(libcURL.Opts.HAPROXYPROTOCOL, True)`|
|`-I`, `--head`|cURLClient.Head|
|`-H`, `--header`|cURLManager.RequestHeaders|
|`-h`, `--help`|N/A|Application-defined behavior.| 
|`--hostpubmd5`|`SetOption(libcURL.Opts.SSH_HOST_PUBLIC_KEY_MD5, theHash)`|
|`--hsts`|N/A|Application-defined behavior.| 
|`--http0.9`, `-0`, `--http1.0`, `--http1.1`, `--http2-prior-knowledge`, `--http2`, `--http3`|HTTPVersion|
|`--ignore-content-length`|N/A|Application-defined behavior.| 
|`-i`, `--include`|`SetOption(libcURL.Opts.HEADER, True)`|
|`-k`, `--insecure`|EasyHandle.Secure|
|`--interface`|EasyHandle.NetworkInterface|
|`-4`, `--ipv4`, `-6`, `--ipv6`|IPVersion|
|`-j`, `--junk-session-cookies`|CookieEngine|
|`--keepalive-time`|`SetOption(libcURL.Opts.TCP_KEEPALIVE, True)` and `SetOption(libcURL.Opts.TCP_KEEPINTVL, 60)`|
|`--key-type`|`SetOption(libcURL.Opts.SSLKEYTYPE, "PEM")`|
|`--key`|TBD|
|`--krb`|`SetOption(libcURL.Opts.KRBLEVEL, "private")`|
|`--libcurl`|N/A|Application-defined behavior.| 
|`--limit-rate`|N/A|Application-defined behavior.| 
|`-l`, `--list-only`|`SetOption(libcURL.Opts.DIRLISTONLY, True)`|
|`--local-port`|TBD|
|`--location-trusted`|TBD|
|`-L`, `--location`|FollowRedirects|
|`--login-options`|TBD|
|`--mail-auth`|TBD|
|`--mail-from`|TBD|
|`--mail-rcpt-allowfails`|TBD|
|`--mail-rcpt`|TBD|
|`-M`, `--manual`|N/A|Application-defined behavior.| 
|`--max-filesize`|TBD|
|`--max-redirs`|TBD|
|`-m`, `--max-time`|TBD|
|`--metalink`|N/A|Application-defined behavior.| 
|`--negotiate`|TBD|
|`--netrc-file`|TBD|
|`--netrc-optional`|TBD|
|`-n`, `--netrc`|TBD|
|`-:`, `--next`|MultiHandle|See multiple file download example.| 
|`--no-alpn`|TBD|
|`-N`, `--no-buffer`|N/A|Application-defined behavior.| 
|`--no-keepalive`|TBD|
|`--no-npn`|TBD|
|`--no-progress-meter`|TBD|
|`--no-sessionid`|TBD|
|`--noproxy`|TBD|
|`--ntlm-wb`|TBD|
|`--ntlm`|TBD|
|`--oauth2-bearer`|TBD|
|`--output-dir`|TBD|
|`-o`, `--output`|N/A|Application-defined behavior.| 
|`--parallel-immediate`|TBD|
|`--parallel-max`|TBD|
|`-Z`, `--parallel`|TBD|
|`--pass`|TBD|
|`--path-as-is`|TBD|
|`--pinnedpubkey`|TBD|
|`--post301`, `--post302`, `--post303`|HTTPPreserveMethod|
|`--preproxy`|TBD|
|`-#`, `--progress-bar`|N/A|Application-defined behavior.| 
|`--proto-default`|`SetOption(libcURL.Opts.DEFAULT_PROTOCOL, "https")`|
|`--proto-redir`|`SetOption(libcURL.Opts.REDIR_PROTOCOLS, libcURL.Protocols.HTTPS)`|
|`--proto`|`SetOption(libcURL.Opts.PROTOCOLS, libcURL.Protocols.HTTPS)`|
|`--proxy-anyauth`, `--proxy-basic`, `--proxy-digest`, `--proxy-negotiate`, `--proxy-ntlm`|ProxyEngine.SetAuthMethods|
|`--proxy-cacert`, `--proxy-capath`|ProxyEngine.CA_ListFile|
|`--proxy-cert-type`|TBD|
|`--proxy-cert`|TBD|
|`--proxy-ciphers`|TBD|
|`--proxy-crlfile`|TBD|
|`--proxy-header`|ProxyEngine.SetProxyHeader|
|`--proxy-insecure`|ProxyEngine.Secure|
|`--proxy-key-type`|TBD|
|`--proxy-key`|TBD|
|`--proxy-pass`|TBD|
|`--proxy-pinnedpubkey`|TBD|
|`--proxy-service-name`|TBD|
|`--proxy-ssl-allow-beast`|TBD|
|`--proxy-ssl-auto-client-cert`|TBD|
|`--proxy-tls13-ciphers`|TBD|
|`--proxy-tlsauthtype`|TBD|
|`--proxy-tlspassword`|TBD|
|`--proxy-tlsuser`|TBD|
|`--proxy-tlsv1`|TBD|
|`-U`, `--proxy-user`|ProxyEngine.Username|
|`-x`, `--proxy`|ProxyEngine.Address|
|`--proxy1.0`|TBD|
|`-p`, `--proxytunnel`|TBD|
|`--pubkey`|TBD|
|`-Q`, `--quote`|`SetOption(libcURL.Opts.QUOTE, ListOfCmds)`|
|`--random-file`|TBD|
|`-r`, `--range`|`SetOption(libcURL.Opts.RANGE, "0-199")`|
|`--raw`|TBD|
|`-e`, `--referer`|AutoReferer|
|`-J`, `--remote-header-name`|TBD|
|`--remote-name-all`|N/A|Application-defined behavior.| 
|`-O`, `--remote-name`|N/A|Application-defined behavior.| 
|`-R`, `--remote-time`|TBD|
|`--request-target`|TBD|
|`-X`, `--request`|cURLManager.SetRequestMethod|
|`--resolve`|TBD|
|`--retry-all-errors`, `--retry-connrefused`, `--retry-delay`, `--retry-max-time`, `--retry`|N/A|Application-defined behavior.| 
|`--sasl-authzid`|TBD|
|`--sasl-ir`|TBD|
|`--service-name`|TBD|
|`-S`, `--show-error`|N/A|Application-defined behavior.| 
|`-s`, `--silent`|N/A|Application-defined behavior.| 
|`--socks4`, `--socks4a`, `--socks5`|ProxyEngine.Type|
|`--socks5-basic`, `--socks5-gssapi-nec`, `--socks5-gssapi`|ProxyEngine.SetAuthMethods|
|`--socks5-gssapi-service`|TBD|
|`--socks5-hostname`|TBD|
|`-Y`, `--speed-limit`|TBD|
|`-y`, `--speed-time`|TBD|
|`--ssl-allow-beast`|TBD|
|`--ssl-auto-client-cert`|TBD|
|`--ssl-no-revoke`|TBD|
|`--ssl-reqd`, `--ssl`, `-2`, `--sslv2`, `-3`, `--sslv3`, `--ftp-ssl-control`|EasyHandle.ConnectionType|
|`--ssl-revoke-best-effort`|TBD|
|`--stderr`|N/A|Application-defined behavior.| 
|`--styled-output`|N/A|Application-defined behavior.| 
|`--suppress-connect-headers`|N/A|Application-defined behavior.| 
|`--tcp-fastopen`|`SetOption(libcURL.Opts.TCP_FASTOPEN, True)`|
|`--tcp-nodelay`|`SetOption(libcURL.Opts.TCP_NODELAY, True)`|
|`-t`, `--telnet-option`|TBD|
|`--tftp-blksize`|TBD|
|`--tftp-no-options`|TBD|
|`-z`, `--time-cond`|TBD|
|`--tls-max`|TBD|
|`--tls13-ciphers`|TBD|
|`--tlsauthtype`|TBD|
|`--tlspassword`|TBD|
|`--tlsuser`|TBD|
|`--tlsv1.0`, `--tlsv1.1`, `--tlsv1.2`, `--tlsv1.3`, `-1`, `--tlsv1`|SSLVersion|
|`--tr-encoding`|TBD|
|`--trace-ascii`, `--trace-time`, `--trace`|N/A|Application-defined behavior.| 
|`--unix-socket`|TBD|
|`-T`, `--upload-file`|cURLClient.Put|
|`--url`|URL|
|`-B`, `--use-ascii`|TBD|
|`-A`, `--user-agent`|UserAgent|
|`-u`, `--user`|Username; cURLManager.Username|
|`-v`, `--verbose`|Verbose|
|`-V`, `--version`|libcURL.Version|
|`-w`, `--write-out`|N/A|Application-defined behavior.| 
|`--xattr`|N/A|Application-defined behavior.| 