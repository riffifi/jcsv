# jcsv 0.2.0

## Install from GitHub

From a Ject 1.0 application directory:

```sh
ject add jcsv --git https://github.com/riffifi/jcsv --branch main
ject install --locked
```

A source-only Ject 1.0 CSV reader and writer. No Cargo or system CSV tools needed.

```sh
ject add jcsv --path ../jcsv
```

```ject
import "jcsv" as csv

let rows = csv.parse("name,city\nAda,\"London, UK\"\n")
print rows[1][1]
csv.write("people.csv", rows)
```

- `parse(text, delimiter=",")` and `read(path, delimiter=",")` return nested arrays of strings. They support doubled quotes, quoted newlines, CRLF/LF/CR, a leading UTF-8 BOM, and custom single-character delimiters. A zero-byte file yields no rows; a blank line yields one empty field.
- `stringify(rows, delimiter=",", newline="\r\n")` and `write(path, rows, delimiter=",", newline="\r\n")` emit LF or CRLF and finish each record with a newline. Empty input emits nothing. Cells must be strings; convert numbers explicitly before calling.
- The parser rejects misplaced quotes and unclosed fields. It is not a streaming parser and doesn't infer column types, enforce row widths, or neutralize spreadsheet formulas. Treat data from untrusted sources accordingly when opening exported files in a spreadsheet.

Run `ject check` and `ject test` from this directory.

## Header-based records

```ject
let records = csv.parse_records("name,city\nAda,\"London, UK\"\n")
print records[0]["city"]
```

`parse_records(text, delimiter=",")` and `read_records(path, delimiter=",")`
use the first record as the header and return an array of dictionaries.
Keys are matched exactly (case-sensitive, not trimmed), and cells remain
strings, including empty cells and values such as `007`. Empty input or
a valid header with no data yields `[]`. Empty or duplicate headers and
ragged data rows are rejected rather than silently dropping cells. Error
record numbers are one-based, count the header, and do not count newlines
inside quoted cells. Use `parse` or `read` for headerless or ragged data.
