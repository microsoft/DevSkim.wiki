The **Analyze** command scans the source directory for potential issues, using default or external set of rules. If the `-O` argument is provided output will be written to the provided filename. If `-O` is not provided, DevSkim will output the scan report to stdout.

## Syntax

```console
Usage: devskim analyze <args>

  -r                            Comma separated list of paths to rules files to use

  --rule-ids                    Comma separated list of rule IDs to limit analysis to

  --ignore-rule-ids             Comma separated list of rule IDs to ignore

  --languages                   Path to custom json formatted Language file to specify languages, when specified comments must also be specified

  --comments                    Path to custom json formatted Comments file to specify languages, when specified languages must also be specified

  -I, --source-code             Required. Path to a directory containing files to scan or a single file to scan

  -O, --output-file             Filename for result file, uses stdout if not set.

  -o, --output-format           (Default: %F:%L:%C:%l:%c [%S] %R %N) Format for output text.

  -f, --file-format             (Default: sarif) Format type for output. [text|sarif]

  -s, --severity                (Default: Critical Important Moderate BestPractice ManualReview) Comma-separated Severities to match

  --confidence                  (Default: High Medium) Comma-separated Severities to match

  -g, --ignore-globs            (Default: **/.git/** **/bin/**) Comma-separated Globs for files to skip analyzing

  -d, --disable-supression      Disable comment suppressions

  --disable-parallel            Disable parallel processing

  -i, --ignore-default-rules    Ignore default rules

  --suppress-standard-error     Suppress output to std err

  -c, --crawl-archives          Analyze files contained inside of archives

  -E                            Use exit code for number of issues. Negative on error.

  --base-path                   Specify what path to root result URIs in Sarif results with. When not set will generate paths relative to the source directory (or directory containing the source file specified)

  --absolute-path               Output absolute paths (overrides --base-path).

  --suppress-error              Don't output to stderr

  --skip-git-ignored-files      Set to skip files which are ignored by .gitignore. Requires git to be installed.

  --skip-excerpts               Set to skip gathering excerpts and samples to include in the report.

  --help                        Display this help screen.

  --version                     Display version information.
```

## Example

```console
# Easiest way to scan
devskim analyze -I /home/user/myproject
```

## Custom rules and severity

In order to look only for issues with certain severity (critical, important etc..) there is a `-s|--severity` switch. See the following example:

```console
devskim analyze /home/user/myproject --severity critical,important
```

To use custom rules, use the `-r` argument to provide a comma separated list of either directories containing rule files or individual rule files.  To use only custom rules, make sure to specify `--ignore-default-rules`.

```console
# use default rules AND custom rules
devskim analyze /home/user/myproject -r /my/rules/directory -r /my/other/rules

# use only custom rules
devskim analyze /home/user/myproject -r /my/rules/directory -r /my/other/rules -i
```

If your rules cover a language that DevSkim does not natively support you can add support for detecting comments and create rules for a language by specifying custom `languages.json` and `comments.json` files.  These are paired and must always either both or neither be provided.

## Output file and format

DevSkim scan results can be stored in a file in several formats [text, json, [sarif](https://rawgit.com/sarif-standard/sarif-spec/master/Static%20Analysis%20Results%20Interchange%20Format%20(SARIF).html)], the default format is Sarif.

```console
# Scan and output Sarif
devskim analyze -I /home/user/myproject results.sarif

# simple output to a file (text)
devskim analyze /home/user/myproject results.txt -f text

# simple output to a file (json)
devskim analyze /home/user/myproject results.txt -f json
```

### Custom output format

If the output format is `text` it can be customized using the `-o|--output-format` switch.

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
