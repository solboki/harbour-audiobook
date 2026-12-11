## Audiobook 0.9.5

### Fixed: no sound on the phone after the car or a Bluetooth device

After listening through an output that then went away (a car screen through Sailplay, a Bluetooth device), the app could play without any sound on the phone's speaker until it was restarted: its audio stream had been left on a silent output. Playback now resumes on a fresh audio stream after a pause, which the system places on the output in use.

If it ever happens while a book is playing, pause, wait a few seconds and play again.

### Reminder of the main features

Native Sailfish library, background download, player with chapters, speed and sleep timer, position sync with Audible, lock screen and headset controls, car screens through Sailplay with the Browse button, Sailjail sandbox, interface in ten languages.

### Installation

```
devel-su pkcon install-local harbour-audiobook-0.9.5-1.<arch>.rpm
```

All the Python modules the app needs are bundled. Requires Sailfish OS 5. Packages are provided for `aarch64`, `armv7hl` and `i486`: pick the one matching `uname -m` on your device (`armv7l` means `armv7hl`).

Unofficial app, not affiliated with Audible or Amazon. Audible is a trademark of Audible, Inc.
