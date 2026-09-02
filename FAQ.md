# FAQ

**Is the search regex-compatible?**
Yes — choose **Regex** as the match mode. It uses Rust's `regex` engine (character classes, `|`, quantifiers, anchors, groups, `(?i)` flags). Backreferences and look-around aren't supported (a linear-time performance guarantee). See [Usage](Usage#regex-syntax).

**How do I search a folder straight from Explorer?**
Enable it once in **⚙ Settings → Explorer integration**, then right-click a folder → **Search with InSearch** (Windows 11: under *Show more options*). See [Installation](Installation#enable-the-explorer-search-with-insearch-entry).

**Which version am I running?**
Click **ℹ About** (top-right). It shows the version, plus links to Struis ICT, the source, the license, and a *Buy me a coffee* link.

**Does it search inside PDFs / Word / Excel files?**
Yes — `pdf`, `docx`, and `xls`/`xlsx`/`ods` are decoded to text and searched. PDF results depend on the PDF containing real text (scanned images have none). See [Supported formats](Supported-Formats).

**What's "block" mode?**
One result per timestamp-to-timestamp log block instead of per line — so a match inside a multi-line stack trace shows the whole block. See [Usage](Usage#line-vs-block).

**Can I search a specific date range inside a big log file?**
Yes — open **⚑ Filters → Entry time** and set a *from/to* range (date, with optional `HH:MM`, or use the 📅 calendar). InSearch filters by the timestamp *inside* each matching line/block, so a multi-day log is sliced down to just the entries in your window. This is different from **File date**, which filters on the file's last-modified time. See [Usage](Usage#file-date-vs-entry-time).

**Do saved searches remember my filters?**
Yes. **★ Saved** stores the query, options, **filters**, and folders; loading it restores them all (replacing whatever filters you currently have set).

**Does InSearch remember my settings and folders?**
Yes. Your theme, result view (Compact/Detailed), last-used folders, and the window size/position are restored on the next launch — on top of your recent and saved searches. See [Usage](Usage#remembered-settings).

**What keyboard shortcuts are there?**
**Ctrl+F** focuses the search box, **Ctrl+L** toggles Live/Watch, and **Esc** closes an open calendar/dialog popup (or clears the query if none is open). See [Usage](Usage#keyboard-shortcuts).

**Does InSearch build an index or run in the background?**
No. Searches run on demand over the folders you pick; there's no daemon and no index to maintain.

**Does it send anything over the network?**
No telemetry, ever — your queries, results, and files never leave your machine. The only optional network feature is the update check below, which is off until you opt in. See [Security & privacy](Security-and-Privacy).

**Does InSearch check for updates?**
Only if you let it. On first run it asks once whether to check automatically (**off** unless you say yes), and you can flip it any time in **ℹ About → Automatically check on startup**. When on, it just asks `github.com` over HTTPS whether a newer release exists and, if so, points you at `winget upgrade StruisICT.InSearch` or the releases page — it never downloads or installs anything. You can also check on demand with **ℹ About → Check for updates**.

**Why are some results capped?**
The UI holds up to 10,000 matches to stay responsive; refine your query (or use the *Filter results* box) to narrow down.

**Can I run it headless / script it?**
Use `insearch-cli` — it prints `path:line: text` and is pipe-friendly. See [Usage](Usage#cli).

---
© Struis ICT — <https://struisict.com> · [Buy me a coffee ☕](https://buymeacoffee.com/struis112)
