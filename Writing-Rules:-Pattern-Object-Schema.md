The pattern object is the mechanism to detect an actual issue in code.  It is used both as part of the base [Rule object](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Rule-Object-Schema) and as part of the optional [fix_its](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-FixIt-Object-Schema) and [conditions](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Conditional-Object-Schema) arrays within a rule.  It's use within the rule object is to hone in on the initial potentially vulnerable pattern.  If further refinement is necessary, the conditions array uses pattern objects to find additional patterns that either must, or must not be present to consider the initial code vulnerable.  The fix_its array defines logic to convert the vulnerable code into safe code, with the pattern defining the specific code that should be changed.

## Schema
{  
"pattern": type=string  
Required Value  

"type": type=enum (string)  
Required Value  

"modifiers": type=array of enum values (string)  
Optional Value (default is no flags)  

"scopes": type=array of enum (string)  
Optional Value, default is "code"  

"_comment": type=string  
Optional Value  
}


## Definitions of each Key/Value Pair

### pattern
String representing the pattern to match.  Usually a regular expression, but can also be a simple string The format of the pattern (regex, string, etc.) is specified by type (see below) value. Since rules are implemented in JSON, certain characters must be escaped (quotes, backslashes, etc.).
* Example: "pattern" : "CC_(MD2|MD4|MD5|SHA1)"

### type
**accepted values**: regex, regex-word, string, substring
specifier for the format of the pattern, to make the intent of certain patterns clearer to a human and easier to implement (behind the scenes, all of these are converted to a regular expression).  The behaviors are as follows:
* regex: specifies that the pattern is a standard javascript/c# syntax regular expression
* regex-word: behind the scenes a \b prefix and suffix is added to the pattern so that it matches a full word.  this makes the pattern a tad easier to read by allowing the author to omit the \b's within it.  e.g. reading a pattern of "rand" is a bit easier than "\brand\b".  The former is immediately clear that the author intended to find the word rand rather than brand.
* string: Searches for the raw text on a word boundary. Equivalent to regex-escaping the text and then treating like 'regex-word'.
* substring: searches the raw text, but doesn't look for word boundaries.  Equivalent to simply regex-escaping the pattern  

* example: "type" : "regex"