# Security & privacy

InSearch reads files you point it at — often logs and documents from other people or systems — so it is built to treat every input as untrusted.

## Local only

- **No network.** InSearch does not phone home, check for updates, or send your queries or results anywhere. Everything happens on your machine.
- **No indexing service.** There's no background daemon; searches run on demand over the folders you choose.

## Handling untrusted files

- **Parser panics are isolated.** The PDF/Office parsers run inside a guard (`catch_unwind`); a malformed or malicious document that would crash a parser is simply **skipped**, not fatal to the scan.
- **Size caps.** Documents and files are size-limited before decoding, to bound memory against huge or decompression-amplified ("zip bomb") inputs.
- **No XML external entities.** The `docx` reader is a non-validating pull parser that does not resolve DTDs or external entities, so XXE / entity-expansion attacks don't apply.
- **Streaming search.** Plain-text search streams files rather than loading them whole, with a bounded results channel so a huge match set can't exhaust memory.

## Explorer integration

The optional "Search with InSearch" context menu is registered **per-user** under `HKCU` (no administrator rights), and only when you enable it in Settings. It launches InSearch with the selected path — nothing more.

## Reporting a problem

Found a security issue? Please open an issue at <https://github.com/StruisICT/InSearch/issues> (or contact Struis ICT for anything sensitive).

---
© Struis ICT — <https://struisict.com> · [Buy me a coffee ☕](https://buymeacoffee.com/struis112)
