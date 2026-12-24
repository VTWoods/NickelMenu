<h1 align="center">NickelMenu</h1>

The easiest way to launch custom scripts, change hidden settings, and run actions on Kobo eReaders.

See the [website](https://pgaskin.net/NickelMenu) and [thread on MobileRead](https://mobileread.com/forums/showthread.php?t=329525) for screenshots and more details.

Each release has one package per firmware line. They are not interchangeable:

| Firmware | Package |
|---|---|
| 4.x | `KoboRoot.tgz` |
| 5.x and 6.x | `Kobo.tgz` |

## Installation
You can download pre-built packages of the latest stable release from the [releases](https://github.com/pgaskin/NickelMenu/releases) page, or you can find bleeding-edge builds of each commit from [here](https://github.com/pgaskin/NickelMenu/actions).

After you download the package for your firmware, copy it into the `.kobo` folder of your eReader, then eject it.

After it installs, you will find a new menu item named `NickelMenu` with further instructions, and the reference documentation in `.adds/nm/doc` (also readable [here](./res/doc)).

To uninstall NickelMenu, just create a new file named `uninstall` in `.adds/nm/`, or trigger the failsafe mechanism by immediately powering off the Kobo after it starts booting.

Most errors, if any, will be displayed as a menu item in the main menu. If no new menu entries appear here after a reboot, try reinstalling NickelMenu. If that still doesn't work, connect over telnet or SSH and check syslog.

## Compiling

Both packages are built from the same source. Run `make clean` when switching between them.

For firmware 5.x and 6.x (Qt 6), NickelMenu is compiled with [`kobuild:nickel-qt6`](https://github.com/nicoverbruggen/kobuild). To compile `Kobo.tgz` with Docker/Podman:

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/work" -w /work \
  ghcr.io/nicoverbruggen/kobuild:nickel-qt6 \
  make NH_QT_MAJOR=6 VERSION="$(git describe --tags --always --dirty)" all strip kobo
```

For firmware 4.x (Qt 5), it is compiled with [NickelTC](https://github.com/pgaskin/NickelTC). To compile `KoboRoot.tgz`:

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/work" -w /work --entrypoint make \
  ghcr.io/pgaskin/nickeltc:1.0 \
  VERSION="$(git describe --tags --always --dirty)" all koboroot
```

<!-- TODO: a lot more stuff -->
