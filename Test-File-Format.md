Test file is a plain text file with `.test` extension that consist of header and content. 
Header is separated from content by a line containing at least three equal signs `===`. While header has a specific format, content is a free form text. See following example of the test file.

**c_api.test**
```
language: c, cpp
line: 6 expect DS185832
line: 7 expect DS141863, DS137138
==================================
int main()
{
   char src[40];
   char dest[100];

   strcpy(dest, src);                // This line is expected to be flagged
   strcat(dest, "http://localhost"); // This line too
}
```
## Naming and Directory Structure

Test files are stored together with rules and usually organized under `/tests` sub-directory. Structure of directories is not specified, but test files must have a `.test` extension. 

Name of the test file can consists of rule ID in which case the header of the file can be simplified. See below.

## Header

Header contains of following optional parameters

### language:

Parameter defines language(s) in which the content is written. In case of multiple values each language is separated by comma `,`. If `language:` parameter is missing *DevSkim* will try to autodetect the appropriate language from file name.

```
language: c
```
or
```
language: c, cpp, objective-c
```

### line:

Parameter `line:` defines at which line the issue is expected. Lines are counted from the `===` delimiter starting with **1**. Parameter has a following format

```
line: <line_number> expect <rule_id>
```
for example
```
line: 6 expect DS185832
```

In case of multiple issues being expected on one line, rule IDs can be separated by a comma `,`. Multiple `line:` parameters with the same line number are also possible. 

Following examples have identical functionality:
```
line: 7 expect DS141863, DS137138
```
```
line: 7 expect DS141863
line: 7 expect DS137138
```

## Simplified Header

Header can be simplified when rule ID is used for the test file name. *DevSkim* wile take the rule ID and use it to complete any information missing from the header.

Following example is a valid test file, where content language is taken from the rule's `applies_to` section. Every `line:` parameter without rule ID specified, will use the rule ID from the file name.

**DS154189.test**
```
line: 3
line: 4 
==========
int main()
{
   printf("Hello");
   printf("World!");
}
```