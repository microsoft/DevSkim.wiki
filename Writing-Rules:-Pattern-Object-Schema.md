The pattern object is the mechanism to detect an actual issue in code.  It is used both as part of the base [Rule object](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Rule-Object-Schema) and as part of the optional [fix_its](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-FixIt-Object-Schema) and [conditions](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Conditional-Object-Schema) arrays within a rule.  It's use within the rule object is to hone in on the initial potentially vulnerable pattern.  If further refinement is necessary, the conditions array uses pattern objects to find additional patterns that either must, or must not be present to consider the initial code vulnerable.  The fix_its array defines logic to convert the vulnerable code into safe code, with the pattern defining the specific code that should be changed.

## Schema
{  
"pattern": type=string  
Required Value  

"type": type=enum (string)  
Required Value  

"modifiers": type=array of enum values (string)  
Optional Value (default is no flags)  

"scopes": type=array of enum (string)  
Optional Value, default is "code"  

"_comment": type=string  
Optional Value  
}


## Definitions of each Key/Value Pair