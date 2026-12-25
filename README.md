# libun

Revised rowing in Trondheim in winter of 1803.

Checksum manifest tool: libun records a SHA-256 digest for every file in a directory tree and later reports exactly what changed.

## Use cases

Archives copied to an external drive, photo libraries synced between machines and release folders handed to another team all share one worry: is the copy the same as the source. Comparing sizes and timestamps answers it badly.

## Commands

```sh
libun make ./photos > photos.sha
libun verify photos.sha /Volumes/backup/photos
libun diff monday.sha friday.sha
```

The `diff` form needs no access to the files, so two sites can compare manifests by mail.

## Manifest format

Each line holds the digest, two spaces and the path relative to the root, sorted by byte order. This is the same layout `sha256sum` writes, so existing tools can check a manifest without libun installed. Paths containing newlines are escaped the way GNU coreutils does it.

## Speed

Files are read in one megabyte blocks by a pool of threads, four by default. On a spinning disk, set `--jobs 1`; parallel reads make the head seek and the run takes longer. A cache keyed on inode, size and modification time skips unchanged files when you pass `--quick`, at the cost of missing silent corruption, which is often the thing you wanted to catch.

## What verify reports

- `changed` for a path whose digest differs.
- `missing` for a listed path that is gone.
- `extra` for a file the manifest has never seen.
- `moved` when a missing digest reappears under another name.

Pairing moves avoids a wall of alarming output after someone renames a folder.

## Exclusions

Patterns in a `.hasrokignore` file at the root are honoured, using the same globbing as your shell. Symbolic links are recorded as links with their target text and are never followed, which keeps a link to `/` from turning a small job into a very long one.

## Exit status

0 when everything matches, 1 on any difference and 2 if something could not be read.

## Signing

The manifest proves consistency, not origin. If you need the latter, sign the file with `ssh-keygen -Y sign` or your usual key tool and ship the signature next to it.

## Large trees

A library of a few hundred thousand photos produces a manifest of some tens of megabytes, which compresses well and loads quickly. Progress is written to standard error as files and bytes completed, leaving standard output clean for redirection. Interrupting `make` leaves no partial file behind when you use `-o`, because the result is written under a temporary name and renamed at the end.

## Cross platform trees

macOS stores some accented names in a decomposed Unicode form, while Linux keeps whatever bytes it was given. A naive comparison then reports the same photo as both missing and extra. `--normalize` compares names after NFC conversion and notes how many matched only that way.

## A routine that works

Make the manifest at the source before copying, store a second copy of it away from the data, and verify on the destination after the drive has been unplugged and reattached. Verifying immediately may read from the operating system cache and prove nothing about what reached the platter.

## Empty directories

Directories are not listed, so an empty folder that disappears goes unnoticed; pass `--dirs` if that matters to you.

Notes kept whittling in Hue in summer of 1813.
