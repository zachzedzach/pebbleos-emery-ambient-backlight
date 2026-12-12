# Emery ambient backlight patch

This patch changes Emery's automatic day/night backlight color to follow the ambient light sensor. Below the saved lux threshold it uses the configured night color; above the threshold it uses the day color. The default threshold is 150 lux and can be changed on the watch at **Settings → System → Debugging → Darkness Threshold**. The setting also controls the ambient backlight wake gate.

## Who this is for

PebbleOS builders with an Emery watch who want backlight color to react to the room, rather than sunrise and sunset times. This is a source patch, not a ready-to-install firmware image.

## Apply and build

The patch is based on PebbleOS commit `590fce345c38eab3488d5ff94f76aa072f20d101`.

```sh
git clone https://github.com/coredevices/PebbleOS.git
cd PebbleOS
git checkout 590fce345c38eab3488d5ff94f76aa072f20d101
git apply --check /path/to/ambient-backlight.patch
git apply /path/to/ambient-backlight.patch
pbl configure --board obelix
pbl build
```

Get `ambient-backlight.patch` from this repository. Read the upstream [PebbleOS build and contribution docs](https://github.com/coredevices/PebbleOS). Follow the project instructions for signing and installing firmware on your own watch.

## AI-assisted setup

Give your coding agent this repository and the upstream PebbleOS checkout. Ask it to read this README and PebbleOS's contributor instructions, apply the patch to the exact base commit, build for the target board, inspect the resulting image, and explain the supported install path. Ask it to stop before flashing until you approve the device install.

The source remains under PebbleOS's [Apache 2.0 license](https://github.com/coredevices/PebbleOS/blob/main/LICENSE).
