# Manual driver installation

Instructions for installing the `drivers/` tree without `cctl` and without
`drivers/driverinstall.sh`. Two methods are covered:

- **DKMS** — registers the modules so they rebuild automatically after kernel
  updates.
- **In-place compile** — builds and installs once into the running kernel; no
  automatic rebuild.

Both install the same three modules: `clevo_acpi`, `tuxedo_keyboard`, and
`tuxedo_io`.

## Requirements

- Root privileges (`sudo`).
- Kernel headers matching the running kernel:
  `/lib/modules/$(uname -r)/build` must exist and be complete.
- Build tools: `make`, a C compiler (`gcc` or `clang`), and the kernel's build
  dependencies.
- For the DKMS method only: the `dkms` package.

Check the basics first:

```bash
uname -r
test -d "/lib/modules/$(uname -r)/build" && echo "headers OK"
command -v make gcc dkms
```

If headers are missing, install the package for your distribution, for example:

| Distribution | Headers package |
|---|---|
| Arch / CachyOS | `linux-headers` (or the headers package matching your kernel) |
| Debian / Ubuntu | `linux-headers-$(uname -r)` |
| Fedora / RHEL | `kernel-devel` |
| openSUSE | `kernel-devel` |
| Void | `linux-headers` |

Do not build against headers for a different kernel version. If you recently
updated the kernel but have not rebooted, reboot first, or install the headers
for the kernel that `uname -r` reports.

## Method A: DKMS

Copy the driver tree into `/usr/src`, register it, build, and install:

```bash
sudo install -d /usr/src/tuxedo-drivers-1.0
sudo cp -a drivers/. /usr/src/tuxedo-drivers-1.0/
cd /usr/src/tuxedo-drivers-1.0

sudo dkms add tuxedo-drivers/1.0
sudo dkms build tuxedo-drivers/1.0
sudo dkms install --force tuxedo-drivers/1.0
```

Write the module option used by this chassis (required for the RGB keyboard
backlight):

```bash
echo 'options tuxedo_keyboard force_backlight_type=6' \
  | sudo tee /etc/modprobe.d/tuxedo_keyboard.conf
```

Update module dependencies and load the modules:

```bash
sudo depmod -a
sudo modprobe tuxedo_keyboard
sudo modprobe clevo_acpi
sudo modprobe tuxedo_io
```

Verify:

```bash
lsmod | grep -E '^(clevo_acpi|tuxedo_keyboard|tuxedo_io)\b'
ls -l /dev/tuxedo_io
ls /sys/class/leds/rgb:kbd_backlight/
```

### Rebuild after a kernel update

DKMS normally rebuilds registered modules automatically. To do it manually:

```bash
sudo dkms autoinstall
sudo dkms status
```

### Uninstall (DKMS)

Stop anything using the drivers first:

```bash
cctl fancurve stop
cctl kbe stop
```

Then unload and remove:

```bash
sudo modprobe -r clevo_acpi
sudo modprobe -r tuxedo_io
sudo modprobe -r tuxedo_keyboard

sudo dkms remove tuxedo-drivers/1.0 --all
sudo rm -f /etc/modprobe.d/tuxedo_keyboard.conf
sudo rm -rf /usr/src/tuxedo-drivers-1.0
sudo depmod -a
```

## Method B: In-place compile

This builds against the currently running kernel and installs the modules
directly. They are **not** rebuilt automatically after a kernel update.

```bash
cd drivers
make
sudo make modules_install
sudo depmod -a
```

Load them in the same order as the installer:

```bash
sudo modprobe tuxedo_keyboard
sudo modprobe clevo_acpi
sudo modprobe tuxedo_io
```

Verify:

```bash
lsmod | grep -E '^(clevo_acpi|tuxedo_keyboard|tuxedo_io)\b'
ls -l /dev/tuxedo_io
```

`make` builds:

- `src/clevo_acpi.ko`
- `src/tuxedo_keyboard.ko`
- `src/tuxedo_io/tuxedo_io.ko`

`sudo make modules_install` installs them under
`/lib/modules/$(uname -r)/extra/`.

> This tree has no `usr/` directory, so `make install` fails at its final
> `cp -r usr /` step even though the modules were already installed. Use
> `make modules_install` instead.

### Uninstall (in-place)

```bash
cctl fancurve stop
cctl kbe stop

sudo modprobe -r clevo_acpi
sudo modprobe -r tuxedo_io
sudo modprobe -r tuxedo_keyboard

sudo find "/lib/modules/$(uname -r)" \( \
    -name 'clevo_acpi.ko*' -o \
    -name 'tuxedo_keyboard.ko*' -o \
    -name 'tuxedo_io.ko*' \
  \) -delete
sudo depmod -a
```

To remove the build output from the source tree:

```bash
make clean
```

## Module options and load order

`/etc/modprobe.d/tuxedo_keyboard.conf`:

```conf
options tuxedo_keyboard force_backlight_type=6
```

`force_backlight_type` values: `1` fixed, `2` 3-zone RGB, `6` 1-zone RGB,
`243` per-key RGB. This laptop uses `6`.

Load order used by the installer:

1. `tuxedo_keyboard`
2. `clevo_acpi`
3. `tuxedo_io`

Unload in the reverse dependency order shown above. `modprobe -r` also accepts
several names at once, but unload one at a time if a module is still in use.

## Secure Boot

When Secure Boot is enabled, the kernel only loads signed modules.

- DKMS signs modules automatically using the DKMS MOK key
  (`/var/lib/dkms/mok.key` / `/var/lib/dkms/mok.pub`). The key must be enrolled
  with `mokutil --import /var/lib/dkms/mok.pub` and confirmed in the MOK
  manager at reboot.
- Modules built in place are unsigned and will be rejected with
  `Key was rejected by service` unless you sign them manually or disable Secure
  Boot.
- Check the current state with `mokutil --sb-state`.

## Troubleshooting

**`include/generated/autoconf.h` missing**
Install complete, version-matched kernel headers. Some trimmed header packages
omit generated files; `drivers/driverinstall.sh` can seed them from `.config`,
but installing proper headers is the reliable fix.

**Headers belong to a different kernel**
`/lib/modules/$(uname -r)/build/include/config/kernel.release` must equal
`uname -r`. Reboot into the kernel that has headers, or install headers for the
running kernel.

**`Unknown symbol` or `Invalid module format`**
The module was built for a different kernel. Rebuild with `make` (or
`sudo dkms autoinstall`) against the running kernel.

**`Module is in use` while unloading**
Stop cctl workers first (`cctl fancurve stop`, `cctl kbe stop`), then unload
again.

**Keyboard backlight missing**
Confirm the modprobe option is present, reload `tuxedo_keyboard`, and check
`/sys/class/leds/rgb:kbd_backlight/`.

## Verify the stack

```bash
cctl status
```

or, without cctl:

```bash
drivers/driverinstall.sh --status
```
