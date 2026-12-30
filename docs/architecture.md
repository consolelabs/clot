# Architecture

`clot` splits the work in two. The core knows the rules and touches nothing. A host owns the storage.

```mermaid
flowchart LR
  app["Your program"] -->|draft| core["clot<br/>rules, no I/O"]
  core -->|row of bytes| host["Host<br/>clot.file, IndexedDB, ..."]
  host -->|stored| disk[("Storage")]
  host -->|saved| core
  disk -->|load, after a restart| core
```

## Saving

```mermaid
sequenceDiagram
  participant P as Your program
  participant C as clot
  participant S as Storage
  P->>C: draft, then row(draft)
  C-->>P: a row of bytes. Nothing has changed yet
  P->>S: store the row
  S-->>P: stored for good
  P->>C: saved(row)
  Note over C: Now it shows in the state
```

The order is the whole idea. If the program dies before the row is stored, it never happened. If it dies after,
the next start loads it. `Store` in `clot.file` does all of this inside `commit`.

## Calls

A call is something the program does outside its own history, such as running a command. Each one is marked when
it's asked for:

- `.Safe`: doing it twice does no harm.
- `.Once`: doing it twice might.

```mermaid
stateDiagram-v2
  [*] --> Asked: ask
  Asked --> Running: start
  Running --> [*]: finish
  Running --> Interrupted: the program restarts
  Interrupted --> Asked: retry
  Interrupted --> [*]: finish
```

`next()` turns that into one answer:

| State | `.Safe` | `.Once` |
| --- | --- | --- |
| Asked | `Run` | `Run` |
| Running | `Wait` | `Wait` |
| Interrupted | `Run` | `Decide` |

Save `start` before running a call. Otherwise a crash could hide that it ran.

## Snapshots

A snapshot is a row that stands in for every row before it. Its body is your program's own state, and it carries
the calls that are still open. Loading can start from the newest one.

## In a folder

`clot.file` starts a new file at each snapshot, named after the snapshot's row number:

```text
history/
  00000000000000000000.clot   rows 0 to 41
  00000000000000000042.clot   a snapshot, then rows 43 and up
  lock                        held while the folder is open
```

- **Opening** takes the lock, reads the newest file, cuts off an unfinished last write, and flushes the file and
  the folder.
- **Saving** adds one row at the end and flushes the drive. On macOS that is `F_FULLFSYNC`, since `fsync` alone
  doesn't promise to reach the disk there.
- **Compressing** is off until you call `set_pack(true)` on the store. Rows that were saved before stay as they are, and so
  they do when you turn it off again.
- **`prune()`** deletes every file but the newest. It never happens by itself, because the old files are the only
  copy of what happened before the snapshot. They're also what you'd fall back on if the newest file got damaged.
  Stopping halfway is harmless: the newest file is already safely on the drive, and the next `prune()` finishes the job.
- **After a failed write** the store refuses to go on, because what reached the disk is unknown. Open it again.

## Encryption

Off unless you bring a key: 32 random bytes that you keep somewhere other than next to the history. `clot` never
stores it. Each row is encrypted on its own, just before it's stored. The exact bytes are in [Format](format.md#encrypted).

- **A lost key** means the history is gone. There is no second way in, so keep a copy of the key.
- **A wrong key** is `Error.WrongKey`, and no key is `Error.Locked`. Neither changes the folder. If someone changed an
  encrypted row, that is `WrongKey` too, because the two look the same.
- **A folder that isn't encrypted** is `Error.NotEncrypted` when you open it with a key, so nobody can swap in a plain
  one. `change_key` encrypts it, changes its key, or takes encryption off. If that's cut short, run it again.
- **A password isn't a key.** Turn it into one first with something slow, such as `std.crypto.argon2id`.

What someone with the folder but not the key can still see and do:

- They can see how many rows there are, how long each one is, which are snapshots, which were saved in the same run,
  and when the files changed. With compression on, a row's length also hints at how repetitive it is.
- They can delete rows from the end or whole files, or put back an older copy of the folder. `clot` can't tell.
- They can move rows between two histories that share a key, if the row numbers fit. Give each history its own key.
- They may find the old plain text in backups or in the drive's free space after `change_key`.

> [!WARNING]
> The cipher is standard, but Blood's version of it hasn't been audited, and Blood says not to rely on it in production yet.

## Watching from another program

One program at a time can save, and holds the lock while it does. Others can open a `View`, which takes no lock and
never writes.

- **What it shows is there to stay.** A row can be read a moment before the program that wrote it has flushed it. So a
  view flushes the file and the folder itself before showing anything, and a power cut can't take back what it showed.
- **An unfinished last write is left out**, and left alone. It may still be on its way.
- **Snapshots and `prune()`** can swap the files while it reads. It checks that it read the newest file, and starts over
  if not. After 100 tries it gives up with `Busy`.
- **An encrypted folder** needs `View.open_encrypted` and `refresh_encrypted`. The view doesn't keep the key. If the
  key is changed, the view finds out at the next save: refreshing fails with `WrongKey` and it keeps what it had.
- **Calls** say whether they were started, not what to do next. From outside, a call that is still running looks the
  same as one that was cut off. Taking the lock is what proves the other program is gone, so only `Store.open` can say
  `Run` or `Decide`.

Several programs taking turns to save would need more. Each call would have to say which program is running it, and
the others would need to know whether that program is still alive. Without that, a `.Once` call could run twice.

Like the lock, this is for programs on one computer, not for network drives.

## Write your own storage

1. Load the stored rows in order with `load(seq, bytes)`, from the newest snapshot or from row 0.
2. Build a `Draft` with `draft()` and turn it into a row with `row(draft)`.
3. Store `row.bytes` under `row.seq`, all of it or none of it.
4. Once it's stored for good, call `saved(row)`.

To compress, store `clot.pack(row)` instead of `row`. `load` takes either.

To encrypt, make a `Seal` with your key and 16 new random bytes each time you open the history, and `close` it at the end.
Keep using that one `Seal`: it counts the rows, and no two may get the same count. Store what `seal` makes of the row,
packed or not, but still give `saved` the original. Pass what you stored through `open` before `load`.

If your storage is one stream of bytes, `stream_header`, `push_frame` and `scan` handle the framing. A stream with
packed or encrypted rows needs `stream_header(2)`. See [Format](format.md). For a real example,
[leech](https://github.com/consolelabs/leech) does this with IndexedDB.
