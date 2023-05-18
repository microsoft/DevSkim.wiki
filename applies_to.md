`applies_to` is an array of strings defining the languages or files a DevSkim rule will be applied to. If `applies_to` is not defined, the rule applies to all languages and files by default. 

## Schema

```json
"applies_to": [
    "string"
]
```

## Targeting Languages

Within a DevSkim rule, the `applies_to` field may be used to restrict rule processing to a specific list of programming languages. For example, `strlen` is a function in both C and PHP, but the dangerous behavior of `strlen` is only present in C. A rule to flag `strlen` would then need to use the `applies_to` field to target only the various C languages (C, C++, etc.), but not PHP.

### Example

```json
"applies_to": [
    "c",
    "cpp",
    "objective-c"
]
```  

### Language Names

Language names are based on the `langID` values from Visual Studio Code, which can be found [here](https://code.visualstudio.com/docs/languages/overview#_language-identifier) and [here](https://code.visualstudio.com/docs/languages/identifiers).


## Targeting Files

The `applies_to` field may define specific file names, such as `project.json`, which constrains analysis to files of that specific name. 

Wildcard file extensions are also supported, such as `*.csproj`, which constrains analysis to files of that extension. These **should not** be used to identify languages, e.g. `*.c` **should not** be used to restrict rules to C. Wildcard file extensions should be limited to file types that the IDE would not associate with a particular language.  

### Example

```json
"applies_to": [
    "project.json"
]

"applies_to": [
    "*.csproj"
]
``` 
