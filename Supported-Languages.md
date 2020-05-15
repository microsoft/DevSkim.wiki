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

Rules in DevSkim are fairly simple. The detection logic is a regular expression (based on JavaScript/C# RegEx syntax) with the ability to trigger additional patterns for further refinement after an initial match. Writing a rule for a language not in the list above is possible. For more information, see [Writing Rules](https://github.com/microsoft/DevSkim/wiki/Writing-Rules).