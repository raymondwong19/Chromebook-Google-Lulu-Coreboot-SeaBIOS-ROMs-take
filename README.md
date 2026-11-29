Just some coreboot builds for the Google Lulu - a Chromebook with a 1080p FHD display and a business feel just like Dell's other business lineups in 2015.
They use Mr Chromebox's Coreboot fork and his SeaBIOS fork. The Seabios test ones are the most usable for this even if the logo ones are the ultimate ones I built in this session.

Types
coreboot-no-payload- : A dummy ROM that has coreboot built successfully but otherwise it will do nothing. As the builder is ARM based - this is used to test the cross compiler's compliance.
It is a dummy ROM as EDK II could not build on ARM for x86 for some reason. Don't use it.

lulu-seabios-test- : A basic ROM that has working SeaBIOS with a boot menu capable of booting from PCIe NVMe, USB, and SATA drives for example. Probably the best for most.

coreboot-lulu-novga-seabios-usb-boot-only-logo- : A ultimate patched ROM I made with a boot splash - and a fixed SeaBIOS payload that does not draw to screen (no seavgabios) and only boots from USB. Highest boot speed.
It is also slightly patched and took several hours over two days to get working.

The Fun Part
When I said the logo splash rom took hours over 2 days to build - well that is the thing.
I initially tried to use SeaBIOS's splash functionality but it did not work - so I tried Coreboot's and it also didn't work.

All those combination possibilities lol :
JPG vs BMP
Uncompressed vs LZMA
360p, 480p, 720p, and 1080p
24-bit to 32-bit pixel depth
SeaBIOS vs Coreboot (Linear Framebuffer) to draw the logo
Literally 3 different options for enabling Splash in Coreboot

As you can tell - it took a very long time - and it did not work.

I eventually found out what was wrong and patched the google/auron to call render_logo_to_framebuffer().
The default mainboard.c doesn't even call the Splash drawing function - hence it could never have gotten any image onto the screen. Furthermore it has a 1MB working memory cutoff when uncompressed.
Patch not included here because it is so hillariously simple.

Here is what happened in plain English:
1. Coreboot only packed the sticker, it never stuck it on: Turning on CONFIG_BMP_LOGO=y tells coreboot's build system to put logo.bmp inside the ROM and compile the drawing code—it doesn't actually run that drawing code on its own.
2. Each board/payload has to press the "Draw" button itself: On modern UEFI builds (like MrChromebox's normal edk2 builds), coreboot leaves logo.bmp sitting in memory for edk2 to draw. On MediaTek/Qualcomm Chromebooks, their board code explicitly calls render_logo_to_framebuffer().
3. Nobody wired up that button for auron (lulu) + SeaBIOS: Because lulu normally uses ChromeOS's depthcharge or MrChromebox's edk2, the google/auron board code never called render_logo_to_framebuffer(), and the headless SeaBIOS doesn't know how to draw logos either—so logo.bmp just sat unused inside the ROM until a hook was added in mainboard.c.
4. Bonus 1 MB size trap: Even if it had been called earlier, coreboot's loader (bmp_logo.c) has a hard 1 MB (1 MiB) cutoff, so the 2.1 MB BMP attempts got chopped in half and rejected.
