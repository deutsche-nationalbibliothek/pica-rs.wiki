# Commands

## cat

```bash
$ pica cat --help
Concatenate records from multiple files.

USAGE:
    pica cat [FLAGS] [OPTIONS] <filenames>...

FLAGS:
    -h, --help            Prints help information
    -s, --skip-invalid    skip invalid records
    -V, --version         Prints version information

OPTIONS:
    -o, --output <file>    Write output to <file> instead of stdout.

ARGS:
    <filenames>...
```

## print

```bash
$ pica print --help

Print records in human readable format.

USAGE:
    pica print [FLAGS] [OPTIONS] [FILENAME]

FLAGS:
    -h, --help            Prints help information
    -s, --skip-invalid    skip invalid records
    -V, --version         Prints version information

OPTIONS:
    -o, --output <file>    Write output to <file> instead of stdout.

ARGS:
    <FILENAME>

$ echo -e "002@ \x1f0Tp1\x1e003@ \x1f012345679\x1e" | pica print
002@ $0 Tp1
003@ $0 123456789

```

## filter
```bash

$ pica filter --help

Filter records by whether the given query matches.

USAGE:
    pica filter [FLAGS] [OPTIONS] <query> [filename]

FLAGS:
    -h, --help            Prints help information
    -v, --invert-match    Filter only records that did not match.
    -s, --skip-invalid    skip invalid records
    -V, --version         Prints version information

OPTIONS:
    -o, --output <file>    Write output to <file> instead of stdout.

ARGS:
    <query>       A query expression used for searching.
    <filename>    

$ echo -e "002@ \x1f0Tp1\x1e003@ \x1f012345679\x1e"
    | pica filter -s "(003@.0 == 123456789 || 003@.0 == 234567890) && 002@.0 == Tp1"
    | pica print
002@ $0 Tp1
003@ $0 123456789

```

## sample

```bash
Selects a random permutation of records

USAGE:
    pica sample [FLAGS] [OPTIONS] <sample-size> [filename]

FLAGS:
    -h, --help            Prints help information
    -s, --skip-invalid    skip invalid records
    -V, --version         Prints version information

OPTIONS:
    -o, --output <file>    Write output to <file> instead of stdout.

ARGS:
    <sample-size>
    <filename>
```

## json

```bash
Serialize records to JSON.

USAGE:
    pica json [FLAGS] [OPTIONS] [filename]

FLAGS:
    -h, --help            Prints help information
    -s, --skip-invalid    skip invalid records
    -V, --version         Prints version information

OPTIONS:
    -o, --output <file>    Write output to <file> instead of stdout.

ARGS:
    <filename>
    
$ echo -e "003@ \x1f0123456789\x1fab\x1e" | pica json | jq .
[
  [
    {
      "tag": "003@",
      "occurrence": "",
      "subfields": [
        {
          "code": "0",
          "value": "123456789"
        },
        {
          "code": "a",
          "value": "b"
        }
      ]
    }
  ]
]
```
