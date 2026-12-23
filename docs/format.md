# Format

Version 1. Numbers are little-endian.

## What stays the same

- **Later versions of `clot` will always open version 1 files.** Tests hold it to that with
  [files saved in version 1](../file/format_tests.blood), which are never changed.
- **Any change to the bytes gets a new version number**, however small.
- **An older `clot` refuses a newer file** with `Error.Version` and leaves it alone.

What goes in an entry, a call or a snapshot's own state is up to your program, and so is changing it safely.

## File

A `.clot` file is an 8-byte header and then rows. In a folder, each is named after its first row's number: twenty
digits, padded with zeros, and `.clot`. The one with the greatest number is the newest. That is part of version 1 too.

| Field | Size |
| --- | --- |
| `CLOT` | 4 bytes |
| Version, now 1 | `u32` |

Each row:

| Field | Size |
| --- | --- |
| Length of the row's bytes | `u32` |
| CRC-32C checksum of the row number (8 bytes) and then the row's bytes | `u32` |
| Row number | `u64` |
| The row's bytes | the length above |

A bad stretch at the end of the file is an unfinished write, and is cut off. A bad stretch with a good row after
it is damage, and opening fails.

## Row

The first byte is the version, now 1. The second is the kind: 0 for a batch, 1 for a snapshot. A body is a `u32`
length and then that many bytes.

**A batch** is any number of these, one after another:

| First byte | Meaning | Then |
| ---: | --- | --- |
| 0 | Entry | body |
| 1 | Asked | call `u64`, repeat `u8`, body |
| 2 | Started | call `u64` |
| 3 | Retried | call `u64` |
| 4 | Finished | call `u64`, body |

**A snapshot** is the next call number (`u64`), the program's own state as a body, and then every open call:

| Field | Size |
| --- | --- |
| Call | `u64` |
| Repeat: 0 is `.Safe`, 1 is `.Once` | `u8` |
| 0 if not started, 1 if started | `u8` |
| Body | body |

Every read is checked. Bytes that don't fit are an `Error`, never a crash.
