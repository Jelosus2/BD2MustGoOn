# BD2 Must Go On

An unofficial Android app that lets you use the uncensored artwork and R18 voices from the PC version of **Brown Dust 2**.

BD2 Must Go On uses Shizuku to edit the game's local data. You don't need root, a PC or a modified game APK.

[Download the APK](https://github.com/Jelosus2/BD2MustGoOn/releases) · [Report a bug](https://github.com/Jelosus2/BD2MustGoOn/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/Jelosus2/BD2MustGoOn/issues/new?template=feature_request.yml) · [Ko-fi](https://ko-fi.com/jelosus1) · [Patreon](https://www.patreon.com/cw/jelosus1)

## Features

- Enable uncensored art and R18 voices independently.
- Full Korean and partial Japanese R18 voice support.
- Check if a game update has reset your settings and reapply them.
- Restore the original settings whenever you want.
- Check for app updates on GitHub.

## Requirements

- Android 11 or newer.
- [Brown Dust 2](https://play.google.com/store/apps/details?id=com.neowizgames.game.browndust2) with the game data downloaded.
- [Shizuku](https://github.com/RikkaApps/Shizuku/releases) by RikkaApps or [thedjchi's unofficial fork](https://github.com/thedjchi/Shizuku/releases/tag/v13.7.0-thedjchi). If you have a MediaTek device or you're on Android 17 or newer, see [Shizuku compatibility](#shizuku-compatibility).

## Installation

1. Download the latest `.apk` from the [Releases](https://github.com/Jelosus2/BD2MustGoOn/releases) page and install it.
2. Open BD2 Must Go On. If you don't have Shizuku installed, the setup screen will link to the recommended version. Install it and follow the [wireless debugging guide](https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging) to pair your device and start Shizuku.
3. Open BD2 Must Go On, tap **Allow** and approve the Shizuku request. If you don't get a prompt, grant access from Shizuku and tap **Refresh** in BD2 Must Go On.

If you restart your phone, you'll need to start Shizuku again the next time you want to use the app.

## Shizuku compatibility

On some MediaTek phones, Shizuku can be running and show BD2 Must Go On as authorized, but the app still times out when connecting to the file service. Five users with MediaTek devices have confirmed that [thedjchi's fork](https://github.com/thedjchi/Shizuku/releases/tag/v13.7.0-thedjchi) fixed this for them. It also adds Android 17 support.

If official Shizuku works for you, tap **Continue anyway**. You can tick **Don't show again** to hide the startup warning. If the connection times out later, you can still download the fork from the error screen.

The fork is an unofficial build with elevated access. Only install it if you trust the developer. If you decide to switch, stop and uninstall **Shizuku only**. Install the fork, start it and grant BD2 Must Go On access again. You can leave the game and BD2 Must Go On installed.

## Using the app

1. Enable **Uncensored art**, **R18 voices** or both.
2. Tap **Apply**. This will close the game if it's running.
3. Once the app shows a success message, tap **Open game**.

If you see **Reset by a game update**, tap **Apply** again. To go back to the original settings, disable both options and tap **Apply**.

If the process gets interrupted, leave the game closed, reopen BD2 Must Go On and tap **Refresh** so it can check for unfinished changes. Avoid clearing either app's data as you could lose the recovery files or your guest account.

## Reporting bugs

Tap **⋮ → Report a bug** in the app or [open the bug report form](https://github.com/Jelosus2/BD2MustGoOn/issues/new?template=bug_report.yml) on GitHub.

If you'd like to include a log, tap **⋮ → Export logs** and attach the saved `.txt` file to your report. It already includes your device model, chipset, software versions, Shizuku variant and status, compatibility flags, free storage and recent app events, so you can skip the device and software details on the form.

Logs stay on your device until you export them. GitHub issues are public, so please review the file before attaching it.

## Support

If you find the app useful, you can support its development through [Ko-fi](https://ko-fi.com/jelosus1) or [Patreon](https://www.patreon.com/cw/jelosus1). Thank you! <3

## Disclaimer

BD2 Must Go On is an unofficial fan project. It is not affiliated with or endorsed by NEOWIZ.

All game artwork, audio, characters and trademarks belong to their respective owners. Use the app at your own risk.
