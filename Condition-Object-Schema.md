There are a number of code patterns that are only considered vulnerable if additional conditions either are, or are not true.  For example writing an html response that echoes input from an html request is dangerous, but only if that input is not encoded (or properly validated, but that is much more difficult and generally not advised).  Writing a single pattern that both finds a vulnerable pattern AND additional context for that pattern to determine if it is safe or dangerous can be very challenging, especially if that additional context appears on previous or subsequent lines of code.

To solve that problem, DevSkim rules support an array of "Conditions" - additional patterns that either must be, or must not be present in order to consider the original pattern dangerous.  When a pattern from the base Rule object finds a match, the pattern from each condition is run.  If, and only if, *every* condition is met (whether that condition is "this pattern MUST be there" or "this pattern must NOT be there") is the original matched code considered vulnerable and marked as a find.  In the base rule, the array of patterns is a logical OR - if any of the patterns in the base rule matches that starts of the logic to mark something as a finding (contigent on the conditions, if present, also being met).  Whereas in the base rule the array of conditions is a logical AND - every single one of them must be fulfilled in order to consider the matched code a finding.

## Schema

```
{
    "pattern": type=Pattern  
    Required Value 

    "search_in": type=string (only specific values are accepted, but it isn't a traditional enum)
    Optional Value, default is "finding-region(0,0)"     

    "negate_finding": type=boolean
    Optional Value, default is false 

    "_comment": type=string  
    Optional Value  
}
```

## Definitions of each Key/Value Pair

### pattern
A clarifying pattern to run after the pattern in the root rule finds a match.  This pattern either MUST match (if `negate_finding` [see below] is absent or false), or MUST NOT match (if negate_finding is true)  for the finding designated by the root rule pattern to be valid 
* Example: ```
"pattern" : { "pattern" : "CC_(MD2|MD4|MD5|SHA1))", 
"type" : "regex", 
"scopes" : ["code"] 
}
```

### search_in
String, directing where the pattern in the condition should be run. Two formats are accepted:

`finding-only`: the pattern should only be run against the code originally matched by the root rule's pattern 

`finding-region(<integer>,<integer>)`: the _<integer>_ values are line numbers relative to the line of code the root rule pattern matched (inclusive).  Negative integers mean lines BEFORE the finding, 0 means line OF finding, and positive values are lines after the finding.  the pattern should be applied to all of the code in the region specified.  For example, `finding-region(-5,0)` designates that the pattern should apply to all code in the five lines prior to the finding up to and including the line the finding is on.  To exclude the line the finding is on, finding-region(-5,-1) should be used.  `fidning-region(-5,5)` applies the pattern to the swath of code five lines prior to the finding, through five lines after the finding.   
* Example: `"search_in" : "finding-region(-5,5)"`

### negate_finding
If set to true, specifies that if the pattern of the condition matches, the finding should be invalidated (i.e., the condition is really `!pattern`). Optional, and the default value if absent is `false` (i.e. the pattern needs to be present, as opposed to the pattern needs to be absent) 
* Example: `"negate_finding" : true`

### _comment
Optional string to allow the author of a rule to leave comments or notes to others reading the json file, providing a place to explain things like complicated regex logic, since the json format doesn't provide native comment syntax
* Example: `"_comment" : "this ugly regex is a catchall for all of the banned c functions that don't otherwise have their own rule"`