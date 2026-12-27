# NotchApp

Music, timers, messages, calls, files and more in the notch of your Mac.

### [Download the newest version](https://github.com/Dvdr08/NotchApp/releases/latest)

### [Updates: what's new in every version](UPDATES.md)

Needs macOS 26 or later. Works on Apple silicon and Intel Macs.

## Install

1. Open the downloaded file and drag NotchApp onto the Applications folder.
2. Open it from Applications. macOS says it can't check the app, because it isn't registered with Apple. Click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to NotchApp.
4. NotchApp asks to replace Apple's bars. Click **Allow** and turn on NotchApp under Accessibility. Without it, Apple's own displays for volume, brightness, messages and calls keep showing up.

## Update

From 0.9.7 on, NotchApp tells you when there is a new version. Click the button, and it downloads it, puts it in place and starts again. Your settings stay. It only installs a version that was signed with the same key as the one you have.

Coming from 0.9.6 or older? Once more by hand: download the newest version, quit NotchApp from its menu bar icon, drag the new one onto Applications and choose **Replace**. If macOS says it can't check the app, do step 3 of Install again.

## What goes over the internet

- **Updates:** every hour it asks GitHub for the newest version number. You can turn this off. The new version itself is only downloaded when you click.
- **Lyrics:** the song's title, artist, album and length go to lrclib.net. You can turn this off.
- **Weather:** your approximate location goes to open-meteo.com. This is off until you turn it on.
