# Security

Found a vulnerability in Restless? Write to [support@reliably.software](mailto:support@reliably.software) with "Security" in the subject, not in a public bug report. Include the Restless and macOS versions and the steps to reproduce it. Please give us reasonable time to release a fix before you publish it.

Fixes come in a new release. Older versions are not patched.

## How it is built

Restless makes no network connections and has no entitlements.

It asks for one permission, Accessibility, which newer versions of macOS call Device Control and Data Access. Look Active uses it to move the pointer. If it is already allowed when you set up the closed lid, the setup also uses it to find the right switch in System Settings.

Staying awake with the lid closed adds a helper that runs as root, only after you approve it in System Settings. It accepts two calls, hold and release, only from Restless signed with our Developer ID, and it runs one command: `pmset disablesleep`. It switches normal sleep back on when Restless quits, crashes or does not answer for a minute.

## Check your copy

Every release is signed with our Developer ID, uses the hardened runtime and is notarized by Apple.

```bash
spctl --assess --verbose /Applications/Restless.app
```

`accepted` and `source=Notarized Developer ID` mean that Apple has notarized this copy and nobody has changed it since.
