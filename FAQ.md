* [I just got here where do I start?](https://github.com/charonn0/RB-libcURL/wiki/FAQ#i-just-got-here-where-do-i-start)
* [I need HALP!](https://github.com/charonn0/RB-libcURL/wiki/FAQ#i-need-halp)
* [Common problems](https://github.com/charonn0/RB-libcURL/wiki/FAQ#common-problems)
* [What are these Readable and Writeable parameters for?](https://github.com/charonn0/RB-libcURL/wiki/FAQ#what-are-these-readable-and-writeable-parameters-for)
* [I found a bug!](https://github.com/charonn0/RB-libcURL/wiki/FAQ#i-found-a-bug)
* [I have an idea!](https://github.com/charonn0/RB-libcURL/wiki/FAQ#i-have-an-idea)
* [Style guide](https://github.com/charonn0/RB-libcURL/wiki/FAQ#style-guide)

##I just got here, where do I start?
Use the [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient) class. It uses sane defaults and handles all of the boilerplate code for you. You can drop a cURLCLient onto a window or create one purely in code. Refer to the [examples section](https://github.com/charonn0/RB-libcURL/wiki#examples) for some usage examples of the cURLClient class.


##I need HALP!
Unfortunately, Github doesn't offer any kind of user forum feature for projects. If you need help with using this project then you should post on the [Xojo forums](https://forum.xojo.com/). I regularly check the forums for interesting topics, and a topic about one of my projects will certainly catch my eye.

###Common problems
1. **PlatformNotSupportedException on first use**
This means that [libcURL could not be loaded](https://github.com/charonn0/RB-libcURL#how-to-incorporate-libcurl-into-your-realbasicxojo-project) at runtime, or that the loaded version is [too old](https://github.com/charonn0/RB-libcURL/wiki/libcURL.IsAvailable). 
1. **Cookies from a file aren't read immediately**
libcURL waits until the next transfer attempt before reading cookies from a file. After loading a cookie file you must attempt a transfer before querying the CookieEngine.
1. **The CookieEngine doesn't see updates to cookies**
You must call [CookieEngine.Invalidate](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Invalidate) to refresh the cookie list whenever cookies might be updated. If you're using the cURLClient class then this is done automatically after each transfer.
1. **Transfers complete with one of these [curl error codes](https://curl.haxx.se/libcurl/c/libcurl-errors.html)**:
     * **CURLE_WRITE_ERROR** (23) Downloaded data could not be written. Ensure that either `EasyHandle.DataAvailable` is being handled or that `EasyHandle.DownloadStream` is a valid `Writeable` stream.
     * **CURLE_READ_ERROR** (26) Upload data could not be read. Ensure that either `EasyHandle.DataNeeded` is being handled or that `EasyHandle.UploadStream` is a valid `Readable` stream.
     * **CURLE_ABORTED_BY_CALLBACK** (42) You returned `True` from `Easyhandle.Progress`, or `CURL_READFUNC_ABORT` from `Easyhandle.DataNeeded`, causing the transfer to abort.

##What are these `Readable` and `Writeable` parameters for?
In many places in this project you will see methods that accept a [Readable](http://docs.xojo.com/index.php/Readable) and/or [Writeable](http://docs.xojo.com/index.php/Writeable) object as a parameter, for example [cURLClient.Get](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Get) or [MultipartForm.Serialize](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Serialize),. If you're not very familiar with them then you might be confounded by what you're expected to do and why you can't just use a plain old string.

By using these class interfaces we get several important benefits that are absent when passing strings around.

For one, it means we can automatically support any class that implements these interfaces. This includes a number of built-in classes such as the BinaryStream, TCPSocket, IPCSocket, StdIn, StdErr, and StdOut.

Another benefit is the dramatic performance boost. Strings are immutable in RB/Xojo, which means that any change involves allocating new memory and copying the old memory. Downloads and uploads might involve millions of small reads and writes and the size of the strings being copied can become exceedingly large (hundreds or thousands of MB).
By eliminating the copying we can reduce CPU load and memory churn. This also minimizes the total memory use to (at most) the size of the data. ([more info](http://www.boredomsoft.org/string-building-in-realbasic.bs))

##I found a bug!
First, make sure you are using the latest revision of the master branch. If you have the latest revision and the bug persists, then you should [create a new issue](https://github.com/charonn0/RB-libcURL/issues) in the bug tracker.

If you also know how to fix the bug, then please [create a pull request](https://github.com/charonn0/RB-libcURL/compare?expand=1) against the latest revision on the master branch in addition to creating an issue (and reference the issue number in your pull request.) [See below](https://github.com/charonn0/RB-libcURL/wiki/FAQ#style-guide) for the code style guide.

##I have an idea!
This is an open-source project so contributions are of course welcome. Even if you don't have any code to contribute, ideas and suggestions can be [submitted as issues](https://github.com/charonn0/RB-libcURL/issues) in the bug tracker using the "suggestion" tag.

If you do have code to contribute then you should [create a pull request](https://github.com/charonn0/RB-libcURL/compare?expand=1) against the latest revision on the master branch; if your code addresses a bug then reference the issue number in your pull request.

###Style Guide
When contributing code, please make an effort to conform to these guidelines.

1. All code must be compatible with REALstudio 2011r4.3, or use conditional compilation around language features introduced after that version.

1. All variables, constants, methods, etc. should have concise yet meaningful names, given in SentenceCase. 

1. If a method performs an action then the method name should include the action name; methods themselves should be written such that their entire purpose can be summed up in one or two words (i.e. the method name) plus the names and types of the parameters and return value. This does not mean that names should be phrases describing the method: `CreateOrOpenFileAndMoveToEnd(Path As String)` is bad ; `OpenFile(Path As String, Create As Boolean, Position As Integer)` is good.

1. Callback methods must explicitly declare their calling convention, even if it's not required. 

1. Callback methods must not raise or propagate runtime exceptions (more specifically, exceptions must not cross foreign stack frames.)

1. All classes have at least one Constructor method (which need not be Public.) `Foo.Constructor()` always creates a brand new instance of `Foo`. `Foo.Constructor(Foo)` always creates a new instance of `Foo` that duplicates the characteristics of the instance of `Foo` that is passed as an argument. Any other Constructors create a new instance of `Foo` using the characteristics specified by the arguments.

1. The lexical scope of any method, variable, constant, etc. shall default to `private`. It can only be promoted to `protected` if you have a reason, and to `public` if your reason is good. `Global` scope requires a damned good reason. Destructor methods are always private.

1. Introspection shall not be used to violate lexical scope, for example modifying a private variable from outside its class. In general do not use Introspection when alternatives exist.

1. If a class has many Constructor methods, you should consider changing some of them into shared methods with more meaningful names. 

1. All variables, etc. should organized in the narrowest possible _logical_ scope. For example, a method that operates on a class should be defined in that class rather than in some "helpers" module.

1.  "Helpers" modules are forbidden except as private submodules (i.e., inaccessible to users.)

1. `Operator_Convert() As PRIMITIVE` is forbidden. "PRIMITIVE" means any type that is not a class, array, structure, or enum.

1. Use standard RB/Xojo capitalization and formatting. Select a block of code in the IDE, right click on it, and then choose "Standardize format".

1. The loop variable in a For loop should be declared within the For statement unless the variable should exist outside of the loop's scope. 