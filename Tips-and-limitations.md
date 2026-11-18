# Tips and limitations

## If the USB drive can't keep up

If recording stops working properly on the USB drive because the files have grown too large:

1. **Lower the frame rate to 10 fps first.** In **Settings → Recording → Detailed settings**, tap
   each camera under *Cameras on* and set **Frame rate** to *10 fps (cap)*.
2. **Still not working? Then lower the bitrate** for those cameras.

Changes apply from the next recording.

A dash cam's main job is a clear picture. At 10 fps motion looks choppy, but each frame stays sharp.

For anything else, [open an issue](https://github.com/dts88/zeekr-shortcut-car/issues) and describe what happened. Please don't post a [diagnostics report](Settings-backup-and-diagnostics) there: it includes your settings (with your plate number), smart button IDs and network addresses. Send it to dts88 by private message in the owners' group chat.

## Limitations

- Made for the ZEEKR 7X with App Lab. It needs the combined surround camera stream that App Lab provides; without it, there is no surround view to show or record.
- Factory features come first: the factory 360° view, reversing camera and parking cameras can take a camera back at any time. See [Dashcam recording](Dashcam-recording#good-to-know).
- When the screen goes off, only the surround view keeps recording. See [Sentry recording](Sentry-recording).
- Testing on the car is ongoing. Try a new version in a parked car first.
