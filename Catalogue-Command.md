```console
Usage: devskim catalogue [arguments] [options]

Arguments:
  [path]    Path to rules
  [output]  Output file

Options:
  -?|-h|--help  Show help information
  -c|--column   Column in catalogue
```

*Catalogue* command produces `.csv` file catalogue of rules in the given directory. This command is useful to get a better (list like) view on the rules and their properties. Following command produces simple list of rules in the directory.

```console
devskim catalogue /home/user/my/rules/ /home/user/catalogue.csv
```

The newly created file `catalogue.csv` will look like this:

```console
"id"
"DS188250"
"DS128921"
"DS175862"
.
.
.
.
"DS109501"
"DS106863"
"DS106864"
"DS106865"
```

## Custom columns

In order to see other properties beside `id`, the `-c|--column` switch is being used. Each `-c|--column` switch defines rule property to be added.

```console
devskim catalogue /home/user/my/rules/ /home/user/catalogue.csv -c id -c name -c severity
```

In this case, newly created file `catalogue.csv` will look like this:

```console
"id","name","severity"
"DS188250","Missing initialization vector","Important"
"DS128921","Hardcoded initialization vector size","Moderate"
"DS175862","Do not use the mcrypt module, use OpenSSL instead.","Moderate"
"DS109501","Do not use the 3DES symmetric block cipher.","Moderate"
"DS106863","Do not use the DES symmetric block cipher.","Critical"
.
.
.
"DS114352","Encryption Marked 'Optional'","Important"
"DS181865","Disabled certificate validation","Critical"
```