Test file consist of header and content. Header is separated from content by a line containing at least three equal signs `===`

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
