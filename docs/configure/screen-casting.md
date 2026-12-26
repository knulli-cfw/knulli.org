# :material-cast: Screen Casting

With [RG35XX Cast](https://github.com/DeeAjith/rg35xx-cast) you can play on your handheld and watch the game on a TV or computer, with sound. The picture goes directly from the handheld to the other screen through your own Wi-Fi. You do not need an account, and casting works without an internet connection.

!!! info "Community project"

    RG35XX Cast is not part of KNULLI and does not come pre-installed. It is an open-source tool (MIT license) made by a KNULLI user. Please report problems [on its own GitHub page](https://github.com/DeeAjith/rg35xx-cast/issues).

## Requirements

* **Handheld:** RG35XX Pro with KNULLI Scarab. This is the only model it has been tested on. Other H700 devices with a 640x480 screen might work as well.
* **Screen:** An Android TV or TV box (Android 8 or later), a Mac (macOS 13 or later), a Windows 10/11 PC, or a Linux PC.
* Both need to be connected to the **same network**. See [Networking](./networking.md) to connect your handheld.

!!! warning "Only use it in networks you trust"

    There is no password and no encryption. While sharing is turned on, everyone in your network who has the app can see your screen. They cannot control your handheld. Sharing is turned off by default and after every restart.

## Install

### On the handheld

* Connect to your handheld via [SSH](./ssh.md).
* Run the following command:
  ```
  curl -fsSL https://github.com/DeeAjith/rg35xx-cast/releases/latest/download/rg35xx-cast-console.tar.gz | tar xz -C /tmp && sh /tmp/rg35xx-cast-console/install.sh
  ```

This adds a user service called `rgcast` and an entry called *TV Share* to your *Ports*. To update, run the same command again.

### On the TV or computer

Download the app for your screen from the [latest release](https://github.com/DeeAjith/rg35xx-cast/releases/latest):

| Screen | File |
| --- | --- |
| Android TV | `rg35xx-cast-androidtv.apk` |
| Mac | `rg35xx-cast-mac.dmg` |
| Windows | `rg35xx-cast-windows.exe` |
| Linux | `rg35xx-cast-linux-x86_64.tar.gz` or `rg35xx-cast-linux-aarch64.tar.gz` |

!!! note "Warning on the first start"

    The apps are not signed with a paid certificate, so your computer will warn you when you open them for the first time. On a Mac, go to *System Settings*, *Privacy & Security* and choose *Open Anyway*. On Windows, choose *More info* and *Run anyway*.

## Start casting

* On the handheld, hold ++"Menu"++ for one second and let go. This works in the menu and inside games.
* Choose *Turn on TV Share*. Alternatively, launch *TV Share* from your *Ports*.
* Open RG35XX Cast on your TV or computer. It will find your handheld on its own.

While you are casting, hold ++"Menu"++ for one second again to turn off the handheld's display, to choose where the sound is played, or to stop sharing. The game does not pause while this menu is open.

On a computer, press ++s++ for settings like picture quality, resolution and volume, ++f++ for full screen, ++m++ to mute and ++esc++ to quit. On a TV, press *OK* on the remote to open the settings.

## Troubleshooting

* **The app keeps searching:** Make sure that sharing is turned on and that both devices are in the same network. Guest networks and virtual machines often block the search. On a computer, you can start the app with the IP address of your handheld instead, e.g. `rg35xx-cast-windows.exe 192.168.1.20`. You will find the address in the *Network settings*.
* **The picture stutters:** Move closer to your router, or choose a lower quality or 30 frames per second in the settings of the app.
* **The handheld's display stays dark:** Close the app on your TV or computer. The display will come back after about 10 seconds.

## Uninstall

Connect via [SSH](./ssh.md) and run:

```
sh /userdata/system/services/rgcast stop
knulli-services disable rgcast
rm -r /userdata/system/rgcast /userdata/system/services/rgcast "/userdata/roms/ports/TV Share.sh"
```
