# ZeTime Connect

An unofficial web tool for the **MyKronoz ZeTime** hybrid smartwatch, made after the official ZeTime / MyKronoz app stopped working.

It runs in the browser and talks to the watch directly over Bluetooth (Web Bluetooth). There's no account, no server and no data sent anywhere.

> Not made by or affiliated with MyKronoz.

## What it does (test version 1)

- Connects to the watch
- Reads the serial number, firmware and hardware versions, and battery level
- Shows how many step, sleep and heart-rate records are stored on the watch
- Sets the watch to the phone's current time and time zone
- Keeps a connection log, with a **Copy log** button for troubleshooting

It only reads information and sets the time. It does not delete or change anything else on the watch.

## How to use it on iPhone

Safari and Chrome on iPhone don't support Web Bluetooth, so use a Web Bluetooth browser:

1. Install **Bluefy – Web BLE Browser** from the App Store.
2. Delete or force-quit the old ZeTime / MyKronoz app so it doesn't hold the connection.
3. Open this site's address in Bluefy.
4. Tap **Connect to watch** and choose your ZeTime from the list.
5. Tap **Set watch to phone time**.
6. If the hands don't match the time afterwards, use the watch's own **Settings › Time › Calibration**.

It also works in Chrome on a Mac, Windows PC or Android phone.

### Troubleshooting

- If the watch shows an "install the app" animation, it won't connect. Long-press the crown to skip it.
- If connecting fails, go to iPhone **Settings › Bluetooth**, tap ⓘ next to the ZeTime, choose **Forget This Device**, and try again.
- If something still fails, tap **Copy log** and keep the text: it shows every message sent to and received from the watch.

## How it works

The watch uses a custom Bluetooth protocol, reverse-engineered by the open-source [Gadgetbridge](https://gadgetbridge.org/gadgets/wearables/mykronoz) project. This page sends the same messages Gadgetbridge sends:

| Characteristic | Use |
|---|---|
| `8001` | Messages to the watch |
| `8002` | Watch replies (notifications); writing `03` confirms a message |
| `8004` | Messages the watch starts itself (notifications) |

Message format: `6F` · subject · `70` (request) or `71` (send) · payload length (2 bytes, little-endian) · payload · `8F`, split into 20-byte chunks.

## Status

Experimental. It has been tested against a simulated watch, not yet against a real ZeTime.

## Credits

Protocol information: [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge) and its ZeTime contributors.
