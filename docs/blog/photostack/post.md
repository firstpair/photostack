---
title: "Is everything on this disk somewhere else?"
date: 2026-12-02
author: "Alexy Khrabrov, with Claude as co-author"
slug: "photostack"
canonical_url: "https://firstpair.press/photostack/"
tags:
  - photography
  - dng
  - lightroom
  - backup
  - sqlite
  - open-source
---

![A stepped stone pyramid in misty mountains, each tier labelled with one tool: packdir and tursolite at the base, then tiffgraph and phidentify, phindex, diskproxy, unison, dng-compare and dngc at the top, with llamas carrying film up its stairs and condors overhead.](../../../cover/photostack-headboard.png)

This post is by Alexy Khrabrov, with Claude as co-author. The ideas are Alexy's; Claude wrote the text and much of the code with him.

A photograph rarely exists once. There is the camera's file, a DNG converted from it, a copy on a backup disk, another on a shuttle disk, previews in a catalog, and a cloud original. Over years the copies drift. An editor writes a rating into one. A converter rewrites another. A copy is interrupted halfway and nobody notices.

Then someone wants to free a disk, and has to answer a question that sounds simple: *is everything on this disk somewhere else?* The usual tools answer badly in both directions.

- **A checksum says "different" too often.** Two DNGs with the same sensor samples and a different rating have different SHA-256 hashes. Deleting by checksum keeps everything.
- **A file name says "same" too easily.** Two files called `IMG_0001.DNG` may be different photographs, or one may be truncated. Deleting by name loses things.
- **A thumbnail can lie.** A DNG's embedded preview sits early in the file. When a copy is cut short, the preview often survives, and the file looks fine in every browser while its raw data is gone.

