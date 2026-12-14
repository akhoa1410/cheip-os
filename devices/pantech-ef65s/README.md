# Pantech Vega Pop-Up Note / Sky A920S (`pantech-ef65s`)

Pantech Vega Pop-Up Note (IM-A920S / `ef65s`): Snapdragon 800 (MSM8974AA, 4x Krait 400, 32-bit `armv7`), 2 GB RAM, 16 GB internal eMMC, Adreno 330 GPU, 1080×1920 R63311 IPS/LCD panel, WCD9320 (Taiko) audio codec over SLIMbus/QDSP6.

## Install

Cheip OS runs from the internal `userdata` partition, chainloaded by `lk2nd-msm8974` in the `boot` partition. Android is replaced; back up the device first (especially `modemst1`, `modemst2`, `rawdata`, `efs`, `boot`, `recovery`) off the phone. Never touch `recovery`, `modem`, `modemst1`, `modemst2` or `efs`.

Steps in [`install.json`](install.json). Short summary:

1. Unlock the bootloader and install TWRP recovery.
2. Build `lk2nd-msm8974` via [`build.sh`](build.sh) (uses [`lk2nd/0001-lk2nd-msm8974-pantech-ef65s.patch`](lk2nd/0001-lk2nd-msm8974-pantech-ef65s.patch) with `LK2ND_RAMOOPS_DEFAULT="always"`) and verify it in RAM via `fastboot boot lk2nd-pantech-ef65s.img` first.
3. In TWRP (via `adb sideload`, microSD, or USB-OTG after unmounting `/data`):
   - Write `lk2nd-pantech-ef65s.img` to `/dev/block/platform/msm_sdcc.1/by-name/boot`.
   - Write the raw `pantech-ef65s.img` rootfs image to `/dev/block/platform/msm_sdcc.1/by-name/userdata`.
4. Reboot. `lk2nd` boots the kernel and initramfs from `/boot` inside `userdata` via `extlinux.conf`.

## What's here

- [`device.json`](device.json): device metadata and hardware support status.
- [`install.json`](install.json): TWRP/eMMC install instructions.
- [`build.sh`](build.sh) & [`build/prepare-aports.sh`](build/prepare-aports.sh): builds `lk2nd-pantech-ef65s.img` and copies kernel patches into `pmaports`.
- [`pkg/`](pkg): the `cheip-device-pantech-ef65s` package installed alongside `postmarketos-ui-cheip`:
  - `shell.env`: sets `SLINT_BACKEND=linuxkms-skia-opengl` and `CHEIP_RENDERER=gpu` for plain KMS + Adreno 330 (freedreno).
  - `60-cheip-ef65s.conf`: kernel cmdline (`msm.vram=192m module_blacklist=simpledrm`).
  - `ef65s-backlight.start`: powers on panel backlight (`fd922800.dsi.0/bl_power`).
  - `ef65s-charger.start`: enables SMB349 USB charging over bit-banged `i2c-gpio` (`0x06`).
  - `cheip-sleep`: suspend-to-idle for the Cheip OS automatic sleep (`echo freeze`, RTC wake-up alarm; refuses on a cable, with the screen on, during a call, with sound or the flashlight on, or while packages install).
  - `ef65s-audio.start` + `ef65s-jack-watch`: enables `SLIMBUS_0_RX Audio Mixer MultiMedia1` (playback on `hw:0,0`) and `MultiMedia2 Mixer SLIMBUS_0_TX` (ADC3 capture on `hw:0,1`), sets default volumes and `Handset Mic Switch`, writes an `asym` `/etc/asound.conf` keeping `# Cheip OS: sound goes to the phone, v2`, and switches speaker/headphones automatically on `Headphone Jack` input events.
- [`kernel/`](kernel): `linux-postmarketos-qcom-msm8974` (`v6.16.12-msm8974`) config and 10 numbered patches:
  - `0001`: R63311 panel driver and `qcom-msm8974-pantech-ef65s.dts` (display, touch, GPU, Wi-Fi/BT, charger/battery, LEDs, vibrator, ADSP/MSS remoteproc, SLIMbus/WCD9320, QDSP6 `MultiMedia1` + `MultiMedia2`).
  - `0002`–`0003`: PM8941 KPDBL touchkey backlight and torch LED drivers.
  - `0004`–`0010`: SLIMbus NGD recovery, regmap-slimbus context, WCD9320 codec core, QDSP6 diagnostic probe, `lumia1520-q6` soundcard with `pantech,ef65s-q6-sndcard` support, and EF65S audio defaults (`rxsb` 16-bit format, `SPKR_DRV_DBG_PWRSTG=0`, `ADC3` capture on `MICBIAS3`).
- [`device-pantech-ef65s/`](device-pantech-ef65s): postmarketOS device package (`deviceinfo`, `kernel-cmdline.conf`, `modules-initfs`, `30-gpu-a330-firmware.files`).
- [`lk2nd/`](lk2nd): `lk2nd-msm8974` board DTS and `LK2ND_RAMOOPS_DEFAULT` patch.

## Status

Tested on Pantech Sky A920S (IM-A920S / `ef65s`) with Cheip OS 0.6.40 (`linux-postmarketos-qcom-msm8974` 6.16.12):

- **Works**: display (`1080x1920`, R63311 DSI + backlight), touch (`atmel_mxt_ts`), GPU (Adreno 330 / freedreno), Wi-Fi (`wlan0`), Bluetooth (`BlueZ` power on + device scan), audio (speaker, earpiece, wired headphones with automatic jack switching, main handset mic `ADC3` on `MICBIAS3` over `MultiMedia2`), ADSP sensors & auto-rotation (`qcom-smgr-accel/gyro/mag/prox` + `iio-sensor-proxy`), vibration (`pm8xxx_vib_ffmemless`), battery & charging (`max17040` + `SMB349`), USB networking (`rndis`), power/volume/home keys, touchkeys + backlight, flashlight (`white:torch`).
- **Works**: modem (`qcom-q6v5-mss` + `ModemManager`: `/Modem/0`, `wwan0qmi0`, SIM read, LTE registration; calls, SMS and mobile data tested end to end).
- **Missing**: camera, GPS, deep sleep.
  - GPS: the modem reports `gps-raw`, `gps-nmea` and `agps` as location capabilities over QMI (`mmcli -m any --location-status`), and the shell turns it on through ModemManager or `cheip-helper modem gps-on`. No fix has been seen outdoors yet.
  - Deep sleep: the kernel offers only s2idle (`mem_sleep` is `[s2idle]`; CPU idle states `WFI` and `cpu-spc`). The package now ships `cheip-sleep`, so Settings > System > Sleep with the screen off has a helper to call; it still needs a test on the phone.
