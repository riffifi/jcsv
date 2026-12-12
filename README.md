# jcsv 0.1.0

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
