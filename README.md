# Nova Feed Companion

An unofficial replacement for Nova Launcher's **Nova Google Companion**. It brings the Google feed (Discover) back to the left of Nova's first home screen, with the help of [Shizuku](https://shizuku.rikka.app/).

Swipe right on the first home screen and the feed slides in with your finger. Swipe left on the feed, or go back, to close it.

**Download:** get the APK from the [latest release](../../releases/latest).

> This project is not made or supported by Nova Launcher, Google or Shizuku. All names belong to their owners.

## Why this app exists

Nova can't show the Google feed by itself, so it uses a separate companion app that connects to the Google app. In December 2026 that stopped working: from version 17.84.16, the Google app only accepts that connection from system apps. A companion app that you install yourself is refused.

The Google app also has the feed as a screen of its own. Regular apps aren't allowed to open it, but Android's shell user is. Shizuku lets an app work as that shell user, without root. This companion uses that to open the feed and slide it in from the left when you swipe.

## What you need

- **Android 16 or newer**
- **Nova Launcher** as your home app
- **The Google app**, with Discover turned on
- **Shizuku**, installed and running
- No root

Tested on:

| Phone | Android | Result |
|---|---|---|
| Xiaomi, HyperOS 4 | 17 | Works |
| OnePlus, OxygenOS | 16 | Works after tapping **Allow the feed screen** (step 3) |

Other phones may work too, but haven't been tested. The app uses hidden parts of Android, so a system update or a Google app update can break it.

## Installation

### Step 1: Install and start Shizuku

1. Install Shizuku from [Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api) or [GitHub](https://github.com/RikkaApps/Shizuku/releases).
2. Turn on **Developer options**: open the phone's settings, find **Build number** (on Xiaomi: **OS version**) and tap it seven times.
3. In Developer options, turn on **USB debugging** and **Wireless debugging**. Your phone must be connected to Wi-Fi.
4. Open Shizuku and choose **Pairing** under wireless debugging.
5. In the phone's settings, open **Wireless debugging** and tap **Pair device with pairing code**. Enter the code in Shizuku's notification.
6. Go back to Shizuku and tap **Start**. It should now say that Shizuku is running.

If something goes wrong:

- **Xiaomi:** if you can't enter the code in the notification, set the notification style to **Android**. If Shizuku says that adb's permission is limited, also turn on **USB debugging (Security settings)**.
- **OnePlus / OPPO:** if Shizuku says that adb's permission is limited, turn off **Permission monitoring** in Developer options.
- **Shizuku keeps stopping:** allow it to run in the background, and leave USB debugging and Developer options on.

The [official Shizuku guide](https://shizuku.rikka.app/guide/setup/) has more details and help for other brands.

> **After a restart** of the phone, Shizuku has to be started again (only the last step). Shizuku 13.6.0 and newer can also start by itself when the phone connects to a trusted Wi-Fi network.

### Step 2: Install the companion

1. Uninstall the original Nova Google Companion if you have it. Both apps use the same package name but a different signature, so Android won't install one over the other.
2. Download the APK from the [latest release](../../releases/latest).
3. Open the file and install it. Android may ask you to allow installing apps from your browser or file manager.

### Step 3: Set it up

1. Open **Nova Feed Companion** from your app list.
2. Tap **Allow Shizuku** and allow access. The status should say **Shizuku: ready**.
3. Tap **Open the feed** to try it.
4. If the feed doesn't open and the status says **Feed screen: blocked by Android**, tap **Allow the feed screen**. See [Security](#security) for what this does.
5. Open Nova Settings, search for **Google Discover** and turn it on.
6. Go to your first home screen and swipe right.

## Settings

Open **Nova Feed Companion** from your app list. Under **Animation**:

| Setting | What it does | Default |
|---|---|---|
| **Fade the feed in and out** | The feed is see-through at the edge of the screen and becomes solid once it covers half the screen, both when it comes in and when it goes out. This hides the short dark moment while Google draws the feed. Turned off, the feed is solid all the way. | On |
| **Slide: Follow finger** | The feed moves with your finger. Let go past 40 % of the screen (or flick) and it opens, otherwise it slides back. Closing works the same way. | Selected |
| **Slide: Fly in** | The feed follows your finger only for the first few percent. After that it slides in by itself. A short swipe left on the feed slides it out by itself. | |

Changes apply from the next swipe.

## Security

- Only Nova Launcher can use the companion's feed service. The app doesn't have internet permission.
- Shizuku gives apps far-reaching access to your phone. Only allow apps that you trust.
- While the feed is opening or in front, the app reads the touchscreen through Shizuku to follow your finger. It only uses this for the swipe and doesn't store it.
- **Allow the feed screen** is only needed on some phones. It lets Android's shell user draw over other apps. From then on, every app you allow in Shizuku, and every computer connected through ADB, can do that too. You can turn it off again with the same button.
- The APK is marked as debuggable, because Nova doesn't connect to it otherwise.

## Good to know

- The feed follows the phone's light or dark mode. The companion can't set this separately.
- Following your finger only works in portrait.
- The feed stays loaded in the background after you close it, so it comes back where you left it. Going back with the Back button closes it completely, and the next time it starts at the top.

## Troubleshooting

| Problem | What to do |
|---|---|
| Nothing happens when you swipe | Open the companion and check that it says **Shizuku: ready**. After a restart, start Shizuku first. |
| Shizuku is running, but the companion says it isn't | Force stop the companion in the phone's app settings and open it again. |
| **Feed screen: blocked by Android** | Tap **Allow the feed screen**. |
| The APK won't install | Uninstall the original Nova Google Companion first, and check that you have Android 16 or newer. |

For a bug report, add your phone model, the versions of Android, Nova and the Google app, and the output of:

```sh
adb logcat -d -s NovaFeed
```
