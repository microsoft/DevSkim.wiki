DevSkim's detection logic is based on regular expressions (using JavaScript/C# RegEx syntax) and can trigger additional patterns for further refinement after an initial match. Writing rules for a language not currently supported is possible.

## Basic Rule Anatomy

Rules files are written in JSON. They consist of a high level `rule` object containing an array of `pattern` objects, which define regular expressions used for an initial match.

Patterns may also define an array of `condition` objects with additional patterns that must all be satisifed to verify a finding. 

Lastly, patterns may define `fix_its` which contain logic to convert vulnerable code into safe code.

## Advanced Rule Features

- [Structured Data Queries](https://github.com/microsoft/ApplicationInspector/wiki/3.6-Structured-Data-Queries-(XPath,-JSONPath,-YamlPath))
- [Depends On Tags](https://github.com/microsoft/ApplicationInspector/wiki/3.7-Depends-On-Tags)

## Default Rules

The built in rules that are published with DevSkim can be found  [in the DevSkim repository](https://github.com/Microsoft/DevSkim/blob/main/rules/default). 

## Sample Rule

See [[Sample Rule]] for a detailed rule sample.

## API

The [[API]] page provides a complete view of the Rule structure.

## Reference

- [[Testing Rules]]