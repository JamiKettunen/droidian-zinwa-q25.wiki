# droidian-zinwa-q25 wiki
Welcome to the Droidian on Zinwa Q25 wiki!


## Known functionality issues
1. Cellular modem
- `pulseaudio` crashes upon answering so no call audio, will need `audio_policy_configuration.xml` tweaking..
  - once call audio works VoLTE support can start being tested with https://forum.droidian.org/t/volte-and-5g-testing etc
- declining call puts caller in voice-mail which may result in always receiving SMS afterward about "missed call" etc
- signal strength reported as weaker than it is in reality (often 0 bars even)
2. MMS - despite configuring MMSC/APN details (https://apn.how) in Chatty's preferences I've not had this work so far, perhaps a `mmsd-tng` or more likely `ofono2mm` problem
3. Battery life
- needs work especially with cellular/WLAN enabled during screen off
- `mobile-power-saver.service` user-side service masked for now due to it "randomly" freezing userspace processes without device being suspended
4. Display backlight control - unknown, my test unit has `ocp2131` IC instead of the final `rt4831a` one
5. Non-QWERTY/English layouts (e.g. QWERTZ/AZERTY/Arabic) - untested so far, may need tweaks of `/etc/keyd/q25-qwerty-en.conf` ideally possible within the one file
6. Keyboard - sym+e/r/z/x/m/0 hold combos eaten up by modified kernel https://github.com/wallComputer/bbqX0kbd_driver / https://github.com/solderparty/i2c_puppet fw
7. Headphones - 3.5mm needs to be replugged if booted with them already in, otherwise no audio output despite `wired headset` being active or switching to `speaker` etc and back in sw
8. Microphone - always routed from plugged in 3.5mm even if not physically present (3-pole, not 4), artifact of kernel headphone audio auto-switch workaround
9. Hotspot - doesn't work from toggle, generally adapter should be switched to AP mode at least with `echo A > /dev/wmtWifi`
10. USB MTP - need https://github.com/viveris/uMTP-Responder integration newer commits of which require `CONFIG_POSIX_MQUEUE=y` kernel we can't easily support, for now use [setup SSH](#ssh-access) and use SFTP
11. Camera - may not launch at times while Waydroid session is running
12. Boot speed - Phosh at least can sometimes take even over a minute to show up including taking multiple tries of restarting `phosh.service`

### Program specific
1. Phosh system shell: appears to crash "randomly" semi-often when interacting with the touchscreen(?) sometimes even soon after entering PIN
2. Firefox: WebGL among other rendering is entirely dealt with in software for now until figured out sanbox/seccomp permitting libhybris to load libGLESv2.so etc

### SD-card boot specific(?)
1. `vendor.hwcomposer-2-3` - Android service may "fail to get drm master" / try restarting `android.hardware.graphics.composer@2.1::IComposer/default` every second indefinitely on rare boots requiring full reboot


## Flashing
Uncompressed `droidian-lvm-q25-*.img` is 5 GiB so you'll need a partition of at least that size if opting to boot from a microSD etc. Whichever method is picked the initial boot will after Droidian boot logo is shown disable the display & keyboard backlights for a while (maybe up to 30 seconds).


### Entering bootloader/fastboot mode
To enter the main bootloader/fastboot mode mentioned later on here you'll either:
1. Hold `Power` + `Volume Up` when powering on Q25 and select `Fastboot    Mode` as per the instructions on screen
2. From Android with ADB Debugging enabled: `adb reboot bootloader`
3. From Droidian: `sudo sh -c 'sync && reboot -f bootloader'` (also works: `sudo sh -c 'echo bootloader > /run/systemd/reboot-param && systemctl reboot'`)

Similar deal also for `recovery` mode replacing `bootloader` with it in the above steps.


### Preparations
1. [Unlocked bootloader](https://docmost.amxd.de/share/ur69ol18xd/p/unlock-bootloader-32RcCo0gfC)
2. Stay in or enter bootloader mode again
3. Download [latest ready-to-flash release artifacts](https://github.com/JamiKettunen/droidian-zinwa-q25/releases/latest) (or create your own with [`mkrootfs.sh`](https://github.com/JamiKettunen/droidian-zinwa-q25/blob/master/mkrootfs.sh) & [kernel build steps](#kernel-source-and-building-bootimg))


### Single-boot
The simplest case is to boot Droidian only and use the whole 228 GiB `userdata` partition for the LVM image. First **uncompress** the downloaded `droidian-lvm-q25-*.img.xz` artifact and then:
```sh
fastboot flash boot droidian-boot-*.img
fastboot flash userdata droidian-lvm-q25-*.img
fastboot reboot
```
after which Droidian would already be installed and ready for [post-install steps](#some-post-install-stuff) etc.

#### Booting from microSD
Instead of flashing `userdata` of internal storage booting from a flashed SD card partition is also possible if preferred, flashing it on a Linux host PC could look like:
```sh
sudo dd if=droidian-lvm-q25-*.img of=/dev/sdXY bs=4M conv=fsync status=progress
```
where `sdXY` should be replaced with a (newly created) partition dedicated for Droidian, it may also be of form `mmcblkXpY` especially with built-in card readers. With the flashed card installed in the device you may similarly skip forward to the [post-install steps](#some-post-install-stuff).


### Dual-boot
This is where things can get interesting; not only can you boot Droidian from microSD and keep Android using `userdata` etc as normal but you could also even repartition the Q25's UFS internal storage and "donate" some `userdata` space for a new `linux` partition :)

#### Firmware preparation/upgrade
We'll flash both slots (A for Android, B for Droidian) with ideally an up-to-date stock firmware `OS` (not `OTA`) archive [as linked in step 1 of the OTA Updates guide](https://docmost.amxd.de/share/ur69ol18xd/p/ota-updates-TiWU5tnb2n) to ensure no boot failures due to slot B being in an unknown state etc. With a terminal open in e.g. extracted `OS-new-camera-0120-Q25-GMS.zip` dir and Q25 in [bootloader mode](#entering-bootloaderfastboot-mode) (you can skip the next codeblock only if `fastboot getvar current-slot` is already `a` and you've confirmed the previously booted Android build to be identical in version):
```sh
fastboot flash preloader_a preloader_q20_v1*_factory.bin
fastboot flash vbmeta_a vbmeta.img
fastboot flash vbmeta_system_a vbmeta_system.img
fastboot flash vbmeta_vendor_a vbmeta_vendor.img
fastboot flash md1img_a md1img.img
fastboot flash spmfw_a spmfw.img
fastboot flash pi_img_a pi_img.img
fastboot flash dpm_a dpm.img
fastboot flash scp_a scp.img
fastboot flash sspm_a sspm.img
fastboot flash mcupm_a mcupm.img
fastboot flash gz_a gz.img
fastboot flash lk_a lk.img
fastboot flash boot_a boot.img
fastboot flash vendor_boot_a vendor_boot.img
fastboot flash dtbo_a dtbo.img
fastboot flash tee_a tee.img
fastboot flash logo logo.bin
fastboot flash super super.img
```
Regardless if the above was skipped you must setup the firmware for Droidian's slot B (excluding shared `logo` & `super` partitions and `boot_b`):
```sh
fastboot flash preloader_b preloader_q20_v1*_factory.bin
fastboot flash vbmeta_b vbmeta.img
fastboot flash vbmeta_system_b vbmeta_system.img
fastboot flash vbmeta_vendor_b vbmeta_vendor.img
fastboot flash md1img_b md1img.img
fastboot flash spmfw_b spmfw.img
fastboot flash pi_img_b pi_img.img
fastboot flash dpm_b dpm.img
fastboot flash scp_b scp.img
fastboot flash sspm_b sspm.img
fastboot flash mcupm_b mcupm.img
fastboot flash gz_b gz.img
fastboot flash lk_b lk.img
fastboot flash vendor_boot_b vendor_boot.img
fastboot flash dtbo_b dtbo.img
fastboot flash tee_b tee.img
```
With the base firmware ready we can make the device use slot B (in case it wasn't already) and flash the Droidian `boot.img`:
```sh
fastboot set_active b flash boot_b droidian-boot-*.img
```

As important caveats with a dual-boot setup: **DO NOT** use local OTA feature inside Android (or `adb sideload` in recovery) to update as this will overwrite the inactive (Droidian) B slot's `boot` partition replacing it with the new Android one instead.

Best to initiate future Android side updates from a PC [by e.g. repeating the above again](#firmware-preparationupgrade). Afterwards in case of custom GSI ROMs etc enter FastbootD of recovery for flashing `system_a` as per usual. While technically when **not** using [repartitioned `userdata`](#repartition-userdata) you could instead of `fastboot` opt for doing Zinwa stock firmware updates via SP Flash Tool **with unticked `userdata` to avoid data loss** to slot A this leaves out slot B resulting in mixed version `vendor_boot` / `vendor_dlkm` etc potentially causing boot issues for Droidian.

For switching between the operating systems on (rooted) Android side you may use https://github.com/capntrips/BootControl/releases/download/v1.0.0-alpha03/BootControl-v1.0.0-alpha03.apk and on Droidian e.g. `sudo android_bootctl set-active-boot-slot A && sudo reboot`. Alternatively via a PC `fastboot --set-active=other reboot` can also switch the OS slot.

This could now be combined with [setting up a microSD](#booting-from-microsd) to keep Android with full 228 GiB `userdata` (which should even be untouched so far) while having Droidian fully installed on the card (minus `boot.img` on internal storage slot B). With it inserted `fastboot reboot` should boot into Droidian and you can skip forward to the [post-install steps](#some-post-install-stuff).

#### Repartition userdata
Keep in mind this is always going to be a **potentially dangerous operation** so proceed at your own risk and with great caution. This will also erase your current `userdata` so backup if you have anything important setup. For internal storage dual-boot the following pre-altered partition table options are available for simple download and ready to use:
1. [`gpt_170G-userdata-56G-linux.bin`](https://github.com/JamiKettunen/droidian-zinwa-q25/raw/refs/heads/master/gpt/gpt_170G-userdata-56G-linux.bin): 75% (~170 GiB) `userdata` for Android, 25% (~56 GiB) `linux` for Droidian
2. [`gpt_114G-userdata-114G-linux.bin`](https://github.com/JamiKettunen/droidian-zinwa-q25/raw/refs/heads/master/gpt/gpt_114G-userdata-114G-linux.bin): 50% (~114 GiB) `userdata` for Android, 50% (~114 GiB) `linux` for Droidian
3. [`gpt_56G-userdata-170G-linux.bin`](https://github.com/JamiKettunen/droidian-zinwa-q25/raw/refs/heads/master/gpt/gpt_56G-userdata-170G-linux.bin): 25% (~56 GiB) `userdata` for Android, 75% (~170 GiB) `linux` for Droidian

Pick wisely since there's no simple way to resize/move both filesystems inside the partitions, changing things up will always require wiping the related partition(s) afterward. Once you've downloaded your chosen `gpt_*.bin` prepare by backing up anything from `userdata` if needed (it'll be wiped), then setup https://github.com/bkerler/mtkclient and backup your primary and secondary GUID Partition Tables just in case:
```sh
mkdir q25-original-gpt
mtk gpt q25-original-gpt
```
Next repartition by writing the new primary GPT, for example:
```sh
mtk wo 0x0 0x8000 gpt_170G-userdata-56G-linux.bin
```
If all goes well you can try rebooting the device with `mtk reset` or (more likely) when that gets stuck just by holding power buttton for 8 seconds. You should prepare to [enter bootloader mode](#entering-bootloaderfastboot-mode) one last time to finalize the flashing process after which you may finally check out some [post-install steps](#some-post-install-stuff):
```sh
fastboot erase userdata
fastboot flash linux droidian-lvm-q25-*.img
fastboot reboot
```

To revert back to the original partitioning state you'd just use your created backup `q25-original-gpt/gpt.bin` (or the in-repo [`gpt_untouched.bin`](https://github.com/JamiKettunen/droidian-zinwa-q25/raw/refs/heads/master/gpt/gpt_untouched.bin)) instead, or alternatively if you prefer and don't mind restoring fully back to a factory state including locked bootloader just use SP Flash Tool `Firmware Upgrade` mode with a stock ROM OS archive.


### Alternative way of flashing droidian-lvm.img
With the `boot` partition already taken care of and the [device booted to `recovery` mode](#entering-bootloaderfastboot-mode) Droidian can also be trivially (at least from a Linux host PC) flashed without decompression on the host side with SSH if desired. In recovery enter `q25-usbnet` on the Q25 keyboard and:
```sh
pv droidian-lvm.img.xz | ssh root@192.168.2.15 'xzcat | dd of=/dev/target bs=4M conv=fsync'
```
where `target` **must be replaced** with your desired partition for the Droidian install be it `mmcblk0p4` for the 4th SD card partition, `disk/by-partlabel/userdata` etc. Optionally replace `pv` with `cat` at cost of no progress monitoring. To internal storage writing should take under 3 minutes while an ok microSD could take 10 minutes.

`ssh root@192.168.2.15 'reboot -f'` should boot you to Droidian


## Some post-install stuff
You may want to at least change the default password/pin from `1234` with `sudo passwd droidian`

Enabling cellular data needs you to pick/setup an APN in Settings (https://apn.how may come in handy)

Mobile-friendly Linux apps of interest you may find on e.g. https://linuxphoneapps.org

Encryption of the Droidian installation is supported and can be enabled via Settings

For touchpad mouse mode you may prefer having window close buttons: `gsettings set org.gnome.desktop.wm.preferences button-layout 'appmenu:close'`


## Keyboard layout
Originally I based `/etc/keyd/q25-qwerty-en.conf` on https://www.elecrow.com/b9900-ble-usb-keyboard.html layouts (midway through the page in description) with some liberties taken such as:
- Made `Shift` (`alt`), & `RAlt` (`sym`) "latched" keys where holding works as normal, tapping once pairs it together with only the next pressed key and tapping twice toggles the modifier/layer until it's pressed once more.
- Toolbelt `Call end` & `Back` buttons double as alternative `Ctrl` & `Alt` keys respetively when held down
- `Sym`/Layer 2 touchpad press is right click
- `RShift`/Layer 3:
  - Main layer `Shift` -> `Tab`
  - WASD arrow keys -> `PgUp`/`PgDown` & `Home`/`End`
  - `Call answer` -> `SysRq`/`PrtSc`
  - `Call end` -> `Alt` + `F4` for quickly closing apps as `Ctrl` + `Q` not universally supported etc
  - `Q` -> `Esc`
  - `Y` -> `
  - `N` -> `[` & `M` -> `]`
- `Ctrl` + `Alt` + `Call end` stops/restarts your graphical session (tied to `android-service@hwcomposer.service`) and is planned to later toggle between it and [kmscon](https://github.com/kmscon/kmscon) providing a "TTY" experience once some additional bugs with it are fixed, or keeping them in mind test this early by follow the [steps from the README](https://github.com/JamiKettunen/droidian-zinwa-q25#special-features).

Note that holding Sym/layer 2 doesn't work for some keys (2/3/7/8/0/.) due to conflicting kernel driver/firmware actions such as 0 toggling keyboard backlight. In general `keyd.rvaiya monitor -t` should be useful when tweaking the layout further.


## Display scaling
You can tweak the Phosh shell (or rather its `phoc` Wayland compositor) scaling in `/etc/phosh/phoc.ini` with for example:
- `1.0`: 720p default may be too small for some
- `1.125`: 640p could be another still ok option
- `1.25`: 576p is on the brink of too big already with UI elements like `Unlock` on lockscreen starting to clip off the screen, still largely usable

Afterward `sudo systemctl restart phosh` to see the change in effect.


## Android apps
Waydroid facilitates Android app support through booting an LXC container instance. The OS images downloaded by default are degoogled (`VANILLA`) which you may change to `GAPPS` with https://github.com/droidian/droidian/wiki/Android-app-support#waydroid-with-gapps.

Settings > Waydroid provides an easier way for initial setup (of `VANILLA` images from Droidian repos) as well as additional controls over the container once initialized with images.

Afterward you could setup F-Droid, on `VANILLA` images setup [microG](https://github.com/microg/GmsCore/wiki) if desired etc.

Funky app rotations/layouts may need `waydroid prop set persist.waydroid.height 720` (or even +1 still) and with gesture nav enabled + OSK disabled `735` should cover the expanded bottom Android bar too at the cost of making potentially even more content out of reach (Phosh reserved: 32px top & 15px bottom bars). It can be reset back with `waydroid prop set persist.waydroid.height ''`

I've not yet done extensive battery life testing with Waydroid running in the background vs not but assume for now it'll contribute negatively to idle drain even if an app isn't in the foreground.


## SSH access
```sh
sudo apt install -y openssh-server
```
Then just connect as normal over WLAN IP. If you're feeling fancy even `ssh droidian@ZinwaQ25.local` may work (assuming necessary host PC mDNS setup). Enabled state can also be toggled from `Settings` > `System` > `Secure Shell`


### Over USB networking
Despite the Settings USB toggles not doing anything by default may make you believe doing the same when plugged into a PC is also possible with devtools setup:
```sh
sudo apt install -y droidian-quirks-devtools adaptation-hybris-devtools

# modern operating systems likely will prefer NCM instead of RNDIS which can be hackily enabled with:
sudo sed -i 's/rndis\.usb0/ncm.usb0/' /usr/bin/usb-tethering && sudo reboot
```
Afterward just `ssh droidian@10.15.19.82` away when plugged in!


## Remote control (VNC)
With the wlroots-based Phosh/phoc at least one can use `wayvnc 0.0.0.0`, however getting a video feed (and not just input control) for now requires a build before https://github.com/any1/wayvnc/commit/380ea7b (`Manage power only during capturing`) if not using [v0.8.0](https://github.com/any1/wayvnc/releases/tag/v0.8.0) or prior:
```sh
wayvnc_builddeps="git meson pkgconf libpam0g-dev libpixman-1-dev libgbm-dev \
                  libdrm-dev libxkbcommon-dev libwayland-dev libjansson-dev \
                  libaml-dev libneatvnc-dev scdoc"
sudo apt install -y $wayvnc_builddeps
git clone https://github.com/any1/wayvnc -b v0.8.0 && cd wayvnc
sed -i "s/, '<0.9.0'//" meson.build
meson setup build
ninja -C build
sudo ninja -C build install   # /usr/local/{bin,share/man/man1}/wayvnc*
sudo apt install -y libaml0t64 libneatvnc0   # required for runtime
sudo apt purge --autoremove -y $wayvnc_builddeps
```


## Switching to nightly/next/102
This is the active development branch of Droidian based on `sid` (Debian unstable) instead of `trixie` (Debian 13) which the prebuilt images default to and it may even be unbootable at times. Regardless upgrading if desired is possible with:
```sh
echo 'Acquire::Droidian::Version "next";' | sudo tee /etc/apt/apt.conf.d/90-droidian-snapshot
sudo rm -rf /var/lib/apt/lists/*
sudo apt update && sudo apt full-upgrade

# in case of fstrim.service etc failures:
sudo apt --fix-broken install && sudo apt full-upgrade

# optional cleanup of unused old packages
sudo apt autoremove
```


## Logs
If you're not actively or planning to look at `logcat` you could silencing nearly everything with `sudo setprop persist.log.tag S` to let `logd` sleep mode; reset with `setprop persist.log.tag ''`

For persistent journal log storage on disk over 1 week (e.g. previous boot with `journalctl -b -1`) `sudo apt install droidian-quirks-journald-development`; this also happens to fix `journalctl --user` (allowing `sudo usermod -rG systemd-journal droidian`) for which normally you'd need `--user-unit` instead. To revert back `sudo apt install droidian-quirks-journald-standard`

Kernel panic logs once booted are moved to `/var/lib/systemd/pstore/` from `/sys/fs/pstore/`

As for useful commands for their respective log viewing:
- kernel: `dmesg -H` (or `dmesg -HW` excluding previous history)
- systemd journal: `journalctl -b` (or `journalctl -f`)
- logcat: `sudo logcat -d | less` (or `sudo logcat -CT1`); see also https://developer.android.com/tools/logcat


## zram
By default up to 50% of RAM (~6GB) can be lz4 compressed as needed similar to stock Android OS, if not wanted:
```sh
sudo systemctl mask zramswap && sudo reboot
```
alternatively tweak `/etc/default/zramswap` with preferred compression algorithm, size etc.


## Podman containers
This is a bit tricky since we cannot enable some typically wanted features such as `CONFIG_CGROUP_PIDS=y` & `CONFIG_POSIX_MQUEUE=y` as doing so breaks the GKI-based kernel KMI ABI (e.g. https://github.com/Anything-at-25-00/android_kernel_common_android12-5.10/commit/2476d26 also doesn't help), ideally we'd have device-specific kernel sources as otherwise this is going to get very tricky to solve..
```sh
sudo apt install -y podman uidmap passt
sudo cp /usr/share/containers/containers.conf /etc/containers/
sudo sed -i 's/^#cgroups =.*/cgroups = "disabled"/; s:^#mounts =.*:mounts = ["type=bind,source=/dev/null,target=/dev/mqueue"]:' /etc/containers/containers.conf
podman run quay.io/podman/hello
```
Instead of the config these can also be passed as arguments: `podman run --cgroups=disabled --mount type=bind,source=/dev/null,target=/dev/mqueue ...`

With Wi-Fi enabled the above could cause a kernel stall due to a weird interaction between `pasta` and `wlan_drv_gen4m_6789` causing an RCU-detected CPU/task stall(??) eventually leading to a full system restart. This may be similar to above stuff worked around with `--network=none`, rootful containers and maybe more I've yet to try..

While this generally should work now others like `distrobox` building on top of `podman` may still need additional hacks too..


## Tweaking kernel cmdline
To add e.g. `my_cmdline_arg` to the kernel `/proc/cmdline` you can:
```sh
sudo apt install -y mkbootimg avbtool
cd /tmp
slot_suffix=$(awk -F'"' '/androidboot.slot_suffix/ {print $2}' /proc/bootconfig)
sudo unpack_bootimg --boot_img /dev/disk/by-partlabel/boot${slot_suffix} --format=mkbootimg | tee mkbootimg_args
awk -i inplace -F"'" '{ print $1 "\"" $2 " my_cmdline_arg" "\"" }' mkbootimg_args
bash -xc "mkbootimg $(cat mkbootimg_args) -o no-kb-bl-boot.img"
avbtool add_hash_footer --image no-kb-bl-boot.img --partition_name 'boot' --partition_size $((64*2**20))
sudo cp no-kb-bl-boot.img /dev/disk/by-partlabel/boot${slot_suffix}
sudo reboot
```
To revert flash back [the original Droidian `boot.img`](#preparations) or do similar to above instead replacing the whole line starting with `awk -i` with `sed -i 's/ my_cmdline_arg//' mkbootimg_args`.


## Kernel source and building boot.img
GKI-based source: https://gitlab.com/deathmist/kernel-android-common/-/tree/common-android12-5.10-droidian

To build `boot.img` clone https://gitlab.com/deathmist/halium-gki/tree/q25-droidian and:
```sh
# NOTE: append " -m" for one-time https://en.wikipedia.org/wiki/Menuconfig; after ran once prefer
#       tweaking cloned workdir/downloads/kernel-android-common/arch/arm64/configs/droidian.config
#       see .gitlab-ci.yml for potentially missing build-time deps (on Debian-based)
./build.sh -k
fastboot flash boot workdir/tmp/partitions/boot.img reboot
```
Keep in mind if an additionally enabled config (such as `CONFIG_CGROUP_PIDS=y`) breaks the KMI ABI it will prevent a successfull boot and there's likely no easy way around except hoping we get GPL2 device-specific sources or at least all the modifications done for Q25 from Zinwa; https://github.com/Anything-at-25-00/android_kernel_common_android12-5.10/commit/2476d26 in these cases may get you to rootfs but still without all normally loaded 330 modules up.

As interesting info for now I recently came across https://wiki.linuxfoundation.org/civilinfrastructureplatform/start#kernel_maintainership and it seems we're in luck to receive SLTS v5.10 maintenance until 2031-01 despite upstream EOL being under a year away now :)


## Misc keyboard stuff
An RP2040 microcontroller is powering the keyboard hw -> main CPU communication over I2C. The firmware is based on https://github.com/solderparty/i2c_puppet (v1.1 shipped so far) with https://github.com/wallComputer/bbqX0kbd_driver being the basis of Zinwa's modified `bbqX0kbd.ko` kernel driver which we so far don't have sources of (either)..

### Enable "call end to wakeup"
On the stock OS this feature is under `Settings` > `Keyboard function switching` and can be enabled at the cost of some power usage presumably. On Droidian one can run `echo 1 > /proc/q20_spec_power_flag` (with `0` being the default disabled state) to do the same which could be automated on boot with a systemd service for example.

### Using to control PC via USB
While not exactly intended for it the [below firmware upgrade node](#applying-keyboard-firmware-upgrades) can be used to put the keyboard into "PC mode" at the firmware level over the Q25's USB port as long as `Call end` is **not** held while running `echo 1 > /proc/firmware_upgrade && sleep 0.5 && echo 2 > /proc/firmware_upgrade`. Keep in mind this will stop working until re-done if the Q25 display turns off and the device sleeps so you'll probably want to use e.g. the "caffeine" quick setting toggle to keep it on. To restore normal operation `echo 0 > /proc/firmware_upgrade` and device sleep + wakeup should do the trick.

### Applying keyboard firmware upgrades
These can be performed on Droidian too similar to [the Android instructions](https://docmost.amxd.de/share/ur69ol18xd/p/update-keyboard-firmware-SVOJOoKDzD) except ideally just [over SSH](#ssh-access) instead, or with on-screen keyboard in terminal if you prefer:
1. `echo 1 > /proc/firmware_upgrade` to turn off the keyboard
2. While holding `Call end` on the keyboard enter `echo 2 > /proc/firmware_upgrade` to begin the firmware upgrade
3. On PC copy e.g. `Q25_KB_FW-v1.2_Release.uf2` to the newly visible mass storage device
4. `sudo reboot` your Q25 to finalize the keyboard fw upgrade


## Internet in initramfs recovery
While offline by default with a Linux host PC at least one can follow https://github.com/droidian/porting-guide/blob/master/debugging-tips.md#usb-networking replacing `$USB` with e.g. `enp47s0f3u1u1u1` or your equivalent network interface with the `192.168.2.x` IP and `10.15.19.100` with the earlier IP shown on the PC side to make it act as a router for the phone allowing for more advanced recovery operations.


## Make (re)booting 5 seconds faster
Clone https://github.com/R0rt1z2/fenrir + `./build.sh q25 && ./flash.sh q25-fenrir.bin`
