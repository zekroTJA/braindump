---
title: awk
tags: []
created: 2026-12-27T09:36:22Z
updated: 2026-12-27T09:37:41Z
---

## Overview
AWK is a standard tool on every POSIX-compliant UNIX system, perfect for text-processing tasks and scripting. It has a C-like syntax but without mandatory semicolons, manual memory management, or static typing.

## Why use AWK?
- **Readability**: AWK is easier to read than Perl.
- **Simplicity**: Ideal for simple text-processing scripts that read files line by line and split on delimiters.
- **Flexibility**: Can be called from a shell script or used as a standalone scripting language.

## Syntax Basics
AWK programs consist of a collection of **patterns** and **actions**.
```awk
pattern1 { action; }
pattern2 { action; }
```
- There is an implied loop; AWK automatically reads and parses each record of each file supplied.
- Records are split by the `FS` delimiter (defaults to whitespace).
- `FS` can be assigned on the command line (`-F C`) or in the `BEGIN` pattern.

## Special Patterns
- **BEGIN**: Runs before any files are read. Used for preliminary set-up code.
- **END**: Runs after processing all files (or standard input). Used for final reports or cleanup.

## Variables
- Variables are global; no need to declare them.
- **$0**: The entire current line.
- **$1, $2, ...**: Fields (split by `FS`).
- **NF**: Number of fields in the current line.
- **NR**: Number of records (lines) seen so far.
- **FILENAME**: Name of the file being processed.
- **ARGV**: Special array containing command-line arguments.
- **ARGC**: Number of command-line arguments.

## Control Structures
- **if/else**: Standard conditional logic.
- **while**: Loop while a condition is true.
- **for**: Standard C-style for loop.
- **ternary operator**: `condition ? true_value : false_value`.

## Arrays
- **Associative Arrays**: All arrays in AWK are associative.
  ```awk
  arr[0] = "foo";
  assoc["foo"] = "bar";
  ```
- **Multi-dimensional Arrays**: Supported with some limitations.
  ```awk
  multidim[0,0] = "foo";
  ```
- **Membership Test**: `if ("key" in array)`
- **Traverse Keys**: `for (key in array) { ... }`

## Functions
### Arithmetic
- `sin()`, `cos()`, `atan2()`, `exp()`, `log()`, `sqrt()`, `int()`, `rand()`, `srand()`.
- Operators: `+`, `-`, `*`, `/`, `%`, `^`, `+=`, `-=`, `*=`, `/=`, `%=`.

### String
- `sub(regex, replacement, string)`: Replace first instance.
- `gsub(regex, replacement, string)`: Replace all instances.
- `match(string, regex)`: Search for regex.
- `split(string, array, delimiter)`: Split string into array.
- `sprintf(format, ...)`: Format string.
- `substr(string, start, length)`: Extract substring.
- `length(string)`: Get string length.
- `tolower(string)`, `toupper(string)`: Case conversion.

### Input/Output
- `print`: Print to stdout (default argument is `$0`).
- `printf(format, ...)`: Formatted printing.
- File I/O:
  ```awk
  outfile = "/tmp/file.txt"
  print "data" > outfile  # Write
  close(outfile)          # Close
  getline var < infile    # Read from file
  ```
- Shell Execution:
  ```awk
  system("command")       # Run shell command
  getline var < "command" # Read from command pipe
  ```

## Examples

### Print with padding
```bash
echo "foo bar" | awk '{ printf "|%-5s|%5s|\n", $1, $2 }'
# Output: |foo  |  bar|
```

### Calculate Average Age
Reads a file where each line is `Name Age`.
```awk
BEGIN {
    print "What name would you like the average age for?";
    getline name < "/dev/stdin";
}

$1 == name {
    sum += $3;
    nlines++;
}

END {
    if (nlines)
        print "The average age for " name " is " sum / nlines;
}
```

## Resources
- [Learn X in Y Minutes: AWK](https://learnxinyminutes.com/awk/)
- [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/)
- [AWK one-liner collection](https://wiki.alpinelinux.org/wiki/AWK_one-liner_collection)
- [AWK AlpineLinux Wiki](https://wiki.alpinelinux.org/wiki/AWK)
