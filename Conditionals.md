Some thoughts on writing conditions:

```
"conditions": [ {
	"value": {
		"search-in": "finding-only" | "finding-region(-10,10)",
			default = finding-region(0,0)
		"patterns": 
		{
			"pattern": "noreferrer|noopener",
			"type": "regex",
			"subtype": [
			   "function-call"
			]
		} ,       
			required
		"case-sensitive": true|false,
			default = true
		"negate-finding": true|false,
			default = false
   }
}
```