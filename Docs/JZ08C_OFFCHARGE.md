# JZ08C off-charge display

This describes the JZ08C-specific early charger UI and boot splash. It
complements [The power button](POWER_BUTTON.md).

This package is selected only by the generic-jz08c-v51 DEVICE_PACKAGES stanza.
On current images, it enters the charge UI when the lk2nd PON arguments in
/proc/cmdline indicate a cold USB_CHG boot: PON bit 0x10 is set, bits 0x86 are
clear, and cold_boot is 1. Patch 003 adds those arguments to the Linux command
line. On older lk2nd images without those fields, the hook falls back to the
exact androidboot.mode=charger token.

## One-time bootloader setup

The persistent lk2nd charger-screen flag is an optional legacy route for
images that rely on androidboot.mode=charger. Enable it with:

    fastboot oem off-mode-charge 1

Check the stored flag with fastboot getvar off-mode-charge (expect 1). To
disable the feature, use:

    fastboot oem off-mode-charge 0

The flag is not required by the current PON-argument route. Disabling it does
not suppress the PON-based gate; hardware charging is separate from showing
the charge UI.

The cached lk2nd source registers this command and stores
charger_screen_enabled in device-info. The JZ08C stock GPT has no separate
devinfo partition; lk2nd falls back to reserved space at the end of aboot.
If device-info has no valid magic, lk2nd initializes this flag to disabled.
The current PON-argument route is included in the shared lk2nd build and does
not require a USER_BUILD_VARIANT build.

The package does not infer charger origin from current VBUS. On charger boot,
its preinit hook loads the panel and draws the charge screen before normal
services. Unplug requests poweroff; KEY_POWER returns to ordinary boot. A
normal boot shows the power-up splash until lcdstatusd writes its first frame.

## Alternatives reviewed

USER_BUILD_VARIANT=true changes verified-boot fastboot policy and other shared
lk2nd behavior; it is not used for this package. Reading PON_REASON1 from
Linux regmap debugfs is not implemented: the preinit hook consumes the
bootloader-provided command-line values instead.

The GPIO backlight node uses the existing MPP4 sink configuration. Its 40 mA
electrical behavior still requires hardware validation.
