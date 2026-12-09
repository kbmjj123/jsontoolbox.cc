---
title: "JSON String to JSON: Parse, Stringify, Escape and Unescape"
description: "Turn a JSON string into a JSON object, stringify JSON data, and escape or unescape JSON strings in your browser. Covers unescape json, json stringify online, and double-escaped payloads."
category: "json_tools"
date: 2026-12-09
lastmod: 2026-12-09
author: "JSON Toolbox Team"
image: "/blog/cover/en/json-string-to-json-cover.svg"
tags: ["JSON", "JSON Stringify", "JSON Escape", "JSON Parse", "API Debugging", "JSON Unescape"]
locales: ["en"]
promo:
  slug: "json-parse-stringify"
  text: "Work with JSON strings directly:"
  btn: "Open Parse and Stringify"
---

<!-- # JSON String to JSON: Parse, Stringify, Escape and Unescape -->

An API returns a field that looks like JSON, but `JSON.parse` throws. A log line contains `{\"name\":\"Alice\"}` instead of `{"name":"Alice"}`. You paste the value into an editor and see one more layer of backslashes every time you copy it somewhere. These are not syntax errors in the usual sense — they are **representation problems**. The data is intact; it is wrapped in the wrong number of string layers.

This guide separates the three representations that get mixed together, then shows which operation moves you between them. Every step can be done with the [JSON Parse and Stringify](/tools/convert/json-parse-stringify) and [JSON Escape & Unescape](/tools/format/json-escape) tools, both of which run entirely in your browser.

## Three representations that look alike

Before choosing an operation, decide which of these you are actually holding:

| Representation | Example | What it contains |
|---|---|---|
| JSON document | `{"name":"Alice"}` | A real JSON value — here, an object |
| JSON string literal | `"{\"name\":\"Alice\"}"` | One JSON string whose content happens to be JSON text |
| Escaped text inside a string | `\"name\":\"Alice\"` | String content only, without the surrounding quotes |

A JSON document is what most people mean when they say "a JSON object". A JSON string literal is that same document serialized into a string, so the inner quotes are escaped. When a system serializes a value twice, you get a second layer of backslashes. That is why a single payload can look valid in one context and fail in another.

The distinction matters because **each layer needs its own operation**. Unescaping recovers text. Parsing turns text into a value. Stringifying goes the other way. Editing backslashes by hand tends to remove one too many.

## Convert a JSON string to JSON

If you need to convert json string to json — that is, recover the object, array, or primitive value hidden inside a string — use Parse mode in [JSON Parse and Stringify](/tools/convert/json-parse-stringify).

Paste the string and choose how the input should be read. Auto-detect parses once, then unwraps exactly one layer only when the resulting string contains valid JSON. If it does not, the string is treated as the value you wanted. Choose the JSON string literal option when you know there is an extra layer and you want to require it. Some people describe this operation as **unstringify json**, others as **turn string into json** or **json from string**; all three refer to the same direction of travel.

The result type is shown above the output. It may be an object, but it can also be an array, a string, a number, a boolean, or null — a parsed JSON string does not always produce an object. If the input is invalid, the error is reported with a line and column so you can find the exact character.

For a quick **string as json** check with a quoted payload, paste the literal including its outer quotes. A `parsing json string` workflow that starts from a JSON document should skip the string literal mode and use the document mode instead. The tool also works as a `json string parser` when you are inspecting a field copied out of a log or a database column.

### What about doubly escaped JSON

A value that has been serialized twice needs two steps, not one clever regex. Parse or unescape one layer, inspect the result, then decide whether a second layer remains. Repeating the operation blindly can take you past the layer you wanted and leave you with a plain string.

Nested serialization is common in API responses, log fields, environment variables, and configuration values. The feature is intentionally one layer at a time so you can see what each step produced.

## Stringify JSON data

Stringify is the reverse direction: you have a JSON value and need JSON text. In Stringify mode, paste a document, array, or primitive and choose compact output or formatted output with two or four spaces. Compact output suits embedding and transport; formatted output is easier to read.

A `json stringify online` search usually means one of two things: serialize a value to JSON text, or produce a complete quoted string literal for embedding. This tool supports both. Turn on **Include surrounding quotes** and the output becomes a complete JSON string literal, with the inner text escaped and wrapped in double quotes. Leave it off and you get the JSON text itself, which is what most embedding workflows paste directly.

That option is the practical difference between **stringify to json** and producing a string that holds JSON. A query such as **json stringify to json** often arrives from someone who has a stringified payload and wants the value back — in that case the operation you need is Parse, not Stringify. Search boxes also produce the less natural phrasing **json to stringify** for this same reverse task.

The stringify path serializes JSON-compatible values. Because the input must already be valid JSON, JavaScript-specific values such as `undefined`, functions, symbols, `BigInt`, `NaN`, and `Infinity` cannot be entered in the first place. Non-ASCII characters stay as they are and forward slashes are not escaped; there is no Unicode-escaping or slash-escaping option on this page.

For text with real line breaks, a **json multiline string** cannot contain literal newlines inside a JSON string — they must become `\n` sequences. Stringify handles that escaping for you. The same applies when you need **json to encoded string** output for embedding a payload inside another system.

## Escape and unescape: a different layer

Escaping does not parse anything. It changes how characters are written inside a string. A **json escape tool** adds backslash sequences for characters that would otherwise break string syntax: double quotes, backslashes, line breaks, tabs, carriage returns, backspace, and form feed. The inverse operation, **json unescape**, decodes sequences such as `\"`, `\\`, `\n`, `\t`, `\r`, and `\uXXXX` back into the characters they represent. People often search for escape unescape json as a single phrase, but the two directions work on different layers and should be chosen deliberately.

