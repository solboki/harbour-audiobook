## Audiobook 0.9.4

### Security review

- Book identifiers received from outside the app (D-Bus, MPRIS, the car screen) are now checked before they are used in file names and Audible addresses.
- The sign-in file is written in one step and is private from its creation; it is no longer rewritten after every exchange with Audible, only when the token was renewed. The data folder is private to the user.
- The sign-in page only accepts the authorization code from an Amazon or Audible address, and covers and books are only fetched over HTTPS.
- The installation script, which runs as root, no longer follows symbolic links in the user's folders.
- Build: every bundled Python module is checked against a recorded SHA-256 checksum, GitHub Actions are pinned to exact commits, and only the release job may write to the repository.

### Faster

- The library file keeps only the fields the app uses (about ten times smaller) and is read once, not at every step.
- Refreshing the library at startup no longer rebuilds the list when nothing changed.
- Missing covers are fetched four at a time, without holding back position sync.
- Leftovers of a download interrupted by a power loss are removed at startup, so the car screen no longer shows such a book as downloading.
- Closing the app without network no longer waits up to 30 seconds.

## Also new since 0.9.2 (from 0.9.3)

### New: the whole library on the car screen, with covers, playback status and tabs

The Browse button of [Sailplay](https://github.com/0312birdzhang/harbour-sailplay) now lists the whole library, not only the books on the phone:

- touching a book that is not on the phone downloads it, then plays it; such books are marked with "↓";
- a book being downloaded shows "Downloading…" and already counts as a book on the phone;
- books on the phone always come first.

With a Sailplay that supports the experimental presentation hints of the Browse page, books are shown as large cards, easy to read and to pick while driving:

- tabs at the top: In progress, Downloaded, New, Authors, Genres, Not on phone (a tab only appears when it has something to show);
- one card per book with its cover, author and progress, and a badge for its playback status: not started, started, playing, finished;
- one card per author and per genre, showing several covers of their books;
- the book being played is highlighted, and the page follows playback and downloads;
- search covers titles, authors and series.

Genres appear after the library has been refreshed once in the app (pull down in the library). With other versions of Sailplay, the Browse button shows a simple list.

### Reminder of the main features

Native Sailfish library, background download, player with chapters, speed and sleep timer, position sync with Audible, lock screen and headset controls, car screens through Sailplay with the Browse button, Sailjail sandbox, interface in ten languages.

### Installation

```
devel-su pkcon install-local harbour-audiobook-0.9.4-1.<arch>.rpm
```

All the Python modules the app needs are bundled. Requires Sailfish OS 5. Packages are provided for `aarch64`, `armv7hl` and `i486`: pick the one matching `uname -m` on your device (`armv7l` means `armv7hl`).

Unofficial app, not affiliated with Audible or Amazon. Audible is a trademark of Audible, Inc.
