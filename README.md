# Frost Panel

A frosted-glass control centre and notification panel for Android.

<p>
  <img src="screenshots/3-controls.jpg" width="260" alt="Controls">
  <img src="screenshots/4-notifications.jpg" width="260" alt="Notifications">
</p>

## Features

- Swipe down from the **top right** for controls, or the **top left** for notifications (you can swap sides)
- Wi-Fi, mobile data, Bluetooth and airplane mode, with more options when you hold the block
- Music controls with album art, seek bar and volume
- Brightness and volume sliders
- **+** button to add, remove and reorder shortcuts, including your own apps
- Notification cards you can swipe away or clear all at once
- Animations and a blurred glass background

## Install

Needs **Android 12 or newer**.

1. Download the APK from [Releases](../../releases) and install it.
2. Open the app and turn on **Accessibility**.
3. If Android says the setting is restricted, open the app’s info page, tap **⋮** and choose **Allow restricted settings**.
4. Turn on the other permissions you want.

## Permissions

| Permission | Why |
|---|---|
| Accessibility | Shows the panels, takes screenshots, locks the screen |
| Modify system settings | Brightness and rotation |
| Do Not Disturb | Focus button |
| Notification access | Notifications and music |
| Ignore battery optimisation | Keeps the panel running |

**Privacy:** each time a panel opens, the app captures your screen to create the blur. The picture stays in memory and isn’t saved. The app doesn’t ask for internet access.

## Shizuku (optional)

With [Shizuku](https://shizuku.rikka.app/), Wi-Fi, data, Bluetooth, airplane mode and dark mode can switch directly. Without it, Android’s settings open instead.

## Known issues

- On some phones, changing volume without Shizuku can make the app behind pause or blink.
- This is an early version, so expect bugs.

## Build it yourself

The source is inside `control-panel-v3.zip`. GitHub Actions builds the APK when the repo is updated.

## About

Made with help from AI. Not affiliated with or endorsed by Apple.