Use [JSON Escape & Unescape](/tools/format/json-escape) when you need to `escape text for json` or decode an escaped field copied from an API response. Choose Escape to encode text, Unescape to decode it, and check the quoting mode before embedding the result — a complete string literal includes the surrounding double quotes, while string content mode returns only the escaped characters inside them.

If your output has too many backslashes, the input was probably already escaped, or the value sits behind more than one string serialization layer. Review the escaping depth and unescape one layer at a time. An `escaped json` value that still looks wrong after one pass usually needs inspection, not another pass.

The escape page also has a `json string escape` mode for string values and a document mode for whole documents. Its `json string unescape` path decodes valid sequences and reports when a valid string contains nothing to decode. Copy the result, or download it as a plain text file when the content is large.

## Parse, stringify, escape: which one do you need

| Your situation | Operation | Tool |
|---|---|---|
| You have a quoted JSON string and want the object | Parse (one layer) | Parse and Stringify |
| You have a JSON value and want JSON text | Stringify | Parse and Stringify |
| You have a JSON value and want a quoted string literal | Stringify with quotes | Parse and Stringify |
| You have raw text that must live inside a JSON string | Escape | JSON Escape & Unescape |
| You have `\"` and `\n` sequences and want readable text | Unescape | JSON Escape & Unescape |
| You have natural language or loose text and want a new JSON structure | Neither — use TXT to JSON | [TXT to JSON](/tools/convert/txt-to-json) |

The last row is worth emphasizing. Parse mode expects JSON-formatted text. It does not invent a structure from arbitrary prose. If you need that, the [TXT to JSON](/tools/convert/txt-to-json) page applies explicit parsing rules instead.

## Browse the result after parsing

Once the string has been parsed, the value is often large or deeply nested. Open it in the [Large JSON Viewer](/tools/view/large-json-viewer) or the [JSON Editor](/tools/format/json-editor) to expand nodes, search by key or path, and inspect the structure without losing the original payload.

If the value failed to parse because of a trailing comma, a comment, or single quotes, that is a syntax problem rather than a layering problem. [JSON Repair](/tools/format/json-repair) handles those cases.

## FAQ

### What does unescape json actually do?

It decodes JSON escape sequences back into the characters they represent. `\"` becomes a double quote, `\\` becomes one backslash, and `\n` becomes a line break. It does not parse the result into an object.

### How is json unescape different from parsing?

Unescaping works on the characters inside a string. Parsing interprets JSON text as a value. A field containing `"{\"name\":\"Alice\"}"` needs unescaping or one parse step to recover the inner text, then a second parse step to produce an object.

### Is there a json escape online tool that does not upload data?

Yes. The escape and unescape page in this site processes input in your browser. No account is required and the text is not sent to a remote service. You should still avoid entering passwords, tokens, or confidential production logs into any browser-based tool.

### Is there an unescape string online or json unescape online tool with a one-layer option?

Yes. Choose Unescape and the one-layer decode option, then inspect the output before repeating. Each serialization layer adds escaping, so decoding more layers than necessary can change the value you wanted.

### Can I unescape json string values from a log file?

Yes. Copy the field containing the escaped string, choose Unescape, and check whether the result becomes readable text or a valid JSON document. If it is still escaped, the value contains more than one serialization layer.

### How do I escape json string content with real line breaks?

Choose Escape and paste the text with actual line breaks. The output replaces them with `\n` sequences. This is also what you need for a json multiline string that must live inside a single JSON string value.

### What does escape text for json protect against?

It prevents a quote, backslash, or control character from changing the syntax of the surrounding string. Without it, a value containing `"` can terminate the string early and make the whole document invalid.

### Is there a json to string online or stringify to json online tool that works locally?

Yes. The Stringify side converts a JSON value into JSON text, with compact or indented output, and can optionally wrap the result as a complete quoted string literal. It runs in your browser and is the reverse of parsing.

### Does stringify json keep my formatting?

No. Stringify produces a new representation. You choose compact output or two-space or four-space indentation; the original whitespace is not preserved.

### Can I stringify to json and get surrounding quotes?

Yes. Enable **Include surrounding quotes** on the Stringify side. With the option off you get the JSON text; with it on you get a complete JSON string literal ready to embed.

### I searched json stringify to json and got confused. Which way is that?

That phrase is used for two different tasks. If you have a quoted payload and want the object, use Parse. If you have an object and want text, use Stringify. Check what you are holding first.

### Can I convert string to json if the text is not JSON at all?

Only if the text follows JSON syntax. Natural language and loosely structured text need explicit parsing rules, which the [TXT to JSON](/tools/convert/txt-to-json) tool provides.

### Does the tool support parsing json string input with nested objects and arrays?

Yes. Parse mode handles objects, arrays, strings, numbers, booleans, and null at the top level, including nested structures inside objects and arrays.

### What is json parse stringify as a workflow?

It is the round trip between JSON text and a JSON value. Parse first to inspect or edit the value, then stringify to produce text again. Whitespace may differ because you choose the output format.

### Can I load input from a URL?

No. The recommended input is pasted text or a local file. Arbitrary URL loading can fail because of CORS and can expose remote or private data to the browser.

### Is my input uploaded to a server?

No. Parsing, stringifying, escaping, and unescaping all happen in your browser. There is no account and no remote processing step.

## Start with the representation, not the symptom

When a payload looks wrong, identify the layer first. If you need the value behind a string, parse one layer. If you need text to embed, stringify or escape. If you need to recover characters from escapes, unescape. The [JSON Parse and Stringify](/tools/convert/json-parse-stringify) and [JSON Escape & Unescape](/tools/format/json-escape) tools cover all four directions without sending your data anywhere.
