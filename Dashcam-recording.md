# Dashcam recording

Records the car's surround view cameras (front, rear, left and right) to a USB drive, in 1-minute clips. It can also record the rear cabin camera.

![Main screen, before and while recording](images/dashcam-action-panel.png)

## Before you start

- Insert a USB drive. The USB-A port is recommended: the Type-C port loses power after you leave the car.
- Recordings go to the USB drive only. Without one, recording doesn't start.
- Videos and photos aren't encrypted. Anyone with the drive can watch them.

## Turn it on

- **By hand:** on the main screen, tap **Start recording**. The button turns red and shows how long it has been recording. Tap **Stop recording** to stop.
- **Every time the app opens:** turn on **Settings → Recording → Record on launch**.
- **After the head unit restarts:** keep **Settings → General → Start on boot** on (it is on by default). The app starts by itself and turns back on what was on.

The small text on the record button says what happens when the screen goes off. To keep recording after you leave the car, see [Sentry recording](Sentry-recording).

## Options

**Settings → Recording → Picture and sound**

![Settings → Recording → Picture and sound](images/dashcam-settings.png)

| Option | What it does | Default |
|---|---|---|
| **Cameras** | *Surround*, or *Surround + rear cabin*. | Surround |
| **Recording quality** | *Save space* (10 fps, low bitrate), *Balanced* (20 fps, medium bitrate) or *Sharpest* (no frame rate cap, high bitrate). Shows about how many GB an hour it takes and how many hours fit on your USB drive. | Balanced |
| **Detailed settings** | Resolution, frame rate, bitrate, codec and clip length for each camera, and the main-screen layout. | 1-minute clips |
| **Record sound** | Records the sound inside and outside the car with the surround view. Asks for the microphone permission. | On |

**Settings → Storage**

| Option | What it does | Default |
|---|---|---|
| **Storage location** | Which USB drive to record to. | USB drive |
| **Storage caps** | When videos or photos go over the cap, the oldest unlocked files this app made are deleted. Enter 0 for no cap: nothing is deleted, and recording stops when the drive is full. | Videos 10 GB, photos 10 GB |

To keep a clip from being deleted, see [Lock footage](Lock-footage).

**Settings → General → Display**

| Option | What it does | Default |
|---|---|---|
| **Recording status readout** | Shows the elapsed time and current clip number in a corner while recording. | Off |
| **Less motion while recording** | Turns off transitions and other decorative animation while recording, leaving more of the head unit's graphics power for recording. The record button and its progress ring still animate. | Off |

## Where the files are

On the USB drive: videos in `DCIM/EVCam_Video`, photos in `DCIM/EVCam_Photo`.
To watch them in the car, tap **Videos** or **Photos** on the main screen. See [Videos and photos](Videos-and-photos).

## Good to know

- If the factory 360 view or another app takes a camera, that camera pauses and starts recording again when it is free.
- The car's **Child view** (its rear cabin view) and Zeekr Shortcut can't use the cameras at the same time, and the app on screen comes first. While Zeekr Shortcut is on screen, Child view can't open. When Zeekr Shortcut is in the background, Child view opens and recording pauses; it starts again when you close Child view.
- To watch the rear cabin without interrupting the recording, use [Super mirror](Super-mirror) set to **Rear + rear cabin** (Settings → Super mirror). It stays inside the app, so recording carries on.
- If you see "USB drive writes too slowly", use a faster drive. See [Tips and limitations](Tips-and-limitations).

## See also

- [Sentry recording](Sentry-recording)
- [Lock footage](Lock-footage)
- [Driving info bar](Driving-info-bar)
- [Timestamp and plate number](Timestamp-and-plate-number)
