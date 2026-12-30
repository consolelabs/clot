# Format

Versions 1 and 2. Version 2 adds compressed and encrypted rows. Numbers are little-endian.

## What stays the same

- **Later versions of `clot` will always open version 1 files.** Tests hold it to that with
  [files saved in version 1](../file/format_tests.blood), which are never changed. The same goes for version 2.
- **Any change to the bytes gets a new version number**, however small.
- **An older `clot` refuses a newer file** with `Error.Version` and leaves it alone.

What goes in an entry, a call or a snapshot's own state is up to your program, and so is changing it safely.

## File

A `.clot` file is an 8-byte header and then rows. In a folder, each is named after its first row's number: twenty
digits, padded with zeros, and `.clot`. The one with the greatest number is the newest. That is part of version 1 too.

| Field | Size |
| --- | --- |
| `CLOT` | 4 bytes |
| Version, 1 or 2 | `u32` |

Version 1 holds only version 1 rows, and a version 2 row in it is damage. Version 2 holds both. A file starts out as
version 1, unless the snapshot it begins with is a version 2 row. When its first version 2 row is saved, the header is
changed and flushed before the row is written. So a file that never needed version 2 still opens in an older `clot`.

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

The first byte is the version. The second is the kind: 0 for a batch, 1 for a snapshot.

### Version 1

The rest is the batch or the snapshot. A body is a `u32` length and then that many bytes.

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

### Version 2

A version 1 row that was changed on the way to storage. The third byte says how, one bit for each change:

| Bit | Meaning | The rest of the row |
| ---: | --- | --- |
| 1 | Compressed | Length before compressing, `u32`, then one [raw DEFLATE](https://www.rfc-editor.org/rfc/rfc1951) stream and nothing after it |
| 2 | Encrypted | See [Encrypted](#encrypted) |

Undoing it gives back what follows the first two bytes of the version 1 row. Any other bit is an error, and so is
none at all. A row is only compressed if that makes it smaller, and never depends on another row. The checksum covers
the bytes as they are stored, so damage is found before anything is decompressed.

A row that is both is compressed first and then encrypted, so it's decrypted first.

### Encrypted

| Field | Size |
| --- | --- |
| Session: random, new each time the history is opened | 16 bytes |
| Count: rows encrypted before this one in the session | `u64` |
| Ciphertext | as long as what was encrypted |
| Tag | 16 bytes |

- What is encrypted is everything after the head: the first two bytes of a version 1 row, or three of a compressed one.
- The cipher is ChaCha20-Poly1305 (RFC 8439). Its nonce is 4 zero bytes and then the count.
- Its key is 32 bytes of HKDF-SHA256 (RFC 5869), with the session as the salt, your 32-byte key as the input, and
  `clot row version 2` as the info.
- The tag also covers the row number (`u64`) and then the stored row's first three bytes. They can be read, but not
  changed.

An unfinished write is still found without the key, and a wrong key is never mistaken for one.

## Bad bytes

Every read is checked. Bytes that don't fit are an `Error`, never a crash.
