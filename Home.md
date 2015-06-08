##Introduction
If you have ever tried to incorporate libcURL into a REALbasic or Xojo application, you probably had a problem with getting libcURL to run under RB/Xojo's cooperative threading model. libcURL expects a true preemptive thread with all associated OS-level thread facilities, and the only thread in a RB/Xojo thread that qualifies is the main thread. The practical upshot being that using libcURL in RB/Xojo meant that the entire application stopped for the duration of the transfer. This project solves this problem by providing an event-driven and cooperatively threaded wrapper around libcURL.

**RB-libcURL** provides REALbasic and Xojo [bindings](http://en.wikipedia.org/wiki/Language_binding) for [libcURL](http://curl.haxx.se/libcurl/c/libcurl.html). RB-libcURL is designed and tested on Windows 7 against [curl-7.40.0-devel-mingw32](http://curl.haxx.se/gknw.net/7.40.0/dist-w32/curl-7.40.0-devel-mingw32.zip) and associated security and compression libraries ([more platforms)](http://curl.haxx.se/download.html). The minimum supported libcURL version is [7.15.2](https://github.com/charonn0/RB-libcURL/wiki/libcURL.IsAvailable). 

It is strongly recommended that you familiarize yourself with [libcURL](http://curl.haxx.se/libcurl/c/libcurl-tutorial.html), as this project preserves the semantics of libcURL's API in its object-oriented, Xojo-flavored API. 

##Features
* Use any protocol supported by libcURL.
* Run transfers [on a Xojo thread](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce) or [on the main event loop](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform).
* [Stream-oriented](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Perform) to minimize memory use, using Xojo's built-in [Readable](http://docs.xojo.com/index.php/Readable) and [Writeable](http://docs.xojo.com/index.php/Writeable) interfaces.
* Written purely in Xojo, no plugins required.
* Synchronous and asynchronous transfers (any protocol).

##Synopsis
Each libcURL handle or handle equivalent is managed by its own class. These handle-managing classes all descend from a common ancestor, the abstract [`cURLHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle) class.

libcURL uses several different handle types or equivalents, each of which has an associated object class:
* A [`curl_easy`](http://curl.haxx.se/libcurl/c/libcurl-easy.html) handle represents a persistent collection of sockets, caches, and options which together will be used when libcURL is told to perform a transfer. It is represented by the [`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) class.
* A [`curl_multi`](http://curl.haxx.se/libcurl/c/libcurl-multi.html) handle represents a set of one or more `curl_easy` handles whose transfers will be performed simultaneously. It is represented by the [`MultiHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) class.
* A [`curl_share`](http://curl.haxx.se/libcurl/c/libcurl-share.html) handle represents a set of one or more `curl_easy` handles that will share SSL session data, DNS caches, and/or HTTP cookies. It is represented by the [`ShareHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle) class. `ShareHandle` is a subclass of `MultiHandle`], meaning shared `EasyHandle` items will also be performed together.
* An [`slist`](http://curl.haxx.se/libcurl/c/curl_slist_append.html) points to the first element in a linked list of string values. It is represented by the [`ListPtr`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr) class.
* A [`form`](http://curl.haxx.se/libcurl/c/curl_formadd.html) represents an HTML form which libcURL transfer as a `multipart/form-data`-encoded form. It is represented by the [`MultipartForm`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm) class.

Every transfer is associated with a `curl_easy` handle; these handles are represented by the [`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) class. 

After creating a new `EasyHandle` instance, you can set various options for the handle by calling the [`SetOption`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) method with the desired [cURL option number](http://curl.haxx.se/libcurl/c/curl_easy_setopt.html) and its new value. 

Once all the desired options have been set (e.g. URL, port, cookies, etc.) you are ready to begin the transfer. Depending on your specific requirements, you can do it in one of several ways. 

You may call [`EasyHandle.Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Perform) directly. However, this is a blocking call; not merely asynchronous: the entire application _halts_ for the duration of the transfer. As such, it is useful only in single-threaded console applications.

To perform one or more transfers in a non-halting manner use the `MultiHandle` class. The `MultiHandle` class represents a `curl_multi` handle (AKA a "stack"). [Add](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddItem) the `EasyHandle` to the multi stack and then call [`MultiHandle.Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform) (or [`MultiHandle.PerformOnce`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce) on a RB/Xojo thread.)

The [`cURLClient`](https://github.com/charonn0/RB-libcURL/wiki/cURLClient) class provides a simplified interface and is recommended for most transfers.

##Examples
* [HTTP GET](https://github.com/charonn0/RB-libcURL/wiki/HTTP-GET-Example)
* [HTTP HEAD](https://github.com/charonn0/RB-libcURL/wiki/HTTP-HEAD-Example)
* [HTTP Pipelining](https://github.com/charonn0/RB-libcURL/wiki/HTTP-Pipelining-Example)
* [HTTP POST](https://github.com/charonn0/RB-libcURL/wiki/HTTP-POST-Example)
* [FTP Download](https://github.com/charonn0/RB-libcURL/wiki/FTP-RETR-Example)
* [FTP Upload](https://github.com/charonn0/RB-libcURL/wiki/FTP-STOR-Example)
* [FTP Delete](https://github.com/charonn0/RB-libcURL/wiki/FTP-DELE-Example)
* [SMTP Send](https://github.com/charonn0/RB-libcURL/wiki/SMTP-Example)
* [DNS control](https://github.com/charonn0/RB-libcURL/wiki/DNS-Example)

