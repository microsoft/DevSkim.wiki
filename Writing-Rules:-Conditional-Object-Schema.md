## Schema

```
{
    "pattern": type=Pattern  
    Required Value 

    "search_in": type= string (only specific values are accepted, but it isn't a traditional enum)
    Optional Value, default is "finding-region(0,0)"     

    "modifiers": type=array of enum values (string)  
    Optional Value (default is no flags)     

    "negate_finding": type=boolean
    Optional Value, default is false 

    "_comment": type=string  
    Optional Value  
}
```
