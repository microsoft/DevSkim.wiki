```console
Usage: devskim pack [arguments] [options]

Arguments:
  [path]    Path to rules
  [output]  Output file

Options:
  -?|-h|--help  Show help information
  -i|--indent   Indent the output json
```

**Pack** command produces single `.json` that contains all the rules in the given directory. This command is useful for distribution of (custom) rules.

```console
# Outputs raw json
devskim pack /home/user/my/rules/ all-rules.json

# Outputs indented json
devskim pack /home/user/my/rules/ all-rules.json -i
```

