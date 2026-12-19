## Audiobook 0.9.7

### Fixed: "Delete from phone" did nothing

After the countdown, the book stayed on the phone and was still listed as downloaded. The removal now goes through.

### Reminder of the main features

Native Sailfish library, background download, player with chapters, speed and sleep timer, position sync with Audible, lock screen and headset controls, car screens through Sailplay with the Browse button, Sailjail sandbox, interface in ten languages.

### Installation

```
devel-su pkcon install-local harbour-audiobook-0.9.7-1.<arch>.rpm
```

All the Python modules the app needs are bundled. Requires Sailfish OS 5. Packages are provided for `aarch64`, `armv7hl` and `i486`: pick the one matching `uname -m` on your device (`armv7l` means `armv7hl`).

Unofficial app, not affiliated with Audible or Amazon. Audible is a trademark of Audible, Inc.
