# fastfetch-configs

Personal Fastfetch layouts for CachyOS, Fedora, Debian, and OpenBSD. The Linux layouts use custom artwork beside the system information. The OpenBSD layout uses Fastfetch’s built-in Puffy logo.

Both configurations passed native testing on each operating system. Konsole was used for verification, with Debian and OpenBSD tested over SSH from Konsole.

## Previews

These captures show the original layouts on physical machines. The OpenBSD capture includes the optional OS Age row.

### CachyOS

![CachyOS Fastfetch preview](screenshots/cachyos.png)

### Fedora

![Fedora Fastfetch preview](screenshots/fedora.png)

### Debian

![Debian Fastfetch preview](screenshots/debian.png)

### OpenBSD

![OpenBSD Fastfetch preview with the Puffy logo](screenshots/openbsd.png)

## Which configuration should I use?

- **`config.jsonc`** shows your hostname and local IPv4 address with its interface name. CachyOS and Fedora also show the audio device and current media when Fastfetch can detect them.
- **`screenshot.jsonc`** omits the network section on all four systems. CachyOS keeps its audio and current media rows. Fedora omits the entire Network & Media section.

Both files show the detected hostname, hardware, software versions, and uptime. On Linux, both show OS age in days and the date Fastfetch reads from the root directory’s creation timestamp. That timestamp estimates the installation date and can be misleading or unavailable after restores or on filesystems without creation timestamps. Review the output and shell prompt before sharing a capture. See the [Fastfetch Disk module](https://github.com/fastfetch-cli/fastfetch/wiki/Modules-Disk).

### Optional OpenBSD OS Age

The OpenBSD configurations omit OS Age by default. The installer can create a new root filesystem, but the root inode’s birth time measures the inode’s age and may be unavailable. Reused or restored filesystems make it an unreliable record of the OS installation. See the [OpenBSD installer source](https://github.com/openbsd/src/blob/master/distrib/miniroot/install.sub) and [OpenBSD stat(1)](https://man.openbsd.org/stat.1).

The optional calculation below was verified natively on OpenBSD. If you know the original installation date, insert this module after the Kernel module in either local OpenBSD configuration. Replace `YYYY-MM-DD` with your date. The row calculates elapsed whole days from midnight UTC each time Fastfetch runs. The `-j` flag parses the date without setting the clock. See [OpenBSD date(1)](https://man.openbsd.org/date).

```jsonc
{
  "type": "command",
  "key": "├ 󰃭 OS Age  ",
  "shell": "/bin/sh",
  "text": "installed=YYYY-MM-DD\nstart=$(/bin/date -u -j -f '%Y-%m-%d %H:%M:%S' \"$installed 00:00:00\" +%s) || exit 1\n[ \"$(/bin/date -u -r \"$start\" +%F)\" = \"$installed\" ] || exit 1\nnow=$(/bin/date -u +%s) || exit 1\n[ \"$now\" -ge \"$start\" ] || exit 1\nprintf '%s days (%s)\\n' \"$(( (now - start) / 86400 ))\" \"$installed\""
},
```

## Requirements

| Operating system | Fastfetch and image support |
| --- | --- |
| CachyOS | `sudo pacman -S fastfetch`. The Arch package lists `imagemagick` as an optional dependency for Kitty graphics. |
| Fedora | `sudo dnf install fastfetch`. Use a build with ImageMagick support and the matching runtime library for artwork. |
| Debian | `sudo apt install fastfetch` on Debian 13 or newer. If your package is too old or lacks image support, check the upstream releases for a compatible build. |
| OpenBSD | `doas pkg_add fastfetch` where the matching package is available. Upstream documents the package for snapshots. The built-in logo needs no image library. |

See the [upstream installation instructions](https://github.com/fastfetch-cli/fastfetch#installation), [Arch package dependencies](https://archlinux.org/packages/extra/x86_64/fastfetch/), and [Fastfetch releases](https://github.com/fastfetch-cli/fastfetch/releases).

Use a UTF-8 terminal with a monospace Nerd Font or a compatible glyph fallback for the icons and box drawing. The Linux artwork needs a terminal with Kitty graphics support, such as the Konsole version used for verification, and a Fastfetch build that lists `imagemagick6` or `imagemagick7` in `fastfetch --list-features`. The matching library must also be available at runtime. Terminal palette, font size, and window width affect the result. See [Fastfetch logo options](https://github.com/fastfetch-cli/fastfetch/wiki/Logo-options#kitty) and [Nerd Fonts](https://www.nerdfonts.com/).

## Install and run

From the repository root, try either file without installing it. Replace `cachyos` with your OS directory. Add `--logo-type builtin --logo ""` to use the detected distribution logo while trying a Linux layout without artwork.

```sh
fastfetch -c ./cachyos/config.jsonc
fastfetch -c ./cachyos/screenshot.jsonc
```

To keep the files in the usual configuration directory, run the following in a terminal. Back up any config you intend to replace. Each `cp -i` prompts before replacing an existing file.

```sh
mkdir -p "$HOME/.config/fastfetch"
cp -i ./cachyos/config.jsonc "$HOME/.config/fastfetch/config.jsonc"
cp -i ./cachyos/screenshot.jsonc "$HOME/.config/fastfetch/screenshot.jsonc"
```

```sh
fastfetch -c "$HOME/.config/fastfetch/config.jsonc"
fastfetch -c "$HOME/.config/fastfetch/screenshot.jsonc"
```

Fastfetch also discovers `config.jsonc` on its default config search path when run without arguments. If you use a custom configuration directory, check `fastfetch --list-config-paths`. See the [configuration guide](https://github.com/fastfetch-cli/fastfetch/wiki/Configuration).

## Use your own artwork

The CachyOS, Fedora, and Debian configurations all look for `~/.config/fastfetch/images/artwork.png`. Create the `images` directory and save your own PNG at that path. Fastfetch expands `~` to the home directory of the account running it, including on a remote host over SSH. To use a JPEG, save it as `~/.config/fastfetch/images/artwork.jpg` and set `logo.source` to that path in each configuration you use. OpenBSD uses the built-in Puffy logo and needs no image file.

Adjust `logo.width` in terminal columns if the artwork is too large or too small. The supplied configs let Fastfetch calculate the height from the image’s aspect ratio. Set `logo.height` in terminal rows if you need a fixed size, and adjust `logo.padding` to change the spacing. See [Fastfetch logo options](https://github.com/fastfetch-cli/fastfetch/wiki/Logo-options).

## SSH and headless sessions

Over SSH, Fastfetch reports information from the remote host. Artwork and image libraries must be available there, while the local terminal and any multiplexer must support the graphics sequences. Desktop, display, audio, and media data may be unavailable without a graphical user session. If an image fails over SSH or in a text-only terminal, use `--logo-type none` or `--logo-type builtin --logo ""` for the detected distribution logo.

## Artwork and licensing

The OpenBSD preview shows the Puffy ASCII logo built into Fastfetch. The individual artists and sources for the artwork visible in the CachyOS, Fedora, and Debian previews have not been verified. No standalone artwork files are included. Confirm attribution and redistribution permission for artwork shown in the previews before publishing them. See [OpenBSD artwork](https://www.openbsd.org/artwork.html).

The original configuration files and documentation are available under the MIT License. The screenshots, third-party artwork, and logos are outside its scope. See [LICENSE](LICENSE).
