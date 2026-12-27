# NotchApp

Music, timers, messages, calls, files and more in the notch of your Mac.

### [Download the newest version](https://github.com/Dvdr08/NotchApp/releases/latest)

### [Updates: what's new in every version](Updates/README.md)

Needs macOS 26 or later. Works on Apple silicon and Intel Macs.

## Install

1. Open the downloaded file and drag NotchApp onto the Applications folder.
2. Open it from Applications. macOS says it can't check the app, because it isn't registered with Apple. Click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to NotchApp.
4. NotchApp asks to replace Apple's bars. This is optional, see below.

## Replacing Apple's bars

To show volume, brightness, messages and calls in the notch instead of Apple's own displays, NotchApp needs a permission from macOS. Click **Allow** in NotchApp, and then:

- **Before macOS 27.3:** turn on NotchApp under **Accessibility**.
- **macOS 27.3 and later:** this is now called **System & App Protection Override**, and macOS shows a red warning. Only **Override System Protections** works for this. **Choose Apps** is not enough.

The warning is real: this permission lets an app read your messages, photos and what you type, and macOS can't limit it to the volume keys. NotchApp uses it to handle the volume and brightness keys, to read and answer Apple's notifications for messages, calls and AirDrop, to notice a Focus, to see how much room the menus leave, and to send files with AirDrop. It doesn't record what you type.

Rather not? Click **Cancel**. NotchApp keeps working, and Apple's own displays stay.

## Update

From 0.9.7 on, NotchApp tells you when there is a new version. Click the button, and it downloads it, puts it in place and starts again. Your settings stay. It only installs a version that was signed with the same key as the one you have.

Coming from 0.9.6 or older? Once more by hand: download the newest version, quit NotchApp from its menu bar icon, drag the new one onto Applications and choose **Replace**. If macOS says it can't check the app, do step 3 of Install again.

## What goes over the internet

- **Updates:** every hour it asks GitHub for the newest version number. You can turn this off. The new version itself is only downloaded when you click.
- **Lyrics:** the song's title, artist, album and length go to lrclib.net. You can turn this off.
- **Weather:** your approximate location goes to open-meteo.com. This is off until you turn it on.
