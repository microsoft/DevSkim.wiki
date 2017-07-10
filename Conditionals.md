Some thoughts on writing conditions:

```
"conditions": [ {
	"type": "regex",
	"value": {
		"search-in": "finding-only" | "finding-region(-10,10)",
			default = finding-region(0,0)
		"pattern": "/noopener|noreferrer/",
			required
		"case-sensitive": true|false,
			default = true
		"negate-finding": true|false,
			default = false
   }
}
```