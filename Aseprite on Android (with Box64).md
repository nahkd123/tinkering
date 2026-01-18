![](./content/aseprite-trial-on-android-box64-1.png)

# What?

Run [Aseprite][aseprite] x86-64 locally on your favorite Android ARM64 device with [Box64][box64].

Unlike other options, this method allows you to download Aseprite and run it locally on your Android device, without using remote display or anything like that. Though if possible, you should get your hand on Aseprite source code and compile it yourself for better performance and stability (and I know you really need that stability, because you don't want to waste 8 hours of work when Aseprite decided to crash the moment you click "Save").

> [!Warning]
> You should NOT do any important or professional works when using Aseprite with Box64 on Android without proper testing first. You may lose your progress due to unexpected app crash! Make sure to read [Troubleshooting](#troubleshooting) section in case your app crashed.

# Why?

- Some people want to use Aseprite to draw pixel art on the go (there's also [LibreSprite][libresprite] fork if you like to use the Android app).

# How?

## App installation

Download Termux from https://github.com/termux/termux-app and Termux X11 from https://github.com/termux/termux-x11.

- Termux app provides terminal emulator and Linux environment in order to run some Linux programs. Please note that not all Linux programs can run under Termux.
- Termux X11 will be used for displaying and interacting with the GUI of Aseprite (and other desktop apps, if any). There is no Wayland version as far as I know.

> [!Warning] About Google Play/F-Droid
> Termux on Google Play is actually different comparing to the one F-Droid and GitHub and not recommended for this setup guide (mostly because of limited permissions due to Play Store requirement), while F-Droid is also a bit outdated, but it may be used in case GitHub version cannot be installed, though some stuffs on F-Droid version might be a bit different. This guide is based on GitHub version.

> [!Note] "Unsafe app blocked" popup
> Google Play Protect blocks all apps that are targeting older version of Android. Since Termux on F-Droid/GitHub targets older version of Android in order to deal with limited permissions when targeting newer version, this popup will shows up. This also applies to any old apps that are targeting older version of Android, not just Termux.

> [!Info] Linux containers on Android 16
> Android 16 introduces Linux containers under Developer Settings menu. You may use it instead of setting up Termux, since a dedicated Linux containers support is always better than relying on user-space chroot environment like `proot`.

## Setting up Termux and display server

Upon starting Termux for the first time, you will need to update the packages in Linux environment to latest version. This step is recommended, but not necessary required. Run the `pkg update` command to fetch package versions first, then `pkg upgrade` to update everything:

```console
~ $ pkg update && pkg upgrade
```

> [!Note] About "File on system created by you" prompt
> If you get this prompt while running `pkg upgrade` command but you don't know what you should do, you most likely want to select `Y` option, especially if this is your first time setting up Termux.

> [!Tip]
> Hardware keyboard is highly recommended. In case you didn't have a hardware keyboard (or you can't connect it to your device), you can install SSH daemon in your Termux environment with the following command: `pkg install openssh`. After that, you can run `sshd` on your device, run `passwd` to set SSH password and then SSH to your device from your computer with `ssh -p 8022 <Local IP address of your device>`.

To use Termux X11 app, you will also need to install `x11-repo` and `termux-x11-nightly` inside Termux environment:

```console
~ $ pkg install x11-repo
~ $ pkg update
~ $ pkg install termux-x11-nightly
```

Now if you run `termux-x11` command in the terminal and open Termux X11 app, if you see a black screen instead of "Not connected" message, that means you've successfully configured display server for desktop environment. To stop display server, type `Ctrl + C` inside terminal emulator (the same terminal that is still running `termux-x11`).

To configure stylus support for Termux X11 app, open "Preferences", "Pointer" and then "Touchscreen input mode", then select "Direct touch". This will enable stylus hover and pressure sensitivity for apps running in Termux. To configure virtual screen resolution, open "Preferences", "Output", change "Display resolution mode" to "exact" or "custom" and change "Display resolution". Make sure to explore other options when lurking in "Preferences" menu.

While `termux-x11` is running, you can swipe from the left side inside terminal emulator to open a new terminal so that you can run commands while display server is running. Alternatively, you can append `&` in the command to put `termux-x11` to background:

```console
~ $ termux-x11 &
```

## Enable storage access (to copy from device storage)

To setup storage access, run `termux-setup-storage`. This will allows Termux and Ubuntu to access the device storage through `~/storage` and `/storage`, respectively:

```console
~ $ termux-setup-storage
```

You will need to setup storage in order to copy files from Downloads folder, which in this case, is our Aseprite binaries.

## Setting up Ubuntu inside Termux

Most binaries are not directly compatible with Termux, which is why we need to install Ubuntu inside Termux. Begin by installing `proot-distro` package, then install Ubuntu with `proot-distro install ubuntu`:

```console
~ $ pkg install proot-distro
~ $ proot-distro install ubuntu
```

This process takes quite a lot of time. Once that is done, you can login into Ubuntu by using `proot-distro login ubuntu --shared-tmp`:

```console
~ $ proot-distro login ubuntu --shared-tmp
```

Note that `--shared-tmp` is required in order for apps running inside Ubuntu to interact with display server. Without it, you cannot run GUI apps.

Now that you are inside Ubuntu, it's time to update all packages inside Ubuntu to latest version with `apt update` and `apt upgrade` (again, not required but highly recommended):

```console
root@localhost:~# apt update && apt upgrade
```

### Optional: Window manager

If you are planning to run other Linux desktop apps, you might want to use a window manager. `fluxbox` is quite simple to use and it can be installed with `apt install fluxbox`.

```console
root@localhost:~# apt install fluxbox
root@localhost:~# DISPLAY=:0 fluxbox &
```

> [!Question] What is `DISPLAY:0`?
> This is environment variable to set the display server so that GUI apps can interact with display server. Since our `termux-x11` is hosting display server at `:0`, you need to set `DISPLAY=:0` environment variable as well. If you don't want to type out `DISPLAY=:0` prefix every time you want to run GUI apps, consider adding `export DISPLAY=:0` to `~/.profile`.

Of course this is entirely optional. If you only need to use Aseprite then you can skip this step and the app will enter full screen.

## Setting up Box64 and run Aseprite

[Box64][box64] is an application for running x86-64 Linux apps on ARM64 devices. Unlike full system emulation, Box64 can perform translations to native library calls to improve performance. To install Box64 inside Ubuntu, simply install `box64` package (obviously):

```console
root@localhost:~# apt install box64
```

We also need `7zip` in order to unpack `.deb` and `.tar` packages:

```console
root@localhost:~# apt install 7zip
```

This guide will use the trial version of Aseprite, though it may apply to full version as well. Download `.deb` file from [Aseprite][aseprite], copy it to Ubuntu with `cp` command and unpack it with `7z x <file name of Aseprite>`:

> [!Warning]
> This section heavily relies on your knowledge of basic Unix commands like `ls`, `cp` and `cd`, but if you are coming from Windows terminal then `ls` is basically `dir` and `cp` is `copy`.

```console
oot@localhost:~# mkdir aseprite  
root@localhost:~# cp /storage/self/primary/Download/Aseprite_1.3.16.1-trial-1_amd64.deb ./aseprite/  
root@localhost:~# cd aseprite/  
root@localhost:~/aseprite#
```

Unpack Aseprite binaries with `7zip`:

```console
root@localhost:~/aseprite# 7z x Aseprite_1.3.16.1-trial-1_amd64.deb
root@localhost:~/aseprite# 7z x data.tar
```

Install required libraries for Aseprite: `libgl1` and `libxcursor1`

```console
root@localhost:~/aseprite# apt install libgl1 libxcursor1
```

And finally, run Aseprite:

```console
root@localhost:~/aseprite# DISPLAY=:0 box64 ./usr/bin/aseprite
```

![](aseprite-trial-on-android-box64-2.png)

If you switch back to Termux X11 app, you will see a nice and familiar looking Aseprite UI. I guess it wasn't too hard after all...

# Alternatives

- [LibreSprite][libresprite]: A fork of Aseprite that you used to know and love, though it might be different in some areas.
- Krita + Pixel brushes: Well it's... fine but not really designed for pixel art.
- Clip Studio Paint: Same thing as Krita I guess.

# Troubleshooting

## WHERE ARE MY FILES???????

Your files are stored inside proot environment (in this case, they are stored in Ubuntu). If you are inside Ubuntu (you will know this if your prompt starts with `root@localhost:`), you can copy your files to device storage by using `cp <path inside Ubuntu> /storage/self/primary/<path inside device storage>`. For example, to copy a text file from Ubuntu to device storage:

```console
root@localhost:~# cp ./my-secret.txt /storage/self/primary/my-secret.txt
```

## Aseprite keep closing itself (Android 12+)

If you are using Android 12 or higher and Aseprite keep closing itself after a while (typically about 5 to 10 minutes), it's likely that Android [Phantom Process killing][phantom-process] kicks in to terminate all of your desktop apps running under Termux. The fix is rather temporary and you have to fix this on every device reboots.

- If you are on Android 14 or higher, Find "Disable child process restrictions" inside Developer Settings.
- If you are on Android 12L and 13, open ADB shell and run `settings put global settings_enable_monitor_phantom_procs false`. You can use ADB shell by plugging your phone to computer and use `adb shell`, or use Shizuku. If you rooted your device, you can switch to root user and run the command directly.

[aseprite]: https://github.com/aseprite/aseprite
[box64]: https://github.com/ptitSeb/box64
[libresprite]: https://github.com/LibreSprite/LibreSprite
[phantom-process]: https://github.com/termux/termux-app/issues/2366#issuecomment-1237468220