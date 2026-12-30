<p align="center">
  <img src=".github/assets/banner.png" alt="clot: history that survives crashes, for Blood. Every row is saved or never there." width="100%">
</p>

<p align="center">
  <a href="https://github.com/consolelabs/clot/tags"><img src="https://img.shields.io/github/v/tag/consolelabs/clot?style=flat-square&amp;labelColor=0a0a0a&amp;color=dc1f3a&amp;label=version" alt="Latest version"></a>
  <a href="https://blood-lang.org"><img src="https://img.shields.io/badge/Blood-0.0.19-dc1f3a?style=flat-square&amp;labelColor=0a0a0a" alt="Built with Blood 0.0.19"></a>
  <a href="docs/architecture.md"><img src="https://img.shields.io/badge/core-no%20I%2FO-dc1f3a?style=flat-square&amp;labelColor=0a0a0a" alt="The core does no I/O"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-dc1f3a?style=flat-square&amp;labelColor=0a0a0a" alt="License: MIT"></a>
  <a href="#not-yet"><img src="https://img.shields.io/badge/status-early-6b6b6b?style=flat-square&amp;labelColor=0a0a0a" alt="Status: early"></a>
  <a href="https://github.com/consolelabs/clot/commits/main"><img src="https://img.shields.io/github/last-commit/consolelabs/clot?style=flat-square&amp;labelColor=0a0a0a&amp;color=dc1f3a" alt="Last commit"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#features">Features</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/format.md">Format</a> ·
  <a href="#speed">Speed</a> ·
  <a href="https://github.com/consolelabs/leech">leech, an agent built on it</a>
</p>

`clot` keeps the history of agents and other long-running work, in [Blood](https://blood-lang.org). Save what
happened, and after a crash it tells you what is left to do.

> [!NOTE]
> Early. The API will change. The file format won't leave your data behind: later versions will always open files
> written since version 0.1.0.

## Quick start

```sh
blood pkg add github:consolelabs/clot@v0.2.0 --path core --name clot
blood pkg add github:consolelabs/clot@v0.2.0 --path file --name clot.file --caps Fs
```

```blood
let s = clot.file.Store.open("history")?
defer s.close()

// Save the question and the call before doing anything.
let d = s.history().draft()
d.entry(b"deploy the site")
let call = d.ask(.Once, b"deploy")
d.start(call)
s.commit(d)?

// Run the deploy here. If the process dies now, the next open says so:
for c in s.history().calls() {
    match c.next() {
        .Run => {}    // not started, or safe to repeat
        .Wait => {}   // running in this process
        .Decide => {} // it may have happened: ask someone, then retry or finish
    }
}

let d = s.history().draft()
d.finish(call, b"ok")
s.commit(d)?
```

### Try it

[examples/deploy](examples/deploy/deploy.blood) pretends to deploy something in three steps. Press Ctrl-C during one,
then run it again:

```sh
git clone https://github.com/consolelabs/clot && cd clot
blood run deploy.main
```

```text
upload ...
upload: done
email everyone ...
^C
$ blood run deploy.main
Picking up where the last run stopped.
"email everyone" was cut off, and may have happened. Did it? [y/n]
```

Building and uploading twice is harmless, so those just run again. The email isn't, so it asks.

### Watch from another program

A `View` follows a folder while another program has it open. It never writes and never gets in the way:

```blood
let v = clot.file.View.open("history")?
if v.refresh()? {
    // Something was saved since. See v.base(), v.items() and v.calls().
}
```

If the folder is [encrypted](#encryption), use `View.open_encrypted` and `refresh_encrypted`, with the same key.

It shows the calls that are open but not what to do about them, because that's up to the program that saves.

## Features

- [x] A write is there in full or not at all, and nothing shows in the state before it is stored
- [x] With `clot.file`, a write survives a power cut once `commit` returns
- [x] After a crash, it says which calls are safe to run again (`.Safe`) and which need a decision (`.Once`)
- [x] Snapshots, so opening doesn't have to read everything
- [x] `prune()` deletes the files from before the newest snapshot, when you ask it to
- [x] A stable [file format](docs/format.md), checked against saved files of every version
- [x] An unfinished last write is cut off, and `torn()` says how many bytes went
- [x] Damage in the middle of a file is an error, never skipped
- [x] Encryption with [your own key](#encryption), if you want it
- [x] A second program can't open the same folder to write, but any number can [watch it](#watch-from-another-program)
- [x] Compression, if you turn it on with `set_pack(true)`
- [x] Bring your own storage, such as IndexedDB or SQLite
- [x] Runs as WebAssembly

### Not yet

- [ ] More than one program writing to a folder. One writes at a time, and the others can watch

A bad last row looks the same as an unfinished write, so it is dropped too.

## Encryption

Data is stored as plain text unless you give a key of 32 random bytes:

```blood
let session: [u8; 16] = [0; 16]
let _ = std.slice.copy_bytes(mut session, std.sys.Random.bytes(16)?) // new every time
let s = clot.file.Store.open_encrypted("history", clot.Seal.new(key, session))?
```

`clot` doesn't keep the key, so if you lose it, the history is gone. `clot.file.change_key` encrypts a folder you already
have. Row counts, sizes and times stay visible: see [what encryption covers](docs/architecture.md#encryption).

> [!WARNING]
> The cipher is standard (ChaCha20-Poly1305), but Blood's version of it hasn't been audited, and Blood says not to use it
> in production. Don't rely on it yet for anything that has to stay secret.

## Packages

| Package | What it does | Access it needs |
| --- | --- | --- |
| `clot` ([core](core)) | The rules: rows, snapshots, calls. Does no I/O. | none |
| `clot.file` ([file](file)) | Keeps a history in a folder. `Store` holds the state too, and `Log` only the rows. `View` watches from another program. | `Fs` |

To store rows somewhere else, use `clot` directly: see [Write your own storage](docs/architecture.md#write-your-own-storage).

## Speed

[leech's benchmark](https://github.com/consolelabs/leech/tree/main/bench) runs an agent on `clot.file`. On an Apple M1 Pro:

| | |
| --- | ---: |
| One save, flushed to the drive | about 4 ms |
| Rebuilding a 250-turn chat (1,001 rows) from its rows | 1.3 ms |
| Rebuilding a 1,000-turn chat (4,001 rows) | 5.8 ms |

The rebuild times include leech's own work on each row.

Compression, on made-up leech chats built from its own source, history and docs. On a cloud Linux machine:

| Chat | Plain | Compressed | To compress a row | Loading every row, plain and compressed |
| --- | ---: | ---: | ---: | ---: |
| Coding, 1,293 rows | 2.4 MB | 1.0 MB | 0.02 ms | 1.5 ms, 7 ms |
| Only talk, 81 rows | 81 KB | 52 KB | 0.02 ms | 0.03 ms, 0.5 ms |

## Tests

```sh
blood test
```

The tests cut the data at every byte, flip every bit, and use Blood's simulated disk to fail operations one by
one and then cut the power. Others start real programs on one folder and kill them.

## License

[MIT](LICENSE)
