The rule format has fields for built in self-tests using the `must-match` and `must-not-match` fields, which contain strings that the rule is expected to match or expected to not match, respectively. These self-tests are executed when rules are verified using the [[Verify Command]].

## Example

```json
"must-match": [
    "gets(string);"
],
"must-not-match": [
    "fgets(string);",
    "gets_s(string);"
]
```

## Reference

- [[Rule-Object-Schema]]
