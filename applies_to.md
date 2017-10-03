In the JSON definition of a rule, the applies_to field is used to restrict the rule processing to a white list of programming languages. For example strlen is a function in both C and PHP, but the dangerous behavior of strlen is only present in C.  Someone writing a rule to flag strlen usage would want to restrict its application to the various C languages (C, C++, etc.) and not run the rule in PHP.  The applies_to field is the mechanism to do this.  In structure it is an array of strings representing the languages the rule is to be applied to.  If applies_to is missing, the rule is run for all languages.  Using the above example, to restrict a rule to just the C related languages, the applies_to field would look like:

`"applies_to": [
            "c",
            "cpp",
            "objective-c"
        ]`  

The language names are based on the langID values in Visual Studio Code, which are unfortunately not centrally defined (Visual Studio Code in turn creates its list of values from the values in language definitions - as these are independently created there is significant inconsistency in how the langIDs are represented.  For example, why is C++ cpp, but C# csharp?).  Below is a list of langIDs as of this writing, but as more VS Code language definitions are created this list will expand.  If writing a rule for a language not in this list (for example, for a language that Sublime supports but VS Code doesn't), please start a second list with whatever you use to identify that language.

* php
* c
* cpp
* csharp
* ruby
* perl
* perl6
* javascriptreact
* javascript
* go
* rust
* groovy
* typescript
* typescriptreact
* jade
* lua
* swift
* clojure
* vb
* shellscript
* yaml
* fsharp
* objective-c
* r
* java
* powershell
* coffeescript
* python
* sql
* plaintext

applies_to can also specify a specific file name, e.g. project.json, which constrains analysis to only files of that specific name, or a wildcard file extension, e.g. *.csproj, which constrains analysis to files that of that extension.  The wildcard file extension **should not** be used to identify a language (i.e. *.c shouldn't be used for a rule applying to C), but rather should be limited to file types that the IDE would not otherwise associate with a particular language.  

`"applies_to": [
            "project.json"
        ]`  