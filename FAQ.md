##I found a bug!
First, make sure you are using the latest revision of the master branch. If you have the latest revision and the bug persists, then you should [create a new issue](https://github.com/charonn0/RB-libcURL/issues) in the bug tracker.

If you also know how to fix the bug, then please [create a pull request](https://github.com/charonn0/RB-libcURL/compare?expand=1) against the latest revision on the master branch in addition to creating an issue (and reference the issue number in your pull request.) [See below](https://github.com/charonn0/RB-libcURL/wiki/FAQ#style-guide) for the code style guide.

##I need HALP!
Unfortunately, Github doesn't offer any kind of user forum feature for projects. If you need help with using this project then you should post on the [Xojo forums](https://forum.xojo.com/). I regularly check the forums for interesting topics, and a topic about one of my projects will certainly catch my eye.

##I have an idea!
This is an open-source project so contributions are of course welcome. Even if you don't have any code to contribute, ideas and suggestions can be [submitted as issues](https://github.com/charonn0/RB-libcURL/issues) in the bug tracker using the "suggestion" tag.

If you do have code to contribute then you should [create a pull request](https://github.com/charonn0/RB-libcURL/compare?expand=1) against the latest revision on the master branch; if your code addresses a bug then reference the issue number in your pull request.

###Style Guide
When contributing code, please make an effort to conform to these guidelines.

1. All variables, constants, methods, etc. should have concise yet meaningful names, given in CamelCase. 

1. If a method performs an action then the method name should include the action name; methods themselves should be written such that their entire purpose can be summed up in one or two words (i.e. the method name) plus the names and types of the parameters and return value. This does not mean that names should be phrases describing the method: `CreateOrOpenFileAndMoveToEnd(Path As String)` is bad ; `OpenFile(Path As String, Create As Boolean, Position As Integer)` is good.

1. Callback methods must explicitly declare their calling convention, even if it's not required. 

1. `Foo.Constructor()` always creates a brand new instance of `Foo`. `Foo.Constructor(Foo)` always creates a new instance of `Foo` that duplicates the characteristics of the instance of `Foo` that is passed as an argument.

1. The lexical scope of any variable shall default to private. It can only be promoted to protected if you have a reason, and to public if your reason is good. Global scope requires a damned good reason. Destructor methods are always private.

1. If a class has many Constructor methods, you should consider changing some of them into shared methods with more meaningful names. 

1. All variables, etc. should organized in the narrowest possible _logical_ scope. For example, a method that operates on a class should be defined in that class rather than in some "helpers" module.

1. `Operator_Convert() As PRIMITIVE` is forbidden. "PRIMITIVE" means any type that is not a class, array, structure, or enum.

1. Use standard RB/Xojo capitalization and formatting. Select a block of code in the IDE, right click on it, and then choose "Standardize format".

1. In accord with #6, the loop variable in a For loop should be declared withing the For statement. For example:
```vbnet
 For i As Integer = 0 To 9
```
Not:
```vbnet
 Dim i As Integer
 For i = 0 To 9
```