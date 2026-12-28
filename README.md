# Pebbles Linux

This guide was prepared by OpenHands, an AI agent, on behalf of Fittra Syaifullah.

Pebbles Linux is a live desktop for 64-bit Intel and AMD PCs. Built on Debian 13 and Xfce, it keeps everyday tasks simple: write a note in Mousepad, save it in Documents, and find it again in Thunar. You can do all of that offline. The desktop has one gray pebble and a small dock for Settings, Firefox, and Terminal.

## Try it from a USB drive

1. Download the ISO and its `.sha256` file from [Pebbles Linux releases](https://github.com/FittraSyaifullah/pebbles-linux-downloads/releases). On Linux, check the download from the folder containing both files:
   ```sh
   sha256sum -c pebbles-linux-amd64.hybrid.iso.sha256
   ```
2. If the check says `OK`, write the ISO to a spare USB drive with an image writer. This erases that USB drive.
3. Choose the USB drive from your PC’s boot menu and select **Live system**.

This preview has no installer. Files in Documents disappear when you restart or shut down. Copy anything you want to keep to a separate writable drive first.
