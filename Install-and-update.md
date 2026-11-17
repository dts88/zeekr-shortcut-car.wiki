# Install and update

Zeekr Shortcut isn't in the head unit's app store. You install it once through App Lab ("sideload"), and after that the app updates itself.

Do it while parked.

## Every time: tap Back, not Open

![Once installed, tap Back at the top left, not Open](images/install-tap-back.png)

When an install finishes, the head unit's installer shows **Open** in the middle and **Back** at the top left.

- Tap **Back**.
- Don't tap **Open**. The installer has a bug: after Open you can't get back, and the next install or update fails.

Then wait about 20 seconds and open Zeekr Shortcut from its icon.

## If the installer is already stuck

**What it looks like:** you open the APK to install it, but the installer shows the app as unknown, or shows the app you installed last with only **Open**. You can't get to the install screen for the new version.

Try these in order:

1. In App Lab's app management page, give the Brave browser permission to read and write storage.
2. Open the installer again and tap **Back** at the top left. Don't tap **Open** or **Install** in the middle.
3. Restart the head unit.
4. Leave it. After a few days the head unit closes the installer by itself.

This is a bug in the head unit's system, so none of these is sure to work, or to work right away.

## Allow App Lab's permissions

Do this each time App Lab is installed: the first time, and again if you had to reinstall it.

In the head unit's own permission settings (not App Lab's app page), find App Lab and allow all its permissions, including storage, camera, microphone, location and Bluetooth. Zeekr Shortcut runs inside App Lab, so it only gets the permissions App Lab has.

If you skip this, Zeekr Shortcut shows "Camera and storage permissions are required" and can't ask for them.

## First install

The App Lab browser can't search the web, so the way in is through YouTube:

1. Install **YouTube** from the head unit's app store. It isn't in App Lab.
2. In YouTube, open a video with a link in its description or comments, and tap the link. Some links don't open; try another.
3. In the page that opens, select some text and choose **Search** to get to a web search.
4. Go to the [latest release](https://github.com/dts88/zeekr-shortcut-car/releases/latest) and download the `ZeekrShortcut-*.apk` file.
5. Install it through App Lab. When it finishes, tap **Back**, not Open.
6. Wait about 20 seconds, then open Zeekr Shortcut from its icon. The initial setup starts.

## Updates (recommended)

Update from inside the app rather than downloading the APK again:

1. Go to **Settings → Updates & about** and tap **Check for updates**.
2. If a new version is found, tap **Download and install**.
3. A reminder about the installer appears (the picture above). Tap **Got it, download**.
4. The first time, the app may ask for the **Install unknown apps** permission. Tap **Open settings**, allow it, come back and tap **Check for updates** again.
5. When the download finishes, the installer opens. Install, then tap **Back**, not Open.
6. Wait about 20 seconds, then open the app from its icon.

Why this way:
- Fewer steps, and no browser needed.
- Each download is checked against GitHub's checksum before the installer opens.
- The reminder to tap Back appears before every update.
- Your settings are kept.

**Versions to receive** (in the same page) sets whether you get only stable versions or betas too.
