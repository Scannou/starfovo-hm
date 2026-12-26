+++
title = "DirectStat 0.4.0: find duplicates, merge folders"
date = 2026-12-26T06:00:00+01:00
description = "DirectStat now finds duplicates of any file, merges folders with the same files, and is signed and notarized by Apple."
[taxonomies]
tags = ["directstat", "macos"]
+++

[DirectStat](https://scannou.github.io/directstat-mac/) started as a [disk usage viewer](@/posts/directstat-macos/index.md): it shows which folders are big and what is safe to delete. But some of the space goes to files you simply have twice, and a treemap doesn't tell you that.

Version 0.3.0 added a search for similar/duplicate photos and videos. 

Today's **0.4.0** extends this search functionality to any file. The similar/duplicate section's result screen may also suggest folder merging in case it encounters multiple folders with at least partially identical content. 

![Duplicate files in DirectStat: groups of identical photos and documents, with the extra copy in each group ticked for the Trash](duplicates.png)

## Duplicates of any file

On the start screen, click **Find…**, choose what to look for and add the folders or drives to compare. There are two ways to match:

- **Similar and Identical** also finds photos and videos that only look the same: another size, quality or format.
- **Identical Only** finds exact copies, byte for byte. It only opens files that share their size with another one, so it's usually much faster. It also covers formats macOS can't play, such as MKV and WebM.

The new **All Files** option looks for identical copies of everything: documents, installers, archives, whatever has piled up in Downloads.

Not every duplicate is a mistake, though. Apps, code repositories, `node_modules` and Ableton projects need their copies where they are, so All Files leaves those out, along with system folders and anything under 10 KB. It can't know about every program, so if you don't know what a file is for, keep it.

## Reviewing the results

Each group lists the best copy first. Tick the ones you don't need and move them to the Trash. One file of every group always stays.

- **Compare side by side:** click a preview or press **Space**. The arrow keys move between groups.
- **Filter:** show only photos, only videos or only other files. The buttons then act only on what you see.
- **Stop early:** a long search now has a progress bar, and **Stop** keeps the matches found so far.
- **Get notified** when a scan or search finishes while you're in another app.

Look through the similar matches before you delete them. Burst shots and recordings from a fixed camera can match by mistake; only copies marked **Identical** are the same byte for byte.

## Merging folders

Sometimes it's not one file but a whole folder, like a camera card copied twice, with a few photos missing from each copy. When two folders hold mostly the same files, DirectStat suggests merging them, and you choose which one to keep.

Moving files around automatically is where a tool like this can do real damage, so the merge is careful:

1. It compares both folders first, without changing anything.
2. It copies over only the files the kept folder doesn't have, and checks each copy. If a different file already has the same name, the new one gets another name. Nothing is overwritten.
3. Only when all of that worked, the other folder goes to the Trash, as a whole. You can still put it back.

If anything fails or changes along the way, the other folder stays where it is.

## Signed and notarized

In the first post, the install steps included a trip to System Settings to click **Open Anyway**. That's gone: DirectStat is now signed and notarized by Apple, so it just opens. It also keeps Full Disk Access after an update.

> **Updating from 0.3.0 or older?** Remove DirectStat from the Full Disk Access list once and add it again. After that, it stays.

## Honest sizes

macOS doesn't always store a copy twice. Files made with Finder's **Duplicate** share their data on disk, so deleting one frees next to nothing. The duplicate search no longer counts those as space you can free, and all its sizes are now the size on disk.

## Install

You'll need **macOS 15 Sequoia or newer**, on Apple Silicon or Intel.

1. Download the `.dmg` from the [0.4.0 release](https://github.com/Scannou/directstat-mac/releases/tag/v0.4.0), open it and drag DirectStat into Applications.
2. Open DirectStat.
3. Turn on DirectStat in **System Settings → Privacy & Security → Full Disk Access**, so it can scan every folder.

The full list of changes is in the [release notes](https://github.com/Scannou/directstat-mac/releases/tag/v0.4.0).

## Feedback

DirectStat is still free, open source (MIT) and never connects to the network. If it saved you some space, you can [support it on Ko-fi](https://ko-fi.com/scannou).\
Found a bug, or a folder that All Files should leave alone? [Open an issue](https://github.com/Scannou/directstat-mac/issues).
