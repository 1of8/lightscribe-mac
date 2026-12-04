# lightscribe-mac

burn lightscribe labels from an apple silicon mac.

the software is dead. the drive still listens.

```sh
lsburn cover.png
```

## how

a debian x86_64 guest in utm, fully emulated. inside it, hp's last linux
driver (1.18.27.10) and lacie's `4L-cli`. the usb drive is handed to the
guest. the mac only makes the picture.

## use

```sh
lsburn preview img    # look first. no drive needed
lsburn img            # burn. label side down. ~18 min
lsburn stop           # let go of the drive
```

the middle of the disc is a hole. move it off your subject:

```sh
lsburn --mix blue --focus 400,140,250 img
```

`lsburn --help` knows the rest.

## setup

```sh
bin/lsburn-setup
```

needs nix and qemu. never run end to end. read it first.

everything that was learned is in `NOTES.md`.
