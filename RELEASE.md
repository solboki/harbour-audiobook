## Audiobook 0.9.6

### New: a clear warning when the Audible sign-in has expired

Amazon can remove the phone from your account (password change, "sign out of all devices", device removed from the account). Until now the app kept playing while position sync silently stopped working in both directions, and the only hint was a raw error on the library page. The player page now shows a warning, and the library page a plain message: sign out and sign in again in Settings. Your downloaded books and local positions are kept.

### Reminder of the main features

Native Sailfish library, background download, player with chapters, speed and sleep timer, position sync with Audible, lock screen and headset controls, car screens through Sailplay with the Browse button, Sailjail sandbox, interface in ten languages.

### Installation

```
devel-su pkcon install-local harbour-audiobook-0.9.6-1.<arch>.rpm
```

All the Python modules the app needs are bundled. Requires Sailfish OS 5. Packages are provided for `aarch64`, `armv7hl` and `i486`: pick the one matching `uname -m` on your device (`armv7l` means `armv7hl`).

Unofficial app, not affiliated with Audible or Amazon. Audible is a trademark of Audible, Inc.
