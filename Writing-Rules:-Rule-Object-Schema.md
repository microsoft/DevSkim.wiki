Each rules file is an array of one or more Rules object, conforming to the following Schema:

## Schema

```
{
    "id" : type=string   
    Required Value   
    Unique Value  

    "name": type=string  
    Required Value   

    "overrides": type=array of string  
    Optional Value  

    "tags": type=array of strings  
    Optional value, no default value  

    "applies_to": type=array of strings  
    Optional value, no default value \(default behavior is applies to everything\)  

    "severity": type=enum \(string\)  
    Required Value  

    "description": type=string  
    Required Value  

    "recommendation": type=string  
    Required Value  

    "rule_info": type=string  
    Required Value 

    "patterns": type=array of [Patterns](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Pattern-Object-Schema)  
    Required Value  
 
    "conditions": type=array of [Conditions](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Conditional-Object-Schema)  
    Optional Value  

    "fix_its": type=array of [Fix_its](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-FixIt-Object-Schema)   
    Optional Value  

    "_comment": type=string  
    Optional Value  
}
```

## Definitions of each Key/Value Pair

### id  
id should be in the form DS\#\#\#\#\#\#.  It should be unique per rule, and by convention the first digit should be 1 for public security rules, 2 for rules that are private to an organization security rules \(For example, if Contoso wrote a rule to find an issue specific to it's own template engine, and didn't intend to publish it for others to use\), and 3-9 reserved for future categories (Privacy? Code Style?).  
* Example: "id":"DS168931"

### name
Short text identifier of the rule \(e.g. "Banned C function detected \(strcpy\)"\) intended for humans.  Does NOT need to be unique per rule
* Example:  "name" : "Do not use broken/weak cryptographic hash algorithms"

### overrides
Optionally, an array of ids (see above) this rule overrides.  If both this rule, and one or more of the ids in overrides fires on the same code, only this rule should be shown.  This is most often used when there is a generic catch all rule as well as a language specific rule.  For example, there is a rule that flags the string MD5 in any file.  There is also a rule to flag MD5CryptoServiceProvider specifically in .net code.  Both rules will match the same code in .net, and are the same issue.  The second rule therefore overrides the first so that they aren't both shown. 
* Example: "overrides": [ "DS197800" ]

### tags
Array of strings representing the "sort" of rule this corresponds to, roughly analogous to CWE  heirarchy.  e.g.  "API.DangerousAPI.BannedFunction".  Can be empty.  The list of tags are documented at https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-tags
* Example : "tags": [ "Cryptography.HashAlgorithm.BrokenOrWeak" ]

### applies_to
Array of strings dictating what languages/files a rule should be run on.  If absent, a rule runs on every file.  When specifying a particular file, i.e. project.json, the rule will only run on that specific file, not on all JSON files.  The list of values for various languages are documented at  https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-applies_to 
* Example: "applies_to": [ "objective-c" ]

### severity
**accepted values**: critical, important, moderate, best-practice, manual-review  


Describes how severe the finding is, roughly using MSRC severity ratings found at: https://technet.microsoft.com/en-us/security/gg309177.aspx 


best-practice and manual-review rules do not fire by default, but must be enabled with a user setting.  best-practice rules are low severity or good security hygiene findings that it is recommended people do, but won't necessarily introduce vulnerabilities if they don't.  manual-review rules are situations that, if accurate, are very severe, but the accuracy cannot be determined by DevSkim, so DevSkim points the issues out to a human reviewer for a more in depth look
* Example: "severity" : "critical"

### description
Couple sentences/Paragraph describing the problem to help the dev understand the issue.  Should be just a summary, the longer details should go in the external guidance (pointed to in rule_info) 
* Example: "description" : "strncpy is dangerous, as if the source contains 'n' or more characters, it will not null terminate the destination."

### recommendation
Couple sentences/Paragraph how to fix the issue.  If multiple fixits are present (I.e. more than one) should provide context for why a dev might choose one fixit over another
* Example: "recommendation" : "Use SHA-256 or SHA-512 instead. SHA-512 is stronger, but is more CPU intensive and generates larger output"

### rule_info
The string name of a markdown file containing more info about the rule, e.g. DS101155.md.  This has changed from the preview version schema, which was the full URL to the markdown file on github.  Instead of providing the full URL, the base URL (e.g https://github.com/Microsoft/DevSkim/blob/master/guidance/ ) should be a setting that the user can control.  This will allow an organization to clone and customize the guidance, and point devskim at their own URL instead of always pointing to the general guidance on github.  Rules do not need unique rule_info.  For example, there may be separate rules to flag MD5 usage in various programming languages, but all pointing to the same rule info file to describe why MD5 is bad and what to replace it with.
* Example: "rule_info" : "DS197800.md"

### patterns
Array of one or more Patterns \([see schema](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Pattern-Object-Schema) \).  If *any* of the patterns in the array find a match then one of two things happens.  If a conditions array (see below) is provided, that is then processed for further logic to determine a rule match.  If it is not provided, the rule matches
* Example: "patterns" : [ { "pattern" : "CC_(MD2|MD4|MD5|SHA1)","type" : "regex","scope" : "code"}]

### conditions
Optional Array of one or more Conditions \([see schema](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Conditional-Object-Schema) \) used to further analyze the code after a pattern matches, for additional details that would signify a finding. If present conditions are invoked AFTER a pattern matches code, and while with a pattern (above) a hit from any item in the array constitutes a finding, ALL conditions in the array (if present) must match to signify a finding  (patterns[above] is OR, conditions is AND).  
* Example: "conditions" : [{"pattern" :  {"pattern": "xmlns","type": "regex", "scopes": ["code"], "_comment": ""}, "negate_finding": true,"_comment": ""  } ]

### fix_its
Optional Array of one or more Fixits \([see schema](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-FixIt-Object-Schema) \).  Defines "click to apply" fixes that convert dangerous patterns into safe ones.  Multiple fixes can be defined and the dev will be presented with a list of which one they wish to apply.  if fix_its are defined, the patterns array (see above) MUST only contain a single pattern.
* Example: "fix_its": [{ "name": "Change to HTTPS ", "type": "regex-replace", "_comment": "", "replacement": "https:", "pattern": { "pattern": "http:", "type": "regex", "scopes": [ "code" ], "modifiers": ["i"], "_comment": "" } } ]

### _comment
Optional string to allow the author of a rule to leave comments or notes to others reading the json file, providing a place to explain things like complicated regex logic, since the json format doesn't provide native comment syntax
* Example: "_comment" : "overriding default MD5 rule to provide objective-c specific fixits"