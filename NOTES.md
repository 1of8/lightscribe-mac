# lightscribe: what worked

## Drive (step 1) - LightScribe capable
- `drutil info`: `hp DVDRAM GT30L`, firmware `mP04`, USB. That is the HL-DT-ST
  (LG) GT30L slim SATA mechanism; the `L` suffix is the LightScribe variant
  (GT30N is the plain one).
- USB bridge: Initio, `13FD:0840` (shows as "Generic External").
- `system_profiler SPUSBDataType` prints nothing on macOS 27; use
  `ioreg -p IOUSB -l` for VID/PID.

## Guest (step 2) - done
- Debian 13.8 `generic` amd64 cloud image (not `genericcloud`: its kernel
  drops sr_mod/sg/usb-storage), provisioned with a NoCloud seed ISO, then
  `cloud-init.disabled`. Disk: `vm/lightscribe.qcow2`, key: `vm/id_ed25519`,
  `ssh -F vm/ssh_config lsguest` (root, 127.0.0.1:2222).
- Provisioned under plain brew `qemu-system-x86_64 -accel tcg` (no USB needed
  for that part). Boot to SSH is about 60 s.
- i386 multiarch + `libc6:i386 libstdc++6:i386 zlib1g:i386`.
- LSS: `lightscribe-1.18.27.10-linux-2.6-intel.deb` installs cleanly with
  `dpkg -i`; ships its own libstdc++.so.5. Source: Wayback copy of
  pawtec.com/lightscribe_files/Linux/LSS/ (pawtec itself returns HTTP 525).
- 4L: `4L-1.0-r6.i586.rpm` from Wayback copy of lacie.com/download/drivers/.
  `alien --target=i386` refuses on an amd64 host ("cannot be built on this
  system"); `rpm2cpio | cpio -idmu` from `/` works. `ldd /usr/4L/4L-cli`
  resolves everything; the X11 deps are only for 4L-gui.
- sha256: deb `cf7d8672...7eda5`, 4L rpm `7d6a04ed...30724`.
- 4L-cli syntax: `4L-cli print [-q best|medium|draft] [-m title|content|full]
  [-s fit_auto|...] <drive_path> <image>`; also `enumerate`, `mediainfo`,
  `printinfo`, `preview`.

## Image
- Source cover is 640x640 colour. Plain luma turns crab and sea into the same
  mid grey; a blue-weighted mix (0.15 R, 0.30 G, 0.55 B) makes the crab a
  dark silhouette on a light sea, which suits dark-burn-on-gold.
- The hub is unprintable (about the inner 41% of the diameter), so a centred
  full-bleed crop deletes the crab's body. `--focus 400,140,250` puts the
  hole in the sky between the claws.
- `bin/lsburn -n --mix blue --focus 400,140,250 thefatoftheland.jpg`
  writes `out/label.bmp` (2772x2772 BMP3) and `out/label-preview.png`.

## UTM / USB (steps 3-5)
- UTM 5.0.8 from `nix build nixpkgs#utm -o utm-nix` (no nix-darwin on this
  machine, only Determinate Nix). `utm-nix/bin/utmctl`.
- VM created over AppleScript (`make new virtual machine` with only name,
  architecture and one drive; anything richer fails with -1700), then
  `update configuration`: memory 2048, 4 cores, hypervisor false, VirtIO disk,
  emulated network with 127.0.0.1:2222 -> 22. UTM copies the qcow2 into its
  own container; `vm/lightscribe.qcow2` is now just the pre-UTM original.
- Gotcha: in a port forward, `protocol:TCP` compiles to the *serial* `tcp`
  enumerator and is rejected. Use the raw code `«constant ****TcPp»`.
- `utmctl start --hide` prints `OSStatus error -10004` twice but the VM starts.
- `utmctl usb connect lightscribe 13FD:0840` works with no extra prompt; guest
  gets `Initio INIC-1618L` -> `/dev/sr0` + `/dev/sg0`, `sg_inq` and
  `sg_get_config` work. `utmctl usb list` only works while the VM runs.

## Go / no-go (step 4) - GO, 2026-12-03
```
# 4L-cli enumerate
Drive path: /dev/sr0
Usable: 1
Full name: hp DVDRAM GT30L mP04 209
Capabilities: monochrome
Drive inner radius: 21000
Drive outer radius: 58700
```
So the Windows 11 ARM "No LightScribe drives found" was the x86-on-ARM layer,
not the drive. Full-system x86_64 TCG passes LSS's vendor SCSI commands fine.
- `4L-cli mediainfo` on the loaded disc: `Lightscribe media: 1`,
  `Oriented for labeling: 0` (data side was down). printinfo/preview refuse
  with LS_0x208 until the disc is flipped.

## Burn (step 5)
- `bin/lsburn --mix blue --focus 400,140,250 thefatoftheland.jpg`
- First burn 2026-12-03: best/full, estimate 1068 s, ran to `Printing: 100%`
  / `Done!`, exit 0 (`out/burn.log`). 4L-cli's own preview
  (`lsburn -d`, `out/4L-preview.png`) matched the mock-up.
- Media: `Print area inner radius: 23800`, outer `58700` (um), so the hub
  takes 40.5% of the diameter.
- `stdbuf` cannot preload into the 32-bit 4L-cli (ELFCLASS64 error); not
  needed, `ssh -tt` already gives line-by-line progress.
- Gotcha: `utmctl usb disconnect <device>` takes no VM name, unlike
  `usb connect <vm> <device>`.
- `lsburn status / eject / release / stop / ssh` all exercised after the burn.
  `load` and `bin/lsburn-setup` are untested.

## Music
- The labelled disc is a DVD+R (MCC 004). It cannot be a Red Book audio CD.
- Album extracted and `flac -t` verified in `music/` (12 tracks, 66 min,
  16-bit 44.1 kHz). Nothing burned to the data side yet.
- Data side burned 2026-12-03 from macOS directly (drive released from the
  guest): `hdiutil makehybrid -iso -joliet` of `music/disc` (12 MP3 320k CBR,
  ID3v2.3 + v1, at the root; originals under `FLAC/`), then
  `hdiutil burn fotl.iso -speed 4`. "Burn completed successfully", disc
  mounts as FAT_OF_THE_LAND, book type reported as DVD-ROM after closing.
  Whether a given player reads it is untested.
