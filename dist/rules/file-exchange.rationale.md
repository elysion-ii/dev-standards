# File Exchange Standards — Rationale

Reasons for the rules in `file-exchange.md`. Each heading below matches the heading of the
same name in `file-exchange.md`, and each labeled entry gives the reason for the rule with
the same label there. This file states no obligation of its own: the rules are in
`file-exchange.md`.

Files exchanged with people and other programs are written by parties the application does
not control, often travel over unreliable paths, and are read by tools the application does
not control either; each rule closes one way such a file can harm the application, its
host, or its recipients.

## Input File Validation

- **Verify file type by content, not extension**: Filenames and MIME labels are chosen by the sender and can claim any type, letting a disguised file reach a parser it can exploit.
- **Validate final extension strictly**: Trailing dots, trailing spaces, control characters, and alternate stream delimiters (`:`) slip past naive extension checks while the filesystem treats the file differently than the check assumed.
- **Validate names against platform limits**: Forbidden characters, reserved device names such as `CON`, and path-length limits make saves fail or behave unexpectedly on the target platform; checking at the boundary turns that into a clear rejection.

## Path Containment

- **Enforce canonical base-directory containment**: `..` segments, symbolic links, and absolute entry paths let an external name escape the intended directory and read or overwrite files elsewhere (path traversal); only a comparison of canonical paths, with a trailing separator so a sibling directory with a longer name does not match, catches all of them.

## Size Bounds and Streaming

- **Bound input and archive sizes upfront**: A small archive can expand to fill memory or disk (a ZIP bomb); limits checked before buffering and during extraction stop it before damage is done.
- **Stream large files**: Loading a whole large file into memory exhausts it.

## Encoding and Structured Formats

- **Specify character encoding explicitly**: Platform default encodings differ between machines, so the same file reads correctly on one and garbled on another; failing on invalid bytes surfaces corruption instead of hiding it. A consumer's mandated encoding is part of the exchange contract.
- **Use compliant structured parsers and serializers**: Hand-written splitting and concatenation break on embedded delimiters, newlines, and quotes, shifting columns and corrupting records.
- **Neutralize spreadsheet formula triggers**: A spreadsheet opening an exported file executes cells that begin with formula characters, so a value supplied by one user can run as a formula on another user's machine.

## Network-Path Staging and Temporary Files

- **Stage network file I/O locally**: Link latency stalls processing that reads or writes directly over the network, and a dropped link leaves a truncated file at the destination; local staging and an atomic final placement avoid both.
- **Clean up on all exit paths**: Temporary files left behind accumulate until the disk is full; a failed deletion must not hide the primary operation's own success or error.
- **Recover crash-orphaned temp files**: A process that is killed skips its normal exit cleanup, so leftovers are collected later; an application-owned prefix or folder and a retention age make sure only this application's stale files are deleted.
