The `FixIt` defines logic to convert the vulnerable code into safe code, with the pattern defining the specific code that should be changed.

```
{
    "name": type=string
    Required balue
    
    "type": type=string
    Optiona value, default is "regex-replace"
    
    "pattern": type=Pattern 
    Required Value
        
    "replacement": "htmlentities($1)",    
    Required value
    
    "_comment": type=string,
    Optional Value      
}
```

## Definitions of each Key/Value Pair

### name
Human understandable identifier for the fix it. This value gets displayed in the IDE specifying the action invoking the fixit performs. 
* Example: `"name" : "Replace with SHA-256"`

### type 
The type of replacement performed, and by extension, what form the "replace" value (see below) should take.  Possible enum values are `regex-replace`, which allows for a replacement regular expression with numbered capture group values, and `string-replace` which does a straight swap of the code specified in the pattern with the replace value. 
* Example: "type" : "regex-replace" 

### pattern 
A `Pattern` that identifies the code that should be replaced with the `replacement` value.  If the `Fix_It` specifies a type of `regex-replace`, the pattern should be of either type `regex` or `regex_word`, and probably should use capture groups to allow values from the matched code to be used in the `replacement` string. 
* Example: `"pattern" : { "pattern" : "CC_(MD2|MD4|MD5|SHA1)", 
"type" : "regex", 
"scope" : "code" 
}`

### replacement 
Text or pattern to insert when the user invokes the "fix it".  if `type` is `regex-replace`, replace can be a regex replacement pattern that uses numeric capture group identifiers to include parts of code flagged by the pattern 
* Example: `"replacement" : "htmlentities($1)"`

### _comment 
Optional string to allow the author of a rule to leave comments or notes to others reading the json file, providing a place to explain things like complicated regex logic, since the json format doesn't provide native comment syntax 
* Example: '"_comment" : "objective-c specific fixits"'