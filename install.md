## Install from the browser (no software needed)

Flash FermentCUBE straight from this page with a USB cable. Nothing has to be installed on your computer.

**You need**
- A USB data cable (some cables only charge).
- **Chrome or Edge** on a computer (Windows, Mac or Linux). Safari and Firefox cannot do this, and neither can phones.
- Your board plugged in.

**Steps**
1. Open the install page: **https://YOUR-USER.github.io/YOUR-REPO/**
2. Click the button for your board.
3. Pick the serial port of your board in the pop-up and press **Connect**.
4. Choose **Erase device** for a fresh install (this clears old Wi-Fi and settings), then press **Install**.
5. Wait until it says the installation is complete. The board restarts and opens the Wi-Fi network `FermentCUBE…`. Join it and enter your Wi-Fi details at `192.168.4.1`.

| Board | Button |
|---|---|
| ESP32 DevKit V1 | FermentCUBE for ESP32 DevKit |
| M5Stack ATOM Matrix / ATOM Lite | FermentCUBE for ATOM |
| M5Stack AtomS3 / AtomS3 Lite | FermentCUBE for AtomS3 |

> **Troubleshooting**
> - No port in the list: try another cable or USB port. On some boards, hold the **BOOT** button (DevKit) or the side button (AtomS3, ATOM) while pressing **Connect**.
> - Windows may need the USB driver for your board (CP210x or CH340).
> - The page must open over `https://`. Opening the file from your disk does not work.

---

## For the maintainer: setting this up on GitHub Pages

[ESP Web Tools](https://esphome.github.io/esp-web-tools/) turns a `manifest.json` and one install button into a browser installer. It uses the Web Serial feature of Chrome and Edge.

### 1. Folder layout

Put these in your repository. In **Settings → Pages**, publish the `docs` folder of the main branch.

```
docs/
  index.html
  manifest-devkit.json
  manifest-atom.json
  manifest-atoms3.json
  firmware/
    FermentCUBE_devkit_v1.merged.bin
    FermentCUBE_atom_v1.merged.bin
    FermentCUBE_atoms3_v1.merged.bin
```

**Important:** keep the `.bin` files in the `docs` folder, next to the manifests. The browser must load them from the same site. Files attached to a GitHub **Release** do not work, because GitHub does not allow other pages to load them.

### 2. Make the merged `.bin`

Each board needs one merged file that holds the bootloader, partition table, `boot_app0` and the program. It is written at address **0x0**.

Classic ESP32 (DevKit, ATOM), with the flash settings your Arduino build used:

```
esptool --chip esp32 merge_bin -o FermentCUBE_devkit_v1.merged.bin \
  --flash_mode dio --flash_freq 80m --flash_size 4MB \
  0x1000 SP32_devKit.ino.bootloader.bin \
  0x8000 SP32_devKit.ino.partitions.bin \
  0xe000 boot_app0.bin \
  0x10000 SP32_devKit.ino.bin
```

The AtomS3 is an ESP32-S3, so use `--chip esp32s3` and its own files. Its bootloader normally sits at `0x0`, not `0x1000`. Check the addresses in your upload line from the Arduino IDE (**File → Preferences → show verbose output during upload**).

### 3. One manifest per board

`docs/manifest-devkit.json`

```json
{
  "name": "FermentCUBE for ESP32 DevKit",
  "version": "1.0",
  "new_install_prompt_erase": true,
  "builds": [
    {
      "chipFamily": "ESP32",
      "parts": [
        { "path": "firmware/FermentCUBE_devkit_v1.merged.bin", "offset": 0 }
      ]
    }
  ]
}
```

`docs/manifest-atom.json` is the same, with the name `FermentCUBE for ATOM` and the path `firmware/FermentCUBE_atom_v1.merged.bin`.

`docs/manifest-atoms3.json` is the same, with the name `FermentCUBE for AtomS3`, the path `firmware/FermentCUBE_atoms3_v1.merged.bin` and:

```json
"chipFamily": "ESP32-S3"
```

The DevKit and the ATOM boards are both `"ESP32"`, so they need separate manifests and separate buttons. The tool picks the build by chip family, and one manifest cannot hold two builds for the same chip.

`"new_install_prompt_erase": true` adds the **Erase device** choice to the dialog.

### 4. The install page

`docs/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>FermentCUBE installer</title>
  <script type="module"
    src="https://unpkg.com/esp-web-tools@10.0.1/dist/web/install-button.js?module"></script>
</head>
<body style="font-family:system-ui;max-width:640px;margin:2rem auto;padding:0 1rem">
  <h1>FermentCUBE installer</h1>
  <p>Plug in your board with a USB data cable and use Chrome or Edge.</p>

  <h3>ESP32 DevKit V1</h3>
  <esp-web-install-button manifest="manifest-devkit.json"></esp-web-install-button>

  <h3>M5Stack ATOM Matrix / ATOM Lite</h3>
  <esp-web-install-button manifest="manifest-atom.json"></esp-web-install-button>

  <h3>M5Stack AtomS3 / AtomS3 Lite</h3>
  <esp-web-install-button manifest="manifest-atoms3.json"></esp-web-install-button>

  <p><small>Version 1.0. Chrome or Edge on a computer only.</small></p>
</body>
</html>
```

Check the latest `esp-web-tools` version on the [project page](https://esphome.github.io/esp-web-tools/) before you publish, and change `10.0.1` if needed. Keep the version pinned, so the page does not change by itself.

### 5. Publish and test

1. Commit the `docs` folder and wait a minute for GitHub Pages to build.
2. Open `https://YOUR-USER.github.io/YOUR-REPO/` in Chrome and press a button with a board connected.
3. For each new firmware version, replace the `.bin` file, raise `version` in the manifest, and commit.

### Notes

- **ESP Web Tools needs `https://`.** GitHub Pages provides it.
- **Erase:** tell users to erase on the first install, so old settings do not stay behind. For updates they can leave **Erase device** unchecked to keep their Wi-Fi and Brewfather settings.
- **Size:** each merged file is about 1.5 MB, so page loads are fast and the repository stays small.
- **Linking from the README:** add one line such as `[Install from your browser](https://YOUR-USER.github.io/YOUR-REPO/)` in the Installing section.
