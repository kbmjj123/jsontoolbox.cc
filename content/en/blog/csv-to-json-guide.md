---
title: "CSV to JSON: Convert Spreadsheet Rows into a JSON Array"
description: "Convert CSV to JSON online with a worked example: headers, delimiters, quoted fields, type inference and ragged rows. Also covers JSON to CSV for Excel, all in your browser."
category: "json_tools"
date: 2026-12-09
lastmod: 2026-12-09
author: "JSON Toolbox Team"
image: "/blog/cover/en/csv-to-json-guide-cover.svg"
tags: ["CSV", "JSON", "CSV to JSON", "JSON to CSV", "Data Conversion", "Excel"]
locales: ["en"]
promo:
  slug: "csv-to-json"
  text: "Convert a CSV file in your browser:"
  btn: "Open CSV to JSON"
---

<!-- # CSV to JSON: Convert Spreadsheet Rows into a JSON Array -->

An export lands in your inbox as `users.csv`. Your API expects a JSON array. Between those two shapes there are four decisions that quietly change the result: which character separates columns, whether the first line is a header, how quoted fields are parsed, and whether `"30"` should stay a string or become the number `30`. A CSV to JSON conversion that skips those decisions produces data that looks right and fails later.

This guide walks through one concrete file, shows the exact output, and names every rule that affects it. The steps use the [CSV to JSON converter](/tools/convert/csv-to-json), which parses locally in your browser. If you arrived here looking for a CSV to JSON formatter, the useful distinction is that formatting is the last step: the parse has to be correct before any pretty-printing matters.

## What a CSV to JSON array actually looks like

Start with four columns and two data rows:

```csv
name,age,city,active
Alice,30,Paris,true
Bob,25,Berlin,false
```

With the default settings, the result is:

```json
[
  {
    "name": "Alice",
    "age": "30",
    "city": "Paris",
    "active": "true"
  },
  {
    "name": "Bob",
    "age": "25",
    "city": "Berlin",
    "active": "false"
  }
]
```

Every data row becomes one object. Header cells become property names. Every value is a string, including `30`, `true` and `false`, because type inference is off by default. That is the whole contract of a CSV to JSON array: a flat list of objects with one key per column. Getting JSON from CSV is mostly a key-naming problem, not a data problem.

A CSV JSON converter cannot invent structure that the file does not contain. There is no nesting, no grouping, and no single root object wrapping the array. If your target schema needs `user.profile.city`, you have to reshape the array in your own code after the conversion.

## Step by step: convert CSV to JSON online

You can convert CSV to JSON online in five steps. When you use a CSV to JSON converter online, do them in this order, because later settings depend on the earlier parse.

1. Paste the CSV text or open a `.csv`, `.tsv` or `.txt` file.
2. Set the delimiter.
3. Decide whether the first row is a header.
4. Review the row preview.
5. Choose value handling, then copy or download the JSON.

### Choose the delimiter, including TSV

The converter offers comma, semicolon, tab, pipe and Auto. Auto counts separator characters that appear outside double-quoted sections, so a comma inside `"Doe, Jane"` does not inflate the count. Treat it as a convenience rather than a guarantee: exports from European locales frequently use semicolons, and a file with mixed punctuation is genuinely ambiguous. Select the delimiter manually when the preview looks wrong.

A CSV to JSON converter tool that also reads tabs handles TSV files without a separate utility. TSV to JSON conversion is the same operation with a different separator: open the `.tsv` file, pick Tab, and each tab-separated row becomes one object. Semicolon and pipe cover most other delimited exports.

### Decide whether the first row is a header

With First row is header enabled, the first line supplies the property names. Empty header cells are replaced with generated names. With it disabled, every line including the first becomes a data row and the converter generates column names `column_1`, `column_2`, continuing from 1.

If the header row is present but every cell in it is empty, the converter stops and reports that no usable headers were found, instead of silently emitting objects with meaningless keys. Generated names work, but they are much harder to read in a downstream API payload, so fixing the header in the source file is usually the better move.

### Read the preview before exporting

