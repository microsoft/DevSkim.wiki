The `pattern` object is used to identify specific pieces of code. It is part of the [[Rule Object Schema]], the [[Condition Object Schema]], and the [[FixIt Object Schema]].

The rule object uses `patterns` to identify potentially vulnerable code. If further refinement is necessary, the `conditions` array uses `patterns` to identify additional context for determining if a finding is valid.

The `fix_its` array defines logic to convert vulnerable code into safe code, with the `pattern` identifying the code that will be changed.

## Schema

```yaml
{
    "pattern": type=string                           // Required
    "type": type=enum (string)                       // Required
    "modifiers": type=array of enum values (string)  // Optional, default is no flags
    "scopes": type=array of enum (string)            // Optional, default is "code"
    "_comment": type=string                          // Optional
}
```

## Definitions

### pattern (Required)

A string representing the pattern to match, either a regular expression or a simple string. Since rules are written in JSON, certain special characters must be escaped (quotes, backslashes, etc.).

- Example: `"pattern" : "CC_(MD2|MD4|MD5|SHA1)"`

### type (Required)

**Accepted Values**: `[regex, regex-word, string, substring]`

A string specifying the format of the pattern, typically a regular expression. Additional types exist for convenience and to improve human readability, rather than providing functionality that cannot be achieved with a standard regular expression.

#### `regex`

Specifies that the pattern is a standard Javascript/C# syntax regular expression.

#### `regex-word`

Internally, DevSkim adds a `\b` prefix and suffix to the `regex-word` pattern so that it matches a full word. This makes the pattern easier to read and understand by allowing the author to omit the `\b`'s within it.

For example, reading a `regex-word` pattern of "rand" is easier than reading a `regex` pattern of "\brand\b". The former makes it immediately clear that the author intends to find the word "rand", not "brand".

#### `string`

Simply searches the raw text on a word boundary. Equivalent to regex-escaping the text and treating it like `regex-word`.

#### `substring`

Searches the raw text, but does not look for word boundaries.  Equivalent to simply regex-escaping the pattern.

- Example: `"type" : "regex"`

### modifiers (Optional)

**Accepted Values**: `[i, d, m]`

An array of modifier strings that can further control the behavior of the search pattern. Modifiers can be used with all pattern types.

- `i`: case insensitive search
- `d`: dot match all
- `m`: multi-line search

- Example: `"modifiers" : ["i", "m"]`

### scopes (Optional)

**Accepted Values**: `[code, html, comment, all]`

An array of strings that specifies which "parts" of a source file the finding must be in. If absent, the default scope is `code`. 

This value is a string array to accomodate rare occasions where a rule may apply to multiple but not all scopes, most likely `code` and `html`. In most cases a `pattern` will only require one `scope`.

#### `code`

Instructs a `pattern` to search only the sections of a source file that represent executable logic of that language (e.g. not comments; not embedded HTML in the case of some languages).

#### `comment`

Instructs a `pattern` to search only the non-executable documentation that developers write in source code (e.g. `/* I am a comment */` ). This scope is particularly useful when writing manual-review rules to identify comments like `// TODO: Add security`.

#### `html`

Some languages, such as PHP, allow the intermingling of HTML and server side code in the same file. Defining a scope of `html` will instruct a `pattern` to search only the HTML portions of the source file. Note that this does not include HTML written out via `echo` or a similar response writer.

#### `all`

Instructs a `pattern` to search everywhere in the source file.

#### Scopes for Pure HTML

In the specific case of scanning a pure HTML file (e.g. `.htm`, `.html`), the `code` and `html` scopes will both apply since the `code` "type" *is* `html`. 

When writing rules to identify issues in HTML, it is recommended to use a scope of `html`, and not use any `applies_to` in the parent rule. This will apply the rule to all files that contain HTML, so if a new language that allows intermingling with HTML is introduced, the rule won't need to be updated.

- Example: `"scopes" : ["html"]`

### _comment (Optional)

A string allowing the author of a rule to leave comments or notes for future viewers of the json file. This provides a place to explain details such as complicated regex logic, since the json format does not provide native comment syntax.

- Example: `"_comment" : "overriding default MD5 rule to provide objective-c specific fixits"`
