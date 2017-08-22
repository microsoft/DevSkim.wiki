Each rules file is an array of one or more Rules object, conforming to the following Schema:

{  
"id" : type=string   
Required Value   
Unique Value  

"name": type=string  
Required Value   

"overrides": type=array of string  
Optional Value  

"tags": type=array of strings  
Optional value, no default value  

"applies_to": type=array of strings  
Optional value, no default value \(default behavior is applies to everything\)  

"severity": type=enum \(string\)  
Required Value  

"description": type=string  
Required Value  

"recommendation": type=string  
Required Value  

"rule_info": type=string  
Required Value 

"patterns": type=array of [Patterns](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Pattern-Object-Schema)  
Required Value  
 
"conditions": type=array of [Conditions](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-Conditional-Object-Schema)  
Optional Value  

"fix_its": type=array of [Fix_its](https://github.com/Microsoft/DevSkim/wiki/Writing-Rules:-FixIt-Object-Schema)   
Optional Value  

"_comment": type=string  
Optional Value  
}
