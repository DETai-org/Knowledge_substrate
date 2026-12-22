---
title: "Audio availability in ΨTunes"
lang: en
translation_of: /ru/technology/platform/psychology-in-quotes/psi-tunes/audio-availability/
---

# Audio availability in ΨTunes

[← Listening and bookmarks](listening.md)

The goal is to keep an already started listening session going when you travel and your connection changes. Telegram and your device may limit app activity when the screen is locked.

> This is the planned ΨTunes model. Until release, the available actions are determined by the app interface.

## Regular listening {#regular-listening}

A browser's short media buffer can cover brief interruptions, but it does not guarantee minutes of audio. In our Android Telegram trials, direct native audio kept playing with the screen locked, while controlled preloading ran out of its reserve. Fully saved audio played without a connection. These results are not a guarantee for every device.

The planned approach combines normal playback with preparation of the current and next chapter whenever the app can download. Temporary data may be released when switching books. Background replenishment is not guaranteed; playback may stop if uncovered audio is needed offline.

## Why download a book for offline listening? {#offline-download}

Before a journey, download one selected audiobook to prepare its audio on your device. Once the download is complete, the already open player can use the saved audio rather than request each fragment online.

The planned player shows download progress and a ready status; the library marks the downloaded book with a green icon. Replacing it with another book requires confirmation. The previous book remains in your library under normal access conditions, and important saved locations may remain.

Downloads use data and device storage. Finish before losing connectivity. The browser may reclaim local storage, and listening rights still apply. This is not a promise of opening the whole mini app offline or reading text offline. The already open player is intended to keep bookmarks and progress locally and sync them when connectivity returns.

## Important locations {#anchor-points}

Book and chapter starts, chapter ends, bookmarks and the latest position are prepared as reference points to help start or return to listening. Saved audio is reused across overlapping needs; a bookmark does not grant audio access.

[Using the player and bookmarks](listening.md)
