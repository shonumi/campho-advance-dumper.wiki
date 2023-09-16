# Campho Advance Dumping Tutorial

This page details a brief, basic tutorial on how to dump the Campho Advance ROM using this project's homebrew. To begin, you will need the following hardware:

* Campho Advance Cartridge
* Hacked Nintendo Wii capable of running homebrew
* SD card for Wii homebrew and saving Campho Advance ROM
* GBA SP
* GBA SP Charger
* GBA-to-GCN cable
* GameCube controller

You will also need to use the following pieces of homebrew software in addition to the Campho Advance Dumper:

* [GoombaSend](https://github.com/FIX94/GoombaSend)
* [NINJA](https://github.com/shonumi/ninja)

You can build GoombaSend yourself, in which case, you'll need to put the `campho_dumper.gba` file from this project into GoombaSend's `data` folder and rename it `goomba.gba`. Otherwise, you can just use link below to download pre-made .DOL files of both GoombaSend and NINJA:

[GoombaSend + NINJA .DOLs](https://mega.nz/file/u8sTxCyQ#YY1dG4I8Q2QhetEOutWZhq6U1pOQvJx22KH-dQG18oE)

## Preparation

Make sure your Wii is set up for running homebrew. The most common method (and the one recommended by this tutorial) is running the Wii Homebrew Channel after hacking it. Make sure the SD card loaded with GoombaSend and Ninja is ready to go.

Make sure you're using a GBA SP for this process. This model specifically must be used because the Campho Advance's shape blocks the Link Cable port on regular GBAs.

Make sure you can plug in your GBA SP charger within range of your GBA and Wii. The Campho Advance requires constant power to read data properly, so please see that your have enough physical space and power outlets to complete the dumping process.

## Dumping Process

1. Insert the SD card into Wii, then insert the Campho Advance into the GBA SP. Connect the GameCube controller **into the 1st controller port.** Now connect the GBA SP to the Wii with the GBA-to-GCN cable **using the 2nd controller port**. Finally, insert the GBA SP charger into the Campho Advance.

2. Power on the Wii and run the GoombaSend homebrew program.

3. Power on the GBA SP. Hold the START and SELECT buttons simultaneously to force the GBA SP into Multi-Boot mode.

4. Make sure `dummy.gbc` is selected in GoombaSend. Press A on the GC controller to transfer the Campho Advance Dumper to the GBA.

5. Once the transfer is complete, press START on the GC controller to exit GoombaSend. **DO NOT TOUCH THE GBA YET.**

6. Now, run the NINJA homebrew program. Once NINJA has detected a GBA and begins the capture process, press the + button on the Wii Remote to switch it to 16-bit mode.

7. Press the A button on the GBA to start dumping the Campho Advance ROM.

8. Wait like 25 minutes. Go browse the web or grab a snack. Yeah, it's slow...

9. Once the dump is finished, press the HOME button on the Wii Remote to exit NINJA.

10. Power off the GBA, then power off the Wii. Extract the SD card and look for the file `joy_dump.bin` wherever you put the NINJA .DOL file. This should contain the dump of the Campho Advance's ROM.

You can verify the contents by checking the following hashes:

## Verification

CRC32: `c73a542d`

MD5: `debc9fe16e17442dfc7974e656fe4e5f`

SHA1: `bc8adb32dc86ab940f6c51590cc1041eaa88d768`

SHA256: `7c3eb2b25de36982bc925155a6b63a26f28020d25c2bf57de7eca82fa2c1ad23`

File size should be 1365804 bytes.