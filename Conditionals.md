Some thoughts on writing conditions:

```
"conditions": [ {
	"value": {
		"search_in": "finding-only" | "finding-region(-10,10)",
			default = finding-region(0,0)
		"pattern": 
		{
			"pattern": "noreferrer|noopener",
			"type": "regex",
			"subtype": [
			   "function-call"
			]
		} ,       
			required
		"case_sensitive": true|false,
			default = true
		"negate_finding": true|false,
			default = false
   }
}
```