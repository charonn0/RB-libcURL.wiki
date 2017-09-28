This project wraps [libcURL's API](https://curl.haxx.se/libcurl/c/), and using the [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient) class abstracts most of it away, but understanding the underlying API will enable you to take full advantage of libcURL's power and flexibility.

## Handles
A [handle](https://en.wikipedia.org/wiki/Handle_(computing)) is an opaque reference to a resource, typically a numeric value of some kind. In libcURL there are several kinds of handle: "easy", "multi", "share", "list", and "form". (Pedantically, lists and forms aren't handles because they're not opaque references but rather a literal pointer to the memory location of the list/form.)

### "Easy" handles
In this project's object model, "easy" handles are represented by instances of the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) class. Doing anything useful in libcURL will involve one or more of these handles, and the bulk of libcURL's API pertains directly to them. Each instance of cURLManager/cURLClient corresponds to an instance of EasyHandle.

### "Multi" handles
"Multi" handles are represented by instances of the [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) class. Due to Xojo's cooperative threading model, using the MultiHandle class is necessary to perform all non-blocking transfers. Each instance of cURLClient uses its own private instance of MultiHandle to perform transfers with.

### "Share" handles
"Share" handles are represented by instances of the [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle) class. This class allows instances of EasyHandle to share things like cookies and SSL session data. The cURLClient class does not employ a ShareHandle, though it can use an instance of EasyHandle which has been (or will be) added to a ShareHandle.


### "List" handles
"List" handles are represented by instances of the [ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr) class. Unlike the other handle classes, this is actually a direct Ptr to the first item in a singly-linked list. The ListPtr class wraps the append API and also handles the pointer arithmetic needed to read from the list. Instances of ListPtr can be treated as an append-only array of strings.

### "Form" handles
"Form" handles are represented by instances of the [MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm) class. This class is used to build `multipart/form-data` HTTP forms one element at a time. The MultipartForm class wraps the form building API. MultipartForm instances are essentially write only, but can be converted from a standard Dictionary object.