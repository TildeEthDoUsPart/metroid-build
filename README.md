# metroid-susfs

KernelSU + SUSFS built-in kernel for Nothing Phone (3) "Metroid", built on free GitHub runners.

The stock Metroid kernel is an unmodified Google GKI build (`android15-6.6`). This rebuilds
`kernel/common` at the **exact stock commit** with KernelSU (tiann) + susfs4ksu, keeping the KMI so the
stock vendor_dlkm modules still load. Release string, timestamp, user and host match stock.

Defaults = `Metroid_C5.0-260819-1642` → `6.6.127-android15-8-gf0987337fa35-ab15756704-4k`.
Check yours first: `adb shell uname -r`. Different firmware → set `common_commit` + `build_number`
from its banner.

## Use

1. Push to a **public** repo (free standard runners), Actions → *Metroid GKI + KernelSU + SUSFS* → Run.
2. Download the artifact: `Image`, `kernel.config`, optionally `boot-ksu-susfs.img`.
3. No `boot_url`? Repack locally: `magiskboot unpack boot.img && cp Image kernel && magiskboot repack boot.img`
4. **`fastboot boot new-boot.img` first** (one-shot). Check wifi, `su`, the KernelSU manager, then
   `ksu_susfs show version`. Only after that: `fastboot flash boot_<slot> …`.
5. `init_boot` stays stock (no LKM patch).
