<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/icon-dark.png">
    <img src="images/icon.png" width="128" alt="Restless icon: a blue eye with a golden moon in it and three rays above">
  </picture>
</p>

# Restless

**Get your Mac working overtime, while saving energy.**

A menu bar app for long jobs and long lunches. It keeps your Mac awake, dims the screens when you step away, and lets a MacBook carry on with its lid closed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/restless-dark.png">
  <img src="images/restless-light.png" alt="Restless on a Mac. Its menu says Awake, until 12:00, with buttons for no end, 1, 2, 4 and 8 hours and until 16:00. Beside it, the window that sets up staying awake with the lid closed.">
</picture>

## Install

1. Download **Restless.dmg** from the [latest release](https://github.com/rsdev-official/restless/releases/latest).
2. Open it, drag Restless to Applications and open it there.
3. Click the eye in the menu bar and choose how long.

Needs macOS 15.5 or later, on Apple silicon or Intel. The app is free at home and at work, signed and notarized by Apple. To update, quit it, download the new version and replace the old one. Your settings stay.

## Use

- **Stay awake** for 1, 2, 4 or 8 hours, until the end of your day, or until you turn it off. Option-click the eye to switch it on or off without the menu.
- **Dim the screens:** after 10 minutes without you, or the time you set. Press a key or move the pointer, and each returns to its own level. With a video, a call or a game in front, you do not count as away.
- **Close the lid:** set it up once in Settings, and a MacBook keeps working, even on battery and without a monitor. The screen turns off and locks, and a short sound tells you the Mac is still awake.
- **Save the battery:** Restless pauses below 10% so that the Mac can sleep. You can change that limit.
- **See what else** keeps the Mac awake: Restless names the other apps.
- **Look Active,** off until you turn it on: chat apps do not show you as away.

An awake Mac needs air, so do not put it in a closed bag. With its lid closed it goes to sleep by itself when it gets hot or the battery runs low. On Intel Macs, monitors not made by Apple get a darker picture instead of a dimmer backlight.

## Privacy and permissions

Restless makes no network connections and collects nothing. To tell whether you are at the Mac, it checks where the pointer is and how long ago you last pressed a key, clicked or scrolled, never which key. The [privacy policy](https://www.reliably.software/restless/privacy/) is short.

Staying awake and dimming need no permission. The two extras do:

- **The closed lid** needs an administrator's approval, once, for a small helper. All the helper can do is switch sleep off and back on. Normal sleep returns when Restless is turned off, quits, crashes or hangs.
- **Look Active** needs Accessibility, which newer versions of macOS call Device Control and Data Access, because it moves the pointer a tiny step and back. While it is on, the Mac does not lock itself, so lock it when others can reach it. If Accessibility is already allowed, the closed lid's setup also uses it to find the right switch in System Settings.

## Help

See [common questions](https://www.reliably.software/restless/support/), including how to remove Restless. [Report a bug](https://github.com/rsdev-official/restless/issues/new/choose) here, where everyone can read it, or write to [support@reliably.software](mailto:support@reliably.software) if it is private. For a vulnerability, see [SECURITY.md](SECURITY.md).

---

[License](LICENSE.txt): free for everyone, and companies and schools may install it for their people. Please link to this page instead of sharing copies. The source code is not published here. © 2025–2026 Reliable Solutions. External monitors are controlled with code from [MonitorControl](https://github.com/MonitorControl/MonitorControl), MIT. Mac and macOS are trademarks of Apple Inc.; Restless is not affiliated with Apple or MonitorControl.