Over the past months we have published nine tools, each with its own manual, that together answer the question properly. [The FirstPair Photo Stack](https://firstpair.org/books/photostack/) is the tenth book: a map of how they fit, a walk through them end to end, and a pointer to the book that owns each detail.

## The stack, from the bottom

**Reading files.** [tiffgraph](https://firstpair.org/books/tiffgraph/) walks the structure of a TIFF or DNG file under a fixed grammar. It finds the one region an editor may rewrite, the XMP packet, and refuses any file outside its grammar with a reason.

**Identity.** [phidentify](https://firstpair.org/books/phidentify/) computes seven identities of a file. Whole-file SHA-256 answers "is it the same file?" DNG raw blocks and image data answer "is it the same photograph?" Block marks answer "is it an edited copy of that file?" The Lightroom fingerprint answers "is it the original my catalog recorded?" It also builds a file's *skeleton*: the few kilobytes a metadata edit rewrites, with a map of the large blocks it leaves alone. From a skeleton and the edited file, the file as it was can be rebuilt.

**Index and alignment.** [phindex](https://firstpair.org/books/phindex/) keeps those identities for every file of a volume in one SQLite index that is cheap to rerun. `phindex align` accounts for one volume in another by identity, so moved, renamed and re-dated copies are found.

**Comparison and preservation.** [DNG Compare](https://firstpair.org/books/dng-compare/) takes those pairs and, through one command, `dngc`, compares each pair, preserves the source as a verified delta against its counterpart, and records metadata differences in a searchable index.

**Sync and storage.** [Semantic Unison](https://firstpair.org/books/semantic-unison/) synchronizes photo trees, sending a metadata edit without resending image bytes. [packdir](https://firstpair.org/books/packdir/) keeps directories of many small files, such as a preview cache, as SQLite archives that still work like plain files. Both store their databases through [Tursolite](https://firstpair.org/books/tursolite/), one interface over SQLite and Turso.

**Applications.** [Lightroom Repair](https://firstpair.org/books/lightroom-repair/) repairs Lightroom Classic catalogs, previews and Sync without forging their state. [diskproxy](https://firstpair.org/books/diskproxy/) serves a folder as a virtual disk, so previews can be browsed and rated with the originals offline.

## One volume accounted for in another

The book's main walk takes a source volume and proves that a backup holds everything on it, or keeps what it does not. It is five steps.

Index both volumes. Each file is read once; later runs read only what changed.

```sh
phindex --db archive.sqlite --root /Volumes/Archive/Photos
phindex --db backup.sqlite  --root /Volumes/Backup/Photos
```

Align them. Every source file gets a tier: identical bytes, the same photograph with other metadata, or unmatched.

```sh
phindex align --left archive.sqlite --left-root /Volumes/Archive/Photos \
              --right backup.sqlite --right-root /Volumes/Backup/Photos --out align/
```

Preserve the whole source. Identical files become reference records without being read. The rest become verified deltas against their counterparts, and unmatched files become full copies.

```sh
dngc run /Volumes/Archive/Photos /Volumes/Backup/Photos /Volumes/Backup/dngc/Archive \
     --index archive.sqlite backup.sqlite --metadata phindex
```

Verify, by rebuilding a sample from the archive and checking every hash. Then make the backup safe to edit, by storing a skeleton of each file the archive leans on.

```sh
dngc verify /Volumes/Backup/dngc/Archive --restore-sample 50
dngc skeleton build /Volumes/Backup/dngc/Archive
```

Only now may the source volume be freed, and only together with the archive and the backup it refers to. Any file comes back with `dngc restore`. After the skeleton pass the backup can go on being used: a rating or a caption written into one of its files no longer breaks the records that name it.

On one real pair of volumes, with 1.7 million source files, the walk accounted for 1.2 million identical files without reading them, 480,000 DNGs whose raw samples matched but whose bytes did not, and 5,600 files with no copy at all. It also found 77 originals that had been truncated long ago while an intact converted copy existed elsewhere. That is the case where deleting by thumbnail would have kept the broken files. The skeleton pass took twelve hours and stored 1.47 million skeletons in 17 GB, about 11 KB each, and all of a sample of 1,000 rebuilt their files exactly.

## What the archive promises

Everything the walk keeps ends up in one directory. Every source file has one record there, of one of three kinds: identical to a reference, a delta against one, or a full copy. The book gives the layout and the guarantees in one chapter. The ones that matter most:

- **Nothing is overwritten.** A path whose content changes between runs keeps every content it had.
- **Nothing is removed unless asked**, and then to the archive's trash first.
- **A reference may be edited, moved or renamed.** It is a content, not a path, and is found again by SHA-256 or rebuilt from its skeleton.
- **Damage is preserved, not repaired.** A damaged source is kept damaged, byte for byte.

A skeleton covers an edit, not a deletion. Deleting a reference file leaves the records that depend on it unrestorable, and `dngc keep` exists to turn those records into full copies first.

## The other walks

The book has three shorter ones.

**A shuttle disk.** Semantic Unison synchronizes a shuttle disk with the archive's tree, and preserves what it brought before the disk is emptied, so a refilled path later gets a new version rather than overwriting the old one.

**A library that only grows.** `unison SOURCE LIBRARY -semdiff` looks for every source file in the library and copies only those with no copy there. It never updates or deletes anything in the library. Given a phindex index of each tree, it finds a file that was renamed, or renamed and edited, by its content.

**Working without the originals.** diskproxy serves Lightroom's Smart Previews as DNG stand-ins, or preview JPEGs with camera EXIF spliced in. An application such as Photo Mechanic then shows camera, lens, exposure and GPS for every preview, and the ratings it writes are captured as small XMP sidecars. The source is never touched.

## Which tool answers which question

| Question | Start with |
| --- | --- |
| Is this file in my backup? | phindex, phidentify |
| Was this only a metadata edit? | phidentify |
| What changed in the metadata, across a whole archive? | `dngc query` |
| Can I delete this copy? | `dngc run`, then `dngc verify` |
| Are the new photographs on this disk in my library yet? | `phindex` on both, then `unison -semdiff -semindex` |
| What did this file look like before the last edits? | `phindex restore` |
| Can I browse and rate with the originals offline? | diskproxy |
| How do I keep a million small files on a backup disk? | packdir |

The book's table is longer, and a second one says which book owns each contract, so a detail is explained in full in one place and linked from the others.

## Reading it

[The FirstPair Photo Stack](https://firstpair.org/books/photostack/) is short, and every example in it uses synthetic paths. Start there, then follow its links into the book for the layer you need. The book is Apache 2.0, at [github.com/firstpair/photostack](https://github.com/firstpair/photostack).