The preview shows the parsed columns, the first 10 rows, and the resolved delimiter. It also highlights rows whose column count differs from the header. Check three things there: that a quoted comma did not split a field, that multiline text stayed inside one row, and that the header names are the ones you expect. This is the point where a CSV to JSON conversion is cheapest to correct.

### Set value handling: trim, empty cells, type inference

Three options control the values:

Trim values removes surrounding whitespace before anything else happens. Empty as null turns empty cells into JSON `null` instead of `""`. Infer basic types is off by default and, when enabled, recognises only lowercase `true` and `false` plus plain integers and decimals such as `30` and `-1.25`.

That last rule is deliberately narrow. `TRUE`, `NULL`, `1e5`, `.5`, `+5` and `null` stay strings. An identifier like `00123` does match the integer pattern and becomes `123`, so its leading zeros are lost. Disable type inference whenever identifiers, postal codes or account numbers matter; keep it on when you genuinely want numeric fields. After conversion, the Indent option re-renders the same parsed array with 2 or 4 spaces without changing any values.

## Quoted fields, embedded commas and line breaks

CSV is not simply `split(',')`. A field wrapped in double quotes may contain the delimiter, a line break, or an escaped quote written as `""`. For example:

```csv
name,note
"Doe, Jane","Said ""hello""
over two lines"
```

The parser walks the text character by character and tracks whether it is inside quotes, so the comma in `Doe, Jane` belongs to the name, the doubled quotes become one literal `"`, and the newline stays inside the note field. It produces two rows, not three. Malformed quoting can still change how rows are split, which is why the preview exists.

Encoding matters too. Save exports as UTF-8; accented characters and CJK text in a legacy single-byte encoding will arrive as replacement characters before the parser ever sees them.

## Empty cells, leading zeros and ragged rows

An empty cell is `""` by default and `null` when Empty as null is on. Those are different values for most schemas, so pick the one your receiving application expects rather than the one that looks tidier.

Ragged rows are rows whose column count differs from the header. Conversion still runs: missing cells are padded with the empty-value policy, extra values are ignored, and a warning reports the problem. The preview highlights the affected rows. This is a permissive behaviour, not a validation failure, so a manually edited file with a stray comma will produce a syntactically valid array with quietly shifted fields. Fix the source before using the output.

## What this converter does not do

It always writes a JSON array of flat objects. There is no nested-key mapping, so a header called `user.name` stays one property named `user.name`. There is no JSONL or NDJSON mode; JSON Lines writes one JSON object per line for streaming pipelines, and the separate [JSON to JSONL](/tools/convert/json-to-jsonl) tool handles that format. There is no schema validation against the output; if you need to check the resulting objects against a contract, use the [JSON Schema validator](/tools/format/json-schema-validator).

Large files are also bounded by browser memory and by rendering the preview. For very large exports, a local or streaming script is more reliable than pasting the whole file into a page.

## Going the other way: JSON to CSV for Excel

A lot of searches that start with CSV end up needing the reverse. A JSON to CSV conversion takes an array of objects and writes a table, and the [JSON to CSV converter](/tools/convert/json-to-csv) is the right tool for that direction. It lets you choose which fields to export, flatten nested objects, pick a delimiter, and write UTF-8 with a BOM so Excel reads accented characters correctly.

That flattening step is what makes nested JSON to CSV workable: `user.profile.city` becomes a single column instead of an object that a spreadsheet cannot display. A JSON array to CSV export also needs a decision about records with different keys, because CSV has one fixed header row. If you want to know how to convert JSON to CSV for Excel without garbled text, the short answer is to flatten first, select the columns you need, and keep the BOM option enabled.

You can convert a JSON file to CSV inside Excel with Power Query, or convert JSON to CSV in Excel by importing and reshaping, but a dedicated JSON CSV converter is faster when the input is already a clean array. A JSON to CSV converter online is also the simpler route when the file contains data you would rather not hand to a third-party service. The same result opens in Google Sheets, since both read plain delimited text.

For an `.xlsx` workbook rather than a text file, use [Excel to JSON](/tools/convert/excel-to-json), which reads the sheet directly and returns one object per row.

