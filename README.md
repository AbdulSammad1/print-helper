# Nurvo Print Helper

Small background app for **NurvoPOS web** printing. Install once on each POS computer.

## Download

**Latest release:** [Releases](https://github.com/AbdulSammad1/print-helper/releases/latest)

1. Download **NurvoPrintHelper-Windows.zip** (Windows) or **NurvoPrintHelper-Mac.zip** (Mac)
2. Unzip the folder
3. Run **install-windows.bat** (Windows) or **install-mac.sh** (Mac)
4. Return to NurvoPOS in your browser — printing connects automatically

The helper runs in the background and starts when you sign in to your computer.

## What it does

NurvoPOS in the browser cannot talk to USB or network receipt printers directly. This helper listens on `http://127.0.0.1:19228` on your PC and sends print jobs to your printers.

## Support

- **Network printer:** enter the printer IP (port 9100)
- **USB / Windows printer:** pick the name from your system printer list

## For developers

Source and build scripts live in the private NurvoPOS project. This repo holds installer zips in `releases/`.

After building in NurvoPOS, run `scripts/publish_print_helper_github.ps1` — it copies zips here automatically.

**Important:** NurvoPOS opens `/releases/latest`. You must also [create a GitHub Release](https://github.com/AbdulSammad1/print-helper/releases/new) (tag `v1.0.0`) and attach the same zip files from `releases/`.
