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
