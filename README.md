<p align="center">
  <b>English</b> · <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <img src="images/hero.png" alt="Aircast: the settings window and the small panel by the clock" width="100%">
</p>

<h1 align="center">Aircast</h1>

<p align="center">
  <b>Wireless screen sharing for Windows.</b><br>
  Show your PC on a TV, and show a phone, tablet or another computer on your PC.
</p>

<p align="center">
  <a href="https://github.com/Malsoair/Aircast/releases/latest"><img src="https://img.shields.io/github/v/release/Malsoair/Aircast?label=version&color=4a6cf7" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-4a6cf7" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/language-English%20%7C%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-8a4fd0" alt="English and Arabic">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL%203.0-12809a" alt="GPL 3.0"></a>
</p>

<h3 align="center"><a href="https://github.com/Malsoair/Aircast/releases/latest">⬇ Download for Windows</a></h3>

---

## What it does

| | |
|---|---|
| 📺 **PC to TV** | Send a whole screen, or only one window, with sound. Up to 1080p at 60 fps. |
| 🖥 **TV as another screen** | Turn the TV into one more screen of your PC instead of a copy. Aircast asks before it adds the small display driver for it. |
| 📱 **Devices to PC** | Your PC works like an Apple TV. Anything that can show its screen on an Apple TV can show it on your PC, with sound. |
| 🎬 **Videos and photos** | Play videos sent from apps such as YouTube, and view photos and slideshows. |
| 🎵 **Music** | Play music from your phone on the PC. The song and its cover appear in Windows, and the media keys of the keyboard control it. |
| ⏺ **Record** | Save the received screen as a video or a screenshot. |
| 🔒 **You decide who connects** | Accept or decline each new device, or use a PIN code. |

Everything stays on your own network. There is no account, no ads and no tracking.

## Quick start

### Install

1. Download `Aircast-…-Setup.exe` from [the latest release](https://github.com/Malsoair/Aircast/releases/latest) and open it. No administrator is needed.
2. Windows may warn that the file is not signed. Click **More info**, then **Run anyway**.
3. If Windows asks about the network, choose **Allow**. Without it, other devices cannot find the PC.

The app then lives in a small icon next to the clock.

### Show your PC on a TV

1. Click the icon next to the clock.
2. Click your TV in the list. Some TVs show a code the first time: type it in.
3. To stop, click the same TV again.

### Show a phone or tablet on the PC

1. Check that **Receive device screen** is on in the panel.
2. On the iPhone or iPad, open Control Center and tap **Screen Mirroring**. On a Mac, use the same button in the menu bar.
3. Choose your PC, then click **Allow** on the PC.

Tick **Remember my choice** if that device should connect without asking next time. To change it later, open **Cast to PC → Known devices**.

To end a connection, click **Disconnect** next to the device.

### Play music from a phone

1. On the phone, play a song and tap the sound output button.
2. Choose your PC.

The song and its cover appear in the panel and in the Windows media controls. Use the buttons there, or the play, next and previous keys of your keyboard.

### The menu of the icon

Right-click the icon to see your TVs, the switch for receiving and Exit.

<img src="images/menu.png" alt="The icon menu, the question before a device connects, and the PIN code" width="100%">

## Receiving on your PC

<img src="images/receive.png" alt="The Cast to PC page" width="100%">

Move the mouse over the received picture to see its buttons, or use the keyboard:

| Key | Action | Key | Action |
|:---:|---|:---:|---|
| `F` | Full screen | `C` | Window without a frame |
| `R` | Record | `L` | Lock the window in place |
| `S` | Screenshot | `T` | Keep on top |
| `M` | Mute | `I` | Show statistics |
| `B` | Black or blurred background | | |

## What is sent to the TV

Open **Send to TV** and click **Picture** or **Sound**. The panel has the same choices behind **Options**.

<img src="images/settings.png" alt="The Send to TV page with the picture settings open" width="100%">

| Setting | Choices | Good to know |
|---|---|---|
| **Quality** | Low, Medium, High, Max | Max needs a cable or very fast Wi-Fi. |
| **Size** | Auto, 720p, 1080p | Use 720p on a slow network. |
| **Smoothness** | 30 or 60 fps | 60 for games and video, 30 for documents. |
| **Sound delay** | Auto, 0.5 to 2 s | 1 second is steady on LG TVs. The picture waits for the sound, so both stay together. |
| **Windows volume** | On or off | Windows makes the sent sound louder or quieter. The volume of the TV has its own slider. |

## English and Arabic

<img src="images/receive-ar.png" alt="The app in Arabic, from right to left" width="100%">

The app follows the language of Windows. You can also choose it in **Settings → General**. In Arabic, the whole app goes from right to left.

<details>
<summary><b>See the light theme</b></summary>
<br>
<img src="images/light.png" alt="The light theme" width="100%">
</details>

## What you need

- 64-bit Windows 10 or 11.
- Both devices on the same network.
- To send to a TV: a TV or streaming box that can show the screen of an Apple device. Most testing was done on LG TVs.
- To receive: an iPhone, iPad or Mac, or any other device or app that can send its screen to an Apple TV. It does not need Aircast.

Android phones cannot do this by themselves: they need an app that sends to an Apple TV.

## Something not working?

<details>
<summary><b>The TV or the PC is not in the list</b></summary>

- Check that both are on the same network, not on a guest network.
- In Windows, set the network to **Private**.
- Check that the router of that network is on. Without it a TV refuses connections, and some TVs also need internet.
- Open **Settings → System → Check the system** in the app. It looks at the network, the firewall and the graphics card.
</details>

<details>
<summary><b>The sound stutters on the TV</b></summary>

Set **Sound delay** to 1 second or more. On weak Wi-Fi, also lower **Quality** or **Size**.
</details>

<details>
<summary><b>The phone connects, but there is sound and no picture</b></summary>

Update to version 1.2.1 or newer. If the app asks you to connect again, start screen mirroring on the phone once more. You can also set **Cast to PC → Picture → Size** to 1080p.
</details>

<details>
<summary><b>There is a delay</b></summary>

This is normal when sending to a TV: the picture waits for the sound. It is fine for films and slides, but not for fast games.
</details>

## Updates and removal

The app looks here for a new version when it starts and every few hours, or when you click **About → Check for updates**. Green means you have the newest version, blue means there is a new one. It never installs one without your click, and your settings stay.

To remove it, open **Windows Settings → Apps → Installed apps**.

## License

Free software under the [GNU GPL 3](LICENSE), with no warranty. The complete source code comes with the app: after installing, it is `source.zip` in the app's folder, inside `%LOCALAPPDATA%\Programs`.

Based on [RustPlay](https://github.com/alvarilloo/rustplay) and other open source projects. See [NOTICE](NOTICE).

An independent project, not made or approved by Apple or any TV maker. iPhone, iPad and Mac are trademarks of Apple Inc.
