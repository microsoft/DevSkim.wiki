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
String representing the pattern to match.  Usually a regular expression, but can also be a simple string The format of the pattern (`regex`, `string`, etc.) is specified by type (see below) value. Since rules are implemented in JSON, certain characters must be escaped (quotes, backslashes, etc.).
* Example: `"pattern" : "CC_(MD2|MD4|MD5|SHA1)"`

### _comment
Optional string to allow the author of a rule to leave comments or notes to others reading the json file, providing a place to explain things like complicated regex logic, since the json format doesn't provide native comment syntax
* Example: `"_comment" : "this ugly regex is a catchall for all of the banned c functions that don't otherwise have their own rule"`