# FYSETC Venture-D300

This repository contains the Raspberry Pi OS image and configuration files for the FYSETC Venture-D300 (also known as the FYSETC Venture Delta).

## Raspberry Pi OS Image

The image is provided as a compressed archive split into two parts to make downloading and hosting easier.

### Download

Download **both** files below:

- `Fysetc_Venture_Delta-Raspberry_OS-v0.1.img.xz.001`
- `Fysetc_Venture_Delta-Raspberry_OS-v0.1.img.xz.002`

Both files are located in the [`image&config`](image%26config/) directory.

### Reconstructing the image

1. Download both archive parts into the same folder on your computer.
2. Make sure neither file has been renamed.
3. Install [7-Zip](https://www.7-zip.org/) if it is not already installed.
4. Right-click the `.001` file and select **7-Zip → Extract Here**.
5. 7-Zip should automatically locate the second part and reconstruct the complete `.img.xz` archive.
6. Extract the resulting `.img.xz` file to obtain the Raspberry Pi disk image (`.img`).

**Important:** Keep both parts in the same folder. Do not attempt to extract the `.002` file separately.

### Writing the image to a microSD card

Once you have the `.img` file:

1. Insert a suitable microSD card into your computer.
2. Open [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
3. Choose **No Filtering**
4. Choose **Use Custom** and select the extracted `.img` file.
5. Select your microSD card.
6. Start the write process and wait for verification to complete.
7. Safely eject the microSD card when finished.

**Warning:** Writing the image will erase the existing contents of the selected microSD card. Make sure you select the correct storage device.

## Version Information

| Item | Version |
|---|---|
| Product | FYSETC Venture-D300 |
| Image | Raspberry Pi OS |
| Image version | v0.1 |

---

For support or further information, please refer to the [FYSETC website](https://www.fysetc.com/).
