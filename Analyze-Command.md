```console
Usage: devskim analyze [arguments] [options]

Arguments:
  [path]    Path to source code
  [output]  Output file

Options:
  -?|-h|--help                  Show help information
  -f|--file-format              Output file format: [text,json,sarif]
  -o|--output-format            Output text format
  -s|--severity                 Severity: [critical,important,moderate,practice,manual]
  -g|--ignore-globs             **/.git/**,**/bin/**
  -d|--disable-suppression      Disable suppression of findings with ignore comments
  --disable-parallel            Disable parallel processing.
  -r|--rules                    Path to rules files to use. Comma delimited.
  -i|--ignore-default-rules     Ignore rules bundled with DevSkim
  -e|--suppress-standard-error  Suppress output to standard error
  -c|--crawl-archives           Enable crawling into archives when processing directories.
  -E                            Use the exit code to indicate number of issues identified.

Output format options:
%F      file path
%L      start line number
%C      start column
%l      end line number
%c      end column
%I      location inside file
%i      match length
%m      match
%R      rule id
%N      rule name
%S      severity
%D      issue description
%T      tags(comma-separated)
```

**Analyze** command scans the source directory for potential issues, using default or external set of rules. Detected issues in source files are displayed to **standard error output**. If not specified the default severity levels for issues are _[critical, important, moderate, practice]_.

```console
# Easiest way to scan
devskim analyze /home/user/myproject
```

## Custom rules and severity

In order to look only for issues with certain severity (critical, important etc..) there is a `-s|--severity` switch. See the following example:

```console
devskim analyze /home/user/myproject --severity critical,important
```

When using custom rules the `-r|--rules` switch needs to be used. Each `--rules` switch defines a directory with rules. In case of using the external rules only the `-i|--ignore-default-rules` switch is used to prevent DevSkim from loading the default set of rules.

```console
# use default rules AND custom rules
devskim analyze /home/user/myproject -r /my/rules/directory -r /my/other/rules

# use only custom rules
devskim analyze /home/user/myproject -r /my/rules/directory -r /my/other/rules -i
```

## Output file and format

DevSkim scan results can be stored in a file in several formats [text, json, [sarif](https://rawgit.com/sarif-standard/sarif-spec/master/Static%20Analysis%20Results%20Interchange%20Format%20(SARIF).html)]. If no output file is specified, then **standard output** is being used.

```console
# simple output to a file (text)
devskim analyze /home/user/myproject results.txt

# simple output to a file (text) explicit
devskim analyze /home/user/myproject results.txt -f text

# simple output to a file (json)
devskim analyze /home/user/myproject results.txt -f json

# simple output to a file (sarif)
devskim analyze /home/user/myproject results.txt -f sarif
```

### Custom output format

Output format can be customized using `-o|--output-format` switch. In case `text` format the switch accepts free formated text where special control sequences are being replaced with issue specific information. 

```console
# Output file name and issue number 
devskim analyze /home/user/myproject results.txt -f text -o "%F [%R]"

# Output file name, line and column and issue name
devskim analyze /home/user/myproject results.txt -f text -o "%F:%L:%C - %N"

# Output into .csv file
devskim analyze /home/user/myproject results.txt -f text -o "%F,%L,%C,%R"
```

When using `json` format, the `--output-format` switch is used to specify the list of json object properties

```console
# Output file name and issue number 
devskim analyze /home/user/myproject results.json -f json -o %F%R

# Output file name, line and column and issue name
devskim analyze /home/user/myproject results.json -f json -o %F%L%C%N
```

### Exclude files using globs
Use the `-g` option to specify Glob patterns to skip files with.
```
devskim analyze /home/user/myproject results.sarif -f sarif -g **/bin/**,**/obj/**,**/.git/**
```