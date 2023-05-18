Each rules file is an array of Rule objects, conforming to the following schema:

## Schema

```yaml
{
    "id" : type=string,                      // Required, unique
    "name": type=string,                     // Required
    "overrides": type=array of string,       // Optional
    "tags": type=array of strings,           // Optional
    "applies_to": type=array of strings,     // Optional
    "severity": type=enum (string),          // Required
    "description": type=string,              // Required
    "recommendation": type=string,           // Required
    "rule_info": type=string,                // Required
    "patterns": type=array of Pattern,       // Required
    "conditions": type=array of Conditions,  // Optional
    "fix_its": type=array of Fix_Its,        // Optional
    "_comment": type=string,                 // Optional
    "must-match": type=array of strings,     // Optional
    "must-not-match": type=array of strings  // Optional
}
```

### Example

See [[Sample Rule]]

## Definitions

### id (Required)

The unique identifier for the rule, in the form DS\#\#\#\#\#\#. It must be unique among all rules. 

By convention the first digit should be:

- 1 for public security rules
- 2 for private security rules specific to an organization \(for example, if Contoso wrote a rule to find an issue specific to its own template engine, and didn't intend to publish it for others to use\)
- 3-9 reserved for future categories

- Public rule example: `"id": "DS168932"` 
- Private rule example: `"id": "DS200001"`

### name (Required)

A brief human-understandable text identifier of the rule. Does not need to be unique among rules.

- Example: `"name": "Do not use broken/weak cryptographic hash algorithms"`

### overrides (Optional)

An array of rule ids this rule overrides. If this rule and any of the ids defined within its overrides fires on the same code, only this rule will be shown. This is most often used where there is a generic catch all rule as well as a language specific rule. 

For example, there is a default rule that flags the string `MD5` in any file. There is also a separate rule to flag `MD5CryptoServiceProvider` specifically in C# files. Both rules will match the same code in C#, and target the same issue. However, the second rule is written to override the first so that only one is shown.

- Example: `"overrides": [ "DS197800" ]`

### tags (Optional)

An array of strings defining the "categories" this rule corresponds to, roughly analogous to the [CWE heirarchy](https://cwe.mitre.org/data/definitions/699.html).

- Example : `"tags": [ "Cryptography.HashAlgorithm.BrokenOrWeak" ]`

### applies_to (Optional)

An array of strings defining which languages or files a rule applies to (and runs against). If absent, the rule applies to every file.  When specifying a single file, e.g. project.json, the rule will only apply to that specific file.

See [[applies_to]] for more information.

- Example: `"applies_to": [ "objective-c" ]`

### severity (Required)

Describes the severity of the finding, roughly using [MSRC Severity Ratings](https://www.microsoft.com/en-us/msrc/security-update-severity-rating-system).

**Accepted Values**: `[critical, important, moderate, best-practice, manual-review]`

Rules with a severity of `best-practice` or `manual-review` do not fire by default, and must be enabled via DevSkim settings.  

Best-practice rules are defined as low severity, good security hygiene actions that are recommended, but will not introduce vulnerabilities in their absence.

Manual-review rules are defined as rules with accuracy that cannot be determined by DevSkim. DevSkim points these issues out for a human reviewer to manually analyze in depth.

- Example: `"severity" : "critical"`

### description (Required)

A short description to help the developer understand the issue.  Longer details should be provided via external guidance, linked within `rule_info`.

- Example: `"description" : "strncpy is dangerous, it will not null terminate the destination."`

### recommendation (Required)

A short description of how to fix the issue. If multiple FixIts are defined, they should provide context for why a developer might choose one FixIt over another.

- Example: `"recommendation" : "Use SHA-256 or SHA-512 instead. SHA-512 is more secure, but also more CPU intensive and generates a larger output"`

### rule_info (Required)

The name of a markdown file used to build a URL that leads to more information about the rule. Does not need to be unique, which allows for generic guidance files. 

The base URL for this file (e.g https://github.com/Microsoft/DevSkim/blob/main/guidance/) can be set by the user. This allows an organization to clone and customize guidance by pointing DevSkim to their own URL. 

- Example: `"rule_info" : "DS197800.md"`

### patterns (Required)

An array of `patterns` which a rule uses to identify code matches. 

If a match is found and a conditions array (see below) is provided, then further processing is performed to determine a match.

If a match is found and a conditions array is not provided, then the match is immediately considered valid.

If any `fix_its` (see below) are defined, then the `patterns` array must only contain a single pattern.

See [[Pattern Object Schema]] for more information.

- Example: 
```json
"patterns": [
    { 
        "pattern" : "CC_(MD2|MD4|MD5|SHA1)",
        "type" : "regex",
        "scope" : "code"
    }
]
```

### conditions (Optional)

An array of `conditions` used to further analyze the code after a pattern is matched. 

Conditions are invoked *after* a pattern match. All conditions in the array must be satisfied to determine that a finding is valid.

See [[Condition Object Schema]] for more information.

- Example: 
```json
"conditions": [
    {
        "pattern" :  
        {
            "pattern": "xmlns",
            "type": "regex",
            "scopes": ["code"],
            "_comment": ""
        }, 
        "negate_finding": true,
        "_comment": ""  
    } 
]
```

### fix_its (Optional)

An array of `fix_its` that define "click to apply" fixes which convert dangerous patterns into safe patterns. Multiple fixes may be defined. The developer will be presented with a list of all options. If any `fix_its` are defined, then the `patterns` array must only contain a single pattern.

See [[FixIt Object Schema]] for more information.

- Example: 
```json
"fix_its": [
    {
        "name": "Change to HTTPS", 
        "type": "regex-replace", 
        "_comment": "", 
        "replacement": "https:", 
        "pattern": 
        { 
            "pattern": "http:", 
            "type": "regex", 
            "scopes": [ "code" ], 
            "modifiers": ["i"], 
            "_comment": "" 
        } 
    } 
]
```

### _comment (Optional)

A string allowing the author of a rule to leave comments or notes for future viewers of the json file. This provides a place to explain details such as complicated regex logic, since the json format does not provide native comment syntax.

- Example: `"_comment" : "overriding default MD5 rule to provide objective-c specific fixits"`

### must-match (Optional)

An array of strings that the rule is expected to match. This is used for rule self-tests, which are executed when rules are verified using the [[Verify Command]].

- Example:
```json
"must-match": [
    "gets(string);"
]
```

### must-not-match (Optional)

An array of strings that the rule is expected to not match. This is used for rule self-tests, which are executed when rules are verified using the [[Verify Command]].

- Example:
```json
"must-not-match": [
    "fgets(string);",
    "gets_s(string);"
]
```
