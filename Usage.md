# Usage

Add one or more **folders**, type a query, and matches stream in as InSearch walks the tree and searches inside each file. Results appear in a **File / Line / Match** table with the matched text highlighted.

## Search modes

Pick a **match mode** from the dropdown:

| Mode | Meaning |
|---|---|
| **Substring** | plain literal text (default) |
| **Regex** | a regular expression — see below |
| **All words** | every space-separated word must appear (AND), in any order |
| **Any words** | any of the space-separated words may appear (OR) |

Plus:

- **Exclude** — a separate field for words that must **not** appear (NOT).
- **Whole word** — match whole words only (word boundaries).
- **Case** — *Smart* (case-insensitive unless your query has an uppercase letter), *Case sensitive*, or *Ignore case*.

### Regex syntax

Regex mode uses Rust's `regex` engine (the same one as ripgrep): character classes, `|`, quantifiers, anchors (`^ $ \b`), groups, `\d \w \s`, and inline flags like `(?i)`. For performance it is linear-time, so **backreferences and look-around are not supported**.

## Line vs. block

- **Line** — one result per matching line.
- **Block** — one result per *timestamp-to-timestamp block*. A line that begins with a timestamp (ISO-8601, syslog, `MM/DD/YYYY`, or epoch) starts a block; following non-timestamped lines (stack traces, pretty-printed JSON, …) belong to it. Ideal for logs.

## Live vs. Watch

- **Live** — search-as-you-type; each change re-scans the chosen folders.
- **Watch** — keep results live as files change. New matches in growing logs appear automatically (log-tailing); removed files drop out.

## Filters

Open **⚑ Filters** to narrow *which files* are searched (this also speeds up scans):

- **Name** — glob (`*.log`) or regex,
- **Extensions** — include and/or exclude lists,
- **Size** — min/max (KB),
- **Modified** — within the last N days.

## Working with results

- **Double-click** a row to open the file in its default app.
- **Right-click** for: *Open*, *Reveal in file manager*, *Copy path*, *Copy matched text*.
- **Export** the visible results to **CSV**, **JSON**, or **plain text**.
- **Filter results** — a box that narrows the current list without re-searching.
- The status bar shows the match count, files scanned, and elapsed time.

## Recent & saved searches

- **🕘 Recent** — reuse a recent query.
- **★ Saved** — save the current query + options + folders under a name and restore it later. Recents and saved searches persist between sessions.

## CLI

`insearch-cli` is a headless search harness:

```sh
insearch-cli <pattern> <root> [more roots...] [--regex] [--gitignore]
```

It prints `path:line: text` for each match and is pipe-friendly (works with `head`, `grep -q`, etc.).

---
© Struis ICT — <https://struisict.com> · [Buy me a coffee ☕](https://buymeacoffee.com/struis112)
