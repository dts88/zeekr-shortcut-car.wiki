# First install

> **App Lab 1.0.0.26 blocks sideloading.** Reportedly, the latest App Lab, 1.0.0.26, blocks installing any third-party app, so the method on this page no longer works on it. You can check your App Lab version in the head unit's app store. On 1.0.0.25 or earlier it still works: turn off automatic app updates in the app store first. We're still looking for a sideload method that is simple and low-key.

Zeekr Shortcut isn't in the head unit's app store. The first time, you install it through App Lab ("sideloading"). After that, the app updates itself: see [Updates](Updates).

Prefer to watch? brotatochip's [video guide](https://youtu.be/m2o2HcqdsOY) shows the whole first install step by step, starting at [5:36](https://youtu.be/m2o2HcqdsOY?t=336). Many thanks to brotatochip.

> **Important:** when an install finishes, always tap **Back** at the top left, never **Open**. This goes for every app you install through App Lab, not only Zeekr Shortcut. One tap on Open is enough to make later installs fail. See [Every time: tap Back, not Open](#every-time-tap-back-not-open).

Do it while parked.

## Allow App Lab's permissions

Do this each time App Lab is installed: the first time, and again if you had to reinstall it.

In the head unit's own permission settings (not App Lab's app page), find App Lab and allow all its permissions, including storage, camera, microphone, location and Bluetooth. Zeekr Shortcut runs inside App Lab, so it only gets the permissions App Lab has.

If you skip this, Zeekr Shortcut shows "Camera and storage permissions are required" and can't ask for them.

## Install

The App Lab browser can't search the web, so the way in is through YouTube. This route comes from Calvin Bui's [New Zeekr 7X Sideloading Method](https://calvin.me/zeekr-7x-sideloading-apps-new-method/). Thanks, Calvin.

1. Install **YouTube** from the head unit's app store. It isn't in App Lab.
2. In YouTube, open a video with a link in its description or comments, and tap the link. Some links don't open; try another.
3. In the page that opens, select some text and choose **Search** to get to a web search.
4. Go to the [latest release](https://github.com/dts88/zeekr-shortcut-car/releases/latest) and download the `ZeekrShortcut-*.apk` file.
5. Install it through App Lab. When it finishes, tap **Back**, not Open (see below).
6. Wait about 20 seconds, then open Zeekr Shortcut from its icon. The initial setup starts: see [Getting started](Getting-started).

## Every time: tap Back, not Open

![Once installed, tap Back at the top left, not Open](images/install-tap-back.png)

When an install finishes, the head unit's installer shows **Open** in the middle and **Back** at the top left. This goes for every app you install this way, not only Zeekr Shortcut, and for every update.

- Tap **Back**.
- Don't tap **Open**. The installer has a bug: after Open you can't get back, and the next install or update fails.

Then wait about 20 seconds and open Zeekr Shortcut from its icon.

## If the installer is already stuck

**Why:** after an earlier install, of any app, **Open** was tapped.

**What it looks like:** you open the APK to install it, and then:

- the installer shows **Installation failed**, and **Retry** doesn't help; or
- it shows the app as unknown, or shows the app you installed last with only **Open**, and you can't get to the install screen for the new version.

Try these in order:

1. In App Lab's app management page, give the Brave browser permission to read and write storage.
2. Open the installer again and tap **Back** at the top left. Don't tap **Open** or **Install** in the middle.
3. Restart the head unit.
4. Leave it. After a few days the head unit closes the installer by itself.

This is a bug in the head unit's system, so none of these is sure to work, or to work right away.

## See also

- [Updates](Updates)
- [If App Lab disappears](If-App-Lab-disappears)
