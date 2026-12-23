<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/icon-dark.png">
    <img src="images/icon.png" width="128" alt="Restless icon: a blue eye with a golden moon in it and three rays above">
  </picture>
</p>

# Restless

**Get your Mac working overtime, while saving energy.**

A menu bar app for long jobs and long lunches. It keeps your Mac awake for 1, 2, 4 or 8 hours, until the end of your day, or until you turn it off. When you step away it dims every screen, and each returns to its own level when you press a key or move the pointer.

Two extras are off until you turn them on: looking active in chat apps, and carrying on with a MacBook's lid closed.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/menu-dark.png">
    <img src="images/menu-light.png" width="380" alt="The top of the Restless menu: Awake, with buttons for no end, 1, 2, 4 and 8 hours and until the end of the day">
  </picture>
</p>

## Install

1. Download **Restless.dmg** from the [latest release](https://github.com/rsdev-official/restless/releases/latest).
2. Open it and drag Restless to Applications.
3. Open Restless and click the eye in the menu bar.

Needs macOS 15.5 or later, on Apple silicon or Intel. The app is notarized by Apple.

Restless does not look for new versions. To update, quit it, download the latest version and replace the one in Applications. Your settings stay.

## Privacy

Restless makes no network connections and collects nothing. To tell whether you are at the Mac, it checks where the pointer is and how long ago you last pressed a key, clicked or scrolled. It never reads which key.

[SECURITY.md](SECURITY.md) says how it is built and how to check your copy.

## Dimming and battery

Screens dim after 10 minutes without you, or after the time you set. With a video, a call or a game in front, you do not count as away.

On battery, Restless pauses below 10% so that the Mac can sleep. You can change that limit. It also shows which other apps are keeping the Mac awake.

On Intel Macs, monitors not made by Apple get a darker picture instead of a dimmer backlight.

## Look Active

Off until you turn it on. While you are away it moves the pointer a tiny step and back, so chat apps keep showing you as active. The screens still dim, but they do not turn off and the Mac does not lock itself, so lock it when others can reach it. Whether you may use it at work is between you and your employer.

It needs the Accessibility permission, which newer versions of macOS call Device Control and Data Access. Restless uses it to move the pointer and, if you set up the closed lid, to find the right switch in System Settings.

## With the lid closed

For MacBooks, and off until you set it up. While Restless is on, you can close the lid and the Mac keeps working, even on battery and without a monitor. The screen turns off and locks as it does in sleep, and a short sound tells you the Mac is still awake.

The Mac goes to sleep by itself if it gets hot, or if the battery falls below 10% or your own higher limit. An awake Mac still needs air: do not put it in a closed bag.

macOS allows this only through a helper with administrator rights, so you approve it once in System Settings with an administrator's password. All the helper can do is switch sleep off and back on. Normal sleep returns when Restless is turned off, quits, crashes or hangs.

## Uninstall

1. In Restless's settings, turn off **Open at login**.
2. If you set up the closed lid, turn off **Stay awake with the lid closed** there too, and click **Remove** to take out the helper.
3. Quit Restless and move it from Applications to the Trash.
4. If you allowed Accessibility, remove Restless from that list in System Settings › Privacy & Security.

Two files may stay behind, and you can delete them: the settings in `~/Library/Preferences/reliablesolutions.Restless.plist` and, if you turned it on, the activity log in `~/Library/Logs/Restless.log`.

## Help

[Report a bug](https://github.com/rsdev-official/restless/issues/new/choose). Reports are public, so send anything private to [support@reliably.software](mailto:support@reliably.software) instead. The file from Settings › About › Export Diagnostics helps us most. It is plain text, so you can read it first.

## License

**Free at home and at work**, on as many Macs as you like. Companies, schools and other organizations may install it for their staff, students and members.

The full terms are in [LICENSE.txt](LICENSE.txt), in English and Polish. The source code is not here, only the releases. Please link to this page instead of uploading copies elsewhere.

---

© 2025–2026 Reliable Solutions, Poland. Controlling external monitors uses code from [MonitorControl](https://github.com/MonitorControl/MonitorControl) under the MIT license. Mac and macOS are trademarks of Apple Inc. Restless is not affiliated with Apple, MonitorControl or the makers of any chat app.
