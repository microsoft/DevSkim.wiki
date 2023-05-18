Often, code patterns are only vulnerable if certain conditions are satisfied. For example, writing an HTML response that echoes input from an HTML request is dangerous, but only if the input is not encoded. To accomodate this, DevSkim rules support an array of `conditions` that must all be satisfied for a finding to be considered valid. When a `pattern` from a `rule` object finds a match, the `patterns` from each `condition` are invoked. If all conditions are satisfied, the finding is considered valid.

## Schema

```yaml
{
    "pattern": type=Pattern           // Required
    "search_in": type=string          // Optional, default is "finding-region(0,0)"     
    "negate_finding": type=boolean    // Optional, default is false
    "_comment": type=string           // Optional
}
```

## Definitions

### pattern (Required)

A conditional pattern to run after the base rule pattern finds a match. 

- Example:
```json
"pattern": 
{
    "pattern" : "CC_(MD2|MD4|MD5|SHA1))", 
    "type" : "regex", 
    "scopes" : ["code"] 
}
```

### search_in (Optional)

A string defining where the conditional pattern should be run. 

Two formats are accepted:

#### `finding-only`

The conditional pattern should only be applied to the initial matched text from the base rule pattern.

#### `finding-region(<integer>,<integer>)`

The \<integer\> values represent line number boundaries to be searched (inclusive), relative to the initial match from the base rule pattern. The conditional pattern will be applied to all code in the region specified.

- Negative values search lines before the initial match.
- 0 searches the same line as the initial match. 
- Positive values search lines after the initial match.

For example, `finding-region(-5,0)` designates that the pattern should apply to all code in the five lines prior to the iniital match, up to and including the line the initial match is on.

To exclude the line the finding is on, `finding-region(-5,-1)` would be used instead.  

To apply the pattern to all code five lines prior to the initial match, plus the exact line of the initial match, plus all code five lines after the initial match, `finding-region(-5,5)` would be used.

- Example: `"search_in" : "finding-region(-5,5)"`

### negate_finding (Optional)

If set to `true`, this specifies that if the conditional `pattern` matches, the finding should be invalidated (i.e., the condition is really `!pattern`, or in other words, the conditional `pattern` must not produce a match). 

If absent, the default value is `false` (i.e. the conditional `pattern` must produce a match).

- Example: `"negate_finding" : true`

### _comment (Optional)

A string allowing the author of a rule to leave comments or notes for future viewers of the json file. This provides a place to explain details such as complicated regex logic, since the json format does not provide native comment syntax.

- Example: `"_comment" : "overriding default MD5 rule to provide objective-c specific fixits"`
