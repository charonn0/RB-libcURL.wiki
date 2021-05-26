## Remarks
This table lists the various curl command line options and their equivalents in this libcurl binding. Not all command line options have equivalents, and not all features of libcurl can be expressed in terms of a command line.

|Command line option|Binding equivalent|Comment|
|-----------|------------|-------|
|`--abstract-unix-socket`|`EasyHandle.SetOption(libcURL.Opts.ABSTRACT_UNIX_SOCKET, "/tmp/foo.sock")`| | 
|`--alt-svc`|N/A|Application-defined behavior.| 
|`--anyauth`, `--basic`, `--digest`|cURLManager.HTTPAuthenticationMethod|TBD| 
|`-a`, `--append`|`SetOption(libcURL.Opts.APPEND, True)`|TBD| 
|`--aws-sigv4`|`SetOption(libcURL.Opts.AWS_SIGV4, "provider1:provider2")`|TBD| 
|`--cacert`, `--capath`|EasyHandle.CA_ListFile|TBD| 
|`--cert-status`|`SetOption(libcURL.Opts.SSL_VERIFYSTATUS, True)`|TBD| 
|`--cert-type`|`SetOption(libcURL.Opts.SSLCERTTYPE, "PEM")`|TBD| 
|`-E`, `--cert`|`SetOption(libcURL.Opts.SSLCERT, ClientCertFile)`|TBD| 
|`--ciphers`|`SetOption(libcURL.Opts.SSL_CIPHER_LIST, "TLSv1")`|TBD| 
|`--compressed-ssh`|`SetOption(libcURL.Opts.SSH_COMPRESSION, True)`|TBD| 
|`--compressed`|EasyHandle.HTTPCompression|TBD| 
|`-K`, `--config`|N/A|Application-defined behavior.| 
|`--connect-timeout`|EasyHandle.ConnectionTimeout|TBD| 
|`--connect-to`|TBD|TBD| 
|`-C`, `--continue-at`|TBD|TBD| 
|`-c`, `--cookie-jar`|CookieEngine|TBD| 
|`-b`, `--cookie`|CookieEngine|TBD| 
|`--create-dirs`|N/A|Application-defined behavior.| 
|`--create-file-mode`|`SetOption(libcURL.Opts.NEW_FILE_PERMS, &o744)`|TBD| 
|`--crlf`|N/A|Application-defined behavior.| 
|`--crlfile`|`SetOption(libcURL.Opts.CRLFILE, theFile)`|TBD| 
|`--curves`|`SetOption(libcURL.Opts.SSL_EC_CURVES, "X25519:P-521")`|TBD| 
|`--data-ascii`, `--data-binary`, `--data-raw`, `--data-urlencode`, `-d`, `--data`|Various|Uploaded data can be supplied in a number of ways.| 
|`--delegation`|TBD|TBD| 
|`--disable-eprt`|`SetOption(libcURL.Opts.FTP_USE_EPRT, False)`|TBD| 
|`--disable-epsv`|`SetOption(libcURL.Opts.FTP_USE_EPSV, False)`|TBD| 
|`-q`, `--disable`|N/A|Application-defined behavior.| 
|`--disallow-username-in-url`|N/A|Application-defined behavior.| 
|`--dns-interface`|`SetOption(libcURL.Opts.DNS_INTERFACE, "eth0")`|TBD| 
|`--dns-ipv4-addr`|`SetOption(libcURL.Opts.DNS_LOCAL_IP4, "192.168.0.14")`|TBD| 
|`--dns-ipv6-addr`|`SetOption(libcURL.Opts.DNS_LOCAL_IP6, "fe80::a9ff:fe46:b619")`|TBD| 
|`--dns-servers`|`SetOption(libcURL.Opts.DNS_SERVERS, "192.168.1.100:53,192.168.1.101")`|TBD| 
|`--doh-cert-status`|TBD|TBD| 
|`--doh-insecure`|TBD|TBD| 
|`--doh-url`|TBD|TBD| 
|`-D`, `--dump-header`|N/A|Application-defined behavior.| 
|`--egd-file`|`SetOption(libcURL.Opts.EGDSOCKET, "/var/egd.socket")`|TBD| 
|`--engine`|libcURL.SetSSLBackend|TBD| 
|`--etag-compare`|N/A|Application-defined behavior.|
|`--etag-save`|N/A|Application-defined behavior.|
|`--expect100-timeout`|`SetOption(libcURL.Opts.EXPECT_100_TIMEOUT_MS, 3000)`|TBD| 
|`--fail-early`|N/A|Application-defined behavior.| 
|`--fail-with-body`|N/A|Application-defined behavior.| 
|`-f`, `--fail`|EasyHandle.FailOnServerError|TBD| 
|`--false-start`|`SetOption(libcURL.Opts.SSL_FALSESTART, True)`|TBD| 
|`--form-string`, `-F`, `--form`|cURLClient.Post, EasyHandle.SetFormData|TBD| 
|`--ftp-account`|`SetOption(libcURL.Opts.FTP_ACCOUNT, "human-resources")`|TBD| 
|`--ftp-alternative-to-user`|`SetOption(libcURL.Opts.FTP_ALTERNATIVE_TO_USER, "two users")`|TBD| 
|`--ftp-create-dirs`|`SetOption(libcURL.Opts.FTP_CREATE_MISSING_DIRS, True)`|TBD|
|`--ftp-method`|EasyHandle.CWDMethod|TBD| 
|`--ftp-pasv`|N/A|Default behavior.| 
|`-P`, `--ftp-port`|`SetOption(libcURL.Opts.FTPPORT, "-")`|TBD| 
|`--ftp-pret`|`SetOption(libcURL.Opts.FTP_USE_PRET, True)`|TBD| 
|`--ftp-skip-pasv-ip`|`SetOption(libcURL.Opts.FTP_SKIP_PASV_IP, True)`|TBD| 
|`--ftp-ssl-ccc-mode`, `--ftp-ssl-ccc`|`SetOption(libcURL.Opts.FTP_SSL_CCC, 2)`|TBD| 
|`--ftp-ssl-control`|EasyHandle.ConnectionType|TBD| 
|`-G`, `--get`|cURLManager.SetRequestMethod|TBD| 
|`-g, --globoff`|N/A|Application-defined behavior.| 
|`--happy-eyeballs-timeout-ms`|`SetOption(libcURL.Opts.HAPPY_EYEBALLS_TIMEOUT_MS, 300)`|TBD| 
|`--haproxy-protocol`|`SetOption(libcURL.Opts.HAPROXYPROTOCOL, True)`|TBD| 
|`-I`, `--head`|cURLClient.Head|TBD| 
|`-H`, `--header`|cURLManager.RequestHeaders|TBD| 
|`-h`, `--help`|N/A|Application-defined behavior.| 
|`--hostpubmd5`|`SetOption(libcURL.Opts.SSH_HOST_PUBLIC_KEY_MD5, theHash)`|TBD| 
|`--hsts`|N/A|Application-defined behavior.| 
|`--http0.9`, `-0`, `--http1.0`, `--http1.1`, `--http2-prior-knowledge`, `--http2`, `--http3`|HTTPVersion|TBD| 
|`--ignore-content-length`|N/A|Application-defined behavior.| 
|`-i`, `--include`|`SetOption(libcURL.Opts.HEADER, True)`|TBD| 
|`-k`, `--insecure`|Secure|TBD| 
|`--interface`|NetworkInterface|TBD| 
|`-4`, `--ipv4`, `-6`, `--ipv6`|IPVersion|TBD| 
|`-j`, `--junk-session-cookies`|CookieEngine|TBD| 
|`--keepalive-time`|TBD|TBD| 
|`--key-type`|TBD|TBD| 
|`--key`|TBD|TBD| 
|`--krb`|TBD|TBD| 
|`--libcurl`|N/A|Application-defined behavior.| 
|`--limit-rate`|TBD|TBD| 
|`-l`, `--list-only`|TBD|TBD| 
|`--local-port`|TBD|TBD| 
|`--location-trusted`|TBD|TBD| 
|`-L`, `--location`|FollowRedirects|TBD| 
|`--login-options`|TBD|TBD| 
|`--mail-auth`|TBD|TBD| 
|`--mail-from`|TBD|TBD| 
|`--mail-rcpt-allowfails`|TBD|TBD| 
|`--mail-rcpt`|TBD|TBD| 
|`-M`, `--manual`|N/A|Application-defined behavior.| 
|`--max-filesize`|TBD|TBD| 
|`--max-redirs`|TBD|TBD| 
|`-m`, `--max-time`|TBD|TBD| 
|`--metalink`|N/A|Application-defined behavior.| 
|`--negotiate`|TBD|TBD| 
|`--netrc-file`|TBD|TBD| 
|`--netrc-optional`|TBD|TBD| 
|`-n`, `--netrc`|TBD|TBD| 
|`-:`, `--next`|MultiHandle|See multiple file download example.| 
|`--no-alpn`|TBD|TBD| 
|`-N`, `--no-buffer`|N/A|Application-defined behavior.| 
|`--no-keepalive`|TBD|TBD| 
|`--no-npn`|TBD|TBD| 
|`--no-progress-meter`|TBD|TBD| 
|`--no-sessionid`|TBD|TBD| 
|`--noproxy`|TBD|TBD| 
|`--ntlm-wb`|TBD|TBD| 
|`--ntlm`|TBD|TBD| 
|`--oauth2-bearer`|TBD|TBD| 
|`--output-dir`|TBD|TBD| 
|`-o`, `--output`|N/A|Application-defined behavior.| 
|`--parallel-immediate`|TBD|TBD| 
|`--parallel-max`|TBD|TBD| 
|`-Z`, `--parallel`|TBD|TBD| 
|`--pass`|TBD|TBD| 
|`--path-as-is`|TBD|TBD| 
|`--pinnedpubkey`|TBD|TBD| 
|`--post301`, `--post302`, `--post303`|HTTPPreserveMethod|TBD| 
|`--preproxy`|TBD|TBD| 
|`-#`, `--progress-bar`|N/A|Application-defined behavior.| 
|`--proto-default`|`SetOption(libcURL.Opts.DEFAULT_PROTOCOL, "https")`|TBD| 
|`--proto-redir`|`SetOption(libcURL.Opts.REDIR_PROTOCOLS, libcURL.Protocols.HTTPS)`|TBD| 
|`--proto`|`SetOption(libcURL.Opts.PROTOCOLS, libcURL.Protocols.HTTPS)`|TBD| 
|`--proxy-anyauth`, `--proxy-basic`, `--proxy-digest`, `--proxy-negotiate`, `--proxy-ntlm`|ProxyEngine.SetAuthMethods|TBD| 
|`--proxy-cacert`, `--proxy-capath`|ProxyEngine.CA_ListFile|TBD| 
|`--proxy-cert-type`|TBD|TBD| 
|`--proxy-cert`|TBD|TBD| 
|`--proxy-ciphers`|TBD|TBD| 
|`--proxy-crlfile`|TBD|TBD| 
|`--proxy-header`|ProxyEngine.SetProxyHeader|TBD| 
|`--proxy-insecure`|ProxyEngine.Secure|TBD| 
|`--proxy-key-type`|TBD|TBD| 
|`--proxy-key`|TBD|TBD| 
|`--proxy-pass`|TBD|TBD| 
|`--proxy-pinnedpubkey`|TBD|TBD| 
|`--proxy-service-name`|TBD|TBD| 
|`--proxy-ssl-allow-beast`|TBD|TBD| 
|`--proxy-ssl-auto-client-cert`|TBD|TBD| 
|`--proxy-tls13-ciphers`|TBD|TBD| 
|`--proxy-tlsauthtype`|TBD|TBD| 
|`--proxy-tlspassword`|TBD|TBD| 
|`--proxy-tlsuser`|TBD|TBD| 
|`--proxy-tlsv1`|TBD|TBD| 
|`-U`, `--proxy-user`|ProxyEngine.Username|TBD| 
|`-x`, `--proxy`|ProxyEngine.Address|TBD| 
|`--proxy1.0`|TBD|TBD| 
|`-p`, `--proxytunnel`|TBD|TBD| 
|`--pubkey`|TBD|TBD| 
|`-Q`, `--quote`|`SetOption(libcURL.Opts.QUOTE, ListOfCmds)`|TBD| 
|`--random-file`|TBD|TBD| 
|`-r`, `--range`|`SetOption(libcURL.Opts.RANGE, "0-199")`|TBD| 
|`--raw`|TBD|TBD| 
|`-e`, `--referer`|AutoReferer|TBD| 
|`-J`, `--remote-header-name`|TBD|TBD| 
|`--remote-name-all`|N/A|Application-defined behavior.| 
|`-O`, `--remote-name`|N/A|Application-defined behavior.| 
|`-R`, `--remote-time`|TBD|TBD| 
|`--request-target`|TBD|TBD| 
|`-X`, `--request`|cURLManager.SetRequestMethod|TBD| 
|`--resolve`|TBD|TBD| 
|`--retry-all-errors`, `--retry-connrefused`, `--retry-delay`, `--retry-max-time`, `--retry`|N/A|Application-defined behavior.| 
|`--sasl-authzid`|TBD|TBD| 
|`--sasl-ir`|TBD|TBD| 
|`--service-name`|TBD|TBD| 
|`-S`, `--show-error`|N/A|Application-defined behavior.| 
|`-s`, `--silent`|N/A|Application-defined behavior.| 
|`--socks4`, `--socks4a`, `--socks5`|ProxyEngine.Type|TBD| 
|`--socks5-basic`, `--socks5-gssapi-nec`, `--socks5-gssapi`|ProxyEngine.SetAuthMethods|TBD| 
|`--socks5-gssapi-service`|TBD|TBD| 
|`--socks5-hostname`|TBD|TBD| 
|`-Y`, `--speed-limit`|TBD|TBD| 
|`-y`, `--speed-time`|TBD|TBD| 
|`--ssl-allow-beast`|TBD|TBD| 
|`--ssl-auto-client-cert`|TBD|TBD| 
|`--ssl-no-revoke`|TBD|TBD| 
|`--ssl-reqd`, `--ssl`, `-2`, `--sslv2`, `-3`, `--sslv3`|ConnectionType|TBD| 
|`--ssl-revoke-best-effort`|TBD|TBD| 
|`--stderr`|N/A|Application-defined behavior.| 
|`--styled-output`|N/A|Application-defined behavior.| 
|`--suppress-connect-headers`|N/A|Application-defined behavior.| 
|`--tcp-fastopen`|`SetOption(libcURL.Opts.TCP_FASTOPEN, True)`|TBD| 
|`--tcp-nodelay`|`SetOption(libcURL.Opts.TCP_NODELAY, True)`|TBD| 
|`-t`, `--telnet-option`|TBD|TBD| 
|`--tftp-blksize`|TBD|TBD| 
|`--tftp-no-options`|TBD|TBD| 
|`-z`, `--time-cond`|TBD|TBD| 
|`--tls-max`|TBD|TBD| 
|`--tls13-ciphers`|TBD|TBD| 
|`--tlsauthtype`|TBD|TBD| 
|`--tlspassword`|TBD|TBD| 
|`--tlsuser`|TBD|TBD| 
|`--tlsv1.0`, `--tlsv1.1`, `--tlsv1.2`, `--tlsv1.3`, `-1`, `--tlsv1`|SSLVersion|TBD| 
|`--tr-encoding`|TBD|TBD| 
|`--trace-ascii`, `--trace-time`, `--trace`|N/A|Application-defined behavior.| 
|`--unix-socket`|TBD|TBD| 
|`-T`, `--upload-file`|cURLClient.Put|TBD| 
|`--url`|URL|TBD| 
|`-B`, `--use-ascii`|TBD|TBD| 
|`-A`, `--user-agent`|UserAgent|TBD| 
|`-u`, `--user`|Username; cURLManager.Username|TBD| 
|`-v`, `--verbose`|Verbose|TBD| 
|`-V`, `--version`|libcURL.Version|TBD| 
|`-w`, `--write-out`|N/A|Application-defined behavior.| 
|`--xattr`|N/A|Application-defined behavior.| 