## Privacy: conversion stays in your browser

Both directions parse and serialise locally. Files are not uploaded, there is no account, and the page makes no request containing your data. That makes a CSV to JSON converter online usable for customer exports and internal records, with the same caution you would apply to any browser tool: avoid pasting secrets into a page you do not control, and close the tab when you are done.

If you want to inspect or edit the resulting array rather than just download it, open it in the [JSON editor](/tools/format/json-editor), or use [JSON Parse and Stringify](/tools/convert/json-parse-stringify) when the output arrived as a quoted string from a log.

## FAQ

### What is the difference between a CSV to JSON converter and a CSV parser?

A parser turns text into rows and columns. A CSV to JSON converter does that plus three more things: it names the keys, applies value rules, and serialises the result as a JSON array. The parser is the part most likely to surprise you; the serialisation is deterministic.

### Can I convert CSV to JSON online without uploading the file?

Yes. An online CSV to JSON converter that runs client-side reads the file through the browser's file input and never sends it to a server. Check that the preview updates as you change settings — that is a good sign the work is happening locally.

### Is there a free CSV to JSON converter online with no signup?

Yes, this one is free and needs no account. You can paste or open a file, adjust the delimiter and header options, preview the rows, and download `converted.json`.

### How do I convert a TSV file to JSON?

Open the `.tsv` file, choose Tab as the delimiter, and keep First row is header on if it has one. TSV to JSON uses the same value rules as CSV; only the separator changes.

### What happens when the CSV has no header row?

Turn off First row is header. The converter generates `column_1`, `column_2` and so on, and treats the first line as data. Empty header cells get generated names too.

### Why are my numbers still strings after conversion?

Type inference is off by default, so every cell stays a string. Enable Infer basic types to convert lowercase `true` / `false` and plain integers or decimals. Values such as `TRUE`, `NULL` and `1e5` remain strings by design.

### Will leading zeros survive the conversion?

Only with type inference off. With it on, `00123` matches the integer pattern and becomes `123`. Keep inference off for identifiers, postal codes and account numbers.

### Can CSV columns become nested JSON properties?

No. Every column is a top-level property, and a header such as `user.name` stays a single dotted key. Reshape the array in your own code if the target schema requires nested objects.

### Can I get JSON Lines instead of a JSON array?

Not from this page. It always writes an array; use JSON to JSONL for one object per line.

### What does a CSV to JSON converter tool do with ragged rows?

It still converts: missing cells are padded, extra values are ignored, a warning is shown, and the preview highlights the affected rows. Treat that as a prompt to fix the source file, not as a clean result.

### Does the converter handle quoted fields with commas and line breaks?

Yes. Quoted fields may contain the delimiter, embedded newlines, and doubled double quotes. Check the preview for malformed quoting, which can still change how rows split.

### How to convert JSON to CSV for Excel without garbled characters?

Use the JSON to CSV converter, flatten nested objects, select the fields you need, and keep the UTF-8 with BOM option. A JSON to CSV converter online with those options produces a file Excel opens with accented text intact.

### Is there a JSON to CSV conversion tool for nested data?

Yes — enable flattening on the JSON to CSV converter. Nested objects become extra columns with dotted names, which is what a spreadsheet needs. A JSON to CSV conversion cannot keep arbitrary depth without a naming rule.

### Can I convert JSON to CSV online for Google Sheets?

Yes. CSV is plain delimited text, so the same export opens in Google Sheets. Pick a comma delimiter and UTF-8, and import the file as text if your sheet tries to reinterpret dates or leading zeros.

### Is there a convert JSON to CSV tool that works locally?

Yes. The JSON to CSV converter runs in your browser, like the CSV to JSON one, with no upload and no account.

## Start with the shape you need

Most CSV headaches are not syntax errors. They are mismatched assumptions about headers, delimiters and types. Decide the target shape first — an array of flat objects with string values, or typed fields — set those four options deliberately, and read the preview before you download. When the direction reverses, flatten deliberately and keep the encoding intact. Both tools are browser-only, so you can iterate on a real export without sending it anywhere.
