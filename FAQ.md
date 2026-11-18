# FAQ

- [How do I install it?](#how-do-i-install-it)
- [Which cars and regions does it work on?](#which-cars-and-regions-does-it-work-on)
- [Is it safe?](#is-it-safe)
- [Does it collect my data?](#does-it-collect-my-data)

## How do I install it?

Install it once through App Lab; after that, update from inside the app. When an install finishes, tap
**Back** at the top left, never **Open**. This goes for every app you install through App Lab.
Steps, and what to do if the installer is stuck: [First install](First-install). Or watch brotatochip's
[video guide](https://youtu.be/m2o2HcqdsOY).

## Which cars and regions does it work on?

It is made for the **ZEEKR 7X** and needs App Lab on the head unit. The initial setup asks which
side the driver sits on, so it suits left- and right-hand-drive cars.

Other ZEEKR models are not supported. For the ZEEKR 009, see wysie's
[Zeekr Companion](https://github.com/wysie/zeekr-shortcut-car).

If it doesn't work on your 7X, [open an issue](https://github.com/dts88/zeekr-shortcut-car/issues). If you have a report from
Settings → General → Diagnostics, don't post it there: send it to dts88 by private message in the owners' group chat.

## Is it safe?

- **It is not a safety system.** It does not replace the factory dash cam, reversing camera or
  blind-spot monitor, and is not certified for any vehicle safety function. Don't operate it while driving.
- **Factory features come first.** The factory 360° view, reversing camera and parking cameras can take
  a camera back at any time.
- **It changes the car only when you ask**, for example when you switch the drive mode or press a smart
  button you have set up.
- **The head unit's storage is spared.** Recordings go to a USB drive only, so the head unit's built-in
  storage, which can't be replaced, isn't worn out.
- **The code is open.** Everything is published under GPL-3.0 and can be checked.

Full safety notice: [安全须知](https://github.com/dts88/zeekr-shortcut-car/blob/main/README.zh-CN.md#安全须知).

## Does it collect my data?

No. There is no account, no sign-in and no developer server, and nothing is uploaded.

- **Internet**: the app goes online only when you tap **Check for updates**. It asks GitHub for new
  versions and downloads them from GitHub. No device information is sent, and each download is checked
  against GitHub's checksum.
- **Send to phone** works on your local network only, only while the dialog is open, from a one-off
  random address, and for that one file.
- **Recordings and photos** stay on your USB drive. They can show faces, number plates and places;
  follow local law before sharing them.
- **Sound**: *Record sound* (on by default) records sound inside and outside the car with the surround
  view. Turn it off in Settings → Recording → Record sound.
- **Location** is used only by the Driving info bar, and only if the head unit has already granted
  location permission; the app doesn't ask for it. If the bar shows coordinates, they are recorded into
  the video.
- **Plate number stamp**: when on, the plate number you enter is stamped on recordings.
- **Bluetooth** is used only for smart buttons.
- **Diagnostics reports** are made only when you export one, and leave the car only if you send them.
  A report includes your settings (with your plate number), smart button IDs and network addresses.
  Don't post it in public; send it to dts88 by private message in the owners' group chat.
