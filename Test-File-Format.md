Test file is a plain text file with `.test` extension that consist of header and content. 
Header is separated from content by a line containing at least three equal signs `===`. While header has a specific format, content is a free form text. See following example of the test file.

**c_api.test**
```
language: c, cpp
line: 6 expect DS185832
line: 7 expect DS141863, DS137138
================================
int main()
{
   char src[40];
   char dest[100];

   strcpy(dest, src); 
   strcat(dest, "http://localhost");
}
```
## Naming and Directory Structure

Test files are stored together with rules and usually organized under `/tests` directory. Structure of directories is not specified, but test files must have a `.test` extension. 

Name of the test file can consists of rule ID in which case the header of the file can be simplified. See below.

## Header

Header contains of following optional parameters

### language:

Parameter defines language(s) in which the content is written. In case of multiple values each language is separated by comma `,`

```
language: c
```

```
language: c, cpp, objective-c
```
