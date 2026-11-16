# Tips and limitations

## If the USB drive can't keep up

If recording stops working properly on the USB drive because the files have grown too large:

1. **Lower the frame rate to 10 fps first.** In **Settings → Recording → Detailed settings**, tap
   each camera under *Cameras on* and set **Frame rate** to *10 fps (cap)*.
2. **Still not working? Then lower the bitrate** for those cameras.

Changes apply from the next recording.

A dash cam's main job is a clear picture. At 10 fps motion looks choppy, but each frame stays sharp.

For anything else, [open an issue](https://github.com/dts88/zeekr-shortcut-car/issues) and describe what happened. Please don't post a [diagnostics report](Settings-backup-and-diagnostics) there: it includes your settings, smart button IDs and network addresses. Send it to dts88 by private message in the owners' group chat.

## Limitations

- Built for the ZEEKR 7X. Only the camera recognised as the composite stream is split; a head unit
  that does not provide one gets nothing split.
- Factory features come first: the built-in 360° view, reversing camera and parking cameras can
  reclaim a camera at any time.
- Recording on launch is off by default. With Sentry Mode on, the surround
  view keeps recording with the screen off and the rear cabin resumes when the screen turns on.
  Without Sentry Mode, recording pauses with the screen off and resumes when it turns on.
- For now, the front cabin camera is one-shot: it turns itself off when you leave the car.
- Cropping a surround view is switched off for now.
- On-vehicle validation is ongoing. Automated tests cover the pure logic only; test in a stationary
  vehicle first.
