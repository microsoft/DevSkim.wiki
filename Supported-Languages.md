Current built-in rules include support for:
* C
* Objective C
* C++
* C#
* Cobol
* Go
* Java
* Javascript/Typescript
* PHP
* Powershell
* Python
* Ruby
* Rust
* SQL
* Swift
* Visual Basic

Rules in DevSkim are fairly simple, relative to other analysis engines. The detection logic is a regular expression (based on JavaScript/C# based RegEx syntax) with the ability to then trigger additional patterns after an initial match to get further refinement. Writing a rule for a language not in the list above is entirely possible. For more information, see [Writing Rules](https://github.com/microsoft/DevSkim/wiki/Writing-Rules).