Within a DevSkim rule, optional `fix_its` define logic for converting vulnerable code into safe code by using patterns to identify the specific code to change.

## Schema

```yaml
{
    "name": type=string,         // Required 
    "type": type=string,         // Optional, default "regex-replace" 
    "pattern": type=Pattern,     // Required
    "replacement": type=string,  // Required
    "_comment": type=string      // Optional
}
```

## Example

```yaml
// excerpt from rule "DS163877 - XSS - Do not echo unencoded GET/POST/COOKIE values"
"fix_its": [
    {
        "name": "HTML Entity encode the data",
        "type": "regex-replace",
        "_comment": "",
        "replacement": "htmlentities($1)",
        "pattern": {
            "pattern": "(\\$_(POST|GET|REQUEST|COOKIE)\\[.*\\])",
            "type": "regex",
            "scopes": [
                "code"
            ],
            "_comment": ""
        }
    }
]
```

## Definitions

### name (Required)

A human understandable identifier for the `fix_it`. The value describes the action the `fix_it` performs, and is displayed in the IDE lightbulb menu when a `pattern` match is found.

- Example: `"name" : "Replace with SHA-256"`

### type (Optional)

The type of replacement performed, and by extension, what form the `replacement` value (see below) should take.

Accepted values are `regex-replace`, which allows for a regular expression with numbered capture group values, and `string-replace`, which does a straight swap of the matched code with the `replacement` value. 

- Example: `"type" : "regex-replace"`

### pattern (Required)

A `pattern` that identifies the code to be replaced with the `replacement` value (see below).  If the `fix_it` specifies a type of `regex-replace`, the pattern must be of type `regex` or `regex_word`. When using `regex-replace`, consider using capture groups to allow values from the matched code to be used in the `replacement` value. 

Example: 

```json
"pattern" : { 
    "pattern" : "CC_(MD2|MD4|MD5|SHA1)", 
    "type" : "regex", 
    "scope" : "code" 
}
```

### replacement (Required)

The text or pattern to insert when the user invokes the `fix_it`. If `type` is `regex-replace`, then the value of `replacement` can be a regex pattern that may use numeric capture group identifiers to include parts of the code matched by the pattern.

- Example: `"replacement" : "htmlentities($1)"`

### _comment (Optional)

A string allowing the author of a rule to leave comments or notes for future viewers of the json file. This provides a place to explain details such as complicated regex logic, since the json format does not provide native comment syntax.

- Example: `"_comment" : "objective-c specific fixits"`
