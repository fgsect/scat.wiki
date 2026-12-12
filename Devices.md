## Device Setup
* Samsung: Enter `*#0808#` in dialer, select any USB mode entry containing `DM`.
  * Korean models: Enter `3197123580` in dialer, password is either `996412`, `776432`, `0821`.
* LG: Enter `277634#*#` in dialer (TODO: exact location of USB test menu)
  * On some LG devices, diagnostic ports are not exposed in Linux even after enabling the USB testing mode. This is due to multiple USB device configuration used; udev rules changing the current USB configuration is recommended in such devices.
* Sony: Rooting required. Get a rooted adb shell and enter the command `setprop persist.usb.eng 1`.
* Nexus: Rooting required. Get a rooted adb shell and enter the command `setprop sys.usb.config diag,adb`.
* Pixel 1-5: Rooting required. Use generic method to enable DIAG on Qualcomm-based devices.
* Pixel 6-10: Rooting required. See below.
* Pixel 11: Not supported yet.
* Sailfish OS: (TODO: how to modify usb-moded settings)

### Exynos Modem Specific Instructions
For Tensor-based Pixel devices up to Pixel 10, see [this article](https://forum.xda-developers.com/t/pixel-6a-diag-dm-port.4491121/#post-87680799) for accessing DM interface through USB.

For Samsung devices with Exynos modem, try changing `--start-magic`. Available values are not disclosed due to avoiding whack-a-mole problem, see also [this](https://github.com/fgsect/scat/issues/27#issuecomment-1416233282). You can use SilentLog instead.

If the IP traces are incomplete on Samsung devices, try changing this setting:
1. Enter `*#9090#` in the dialer
1. On the `DIAG CONTROL` menu, tap on `[2] DM TRACE ITEM SEL`
1. You will see one or more `INTERFACE`. If either `TCP DUMP` or `IMS DUMP MODE` is disabled, tap then to turn on.

Starting from Galaxy S26, the SilentLog should be enabled at least once to get the DM port enabled. Try following this instructions to enable SilentLog once, then the DM port will be enabled.

1. Open the dialer and type "*#9900#".
1. Select one of "Silent Log", "Silent Log after boot", "Silent Log Based on Event" from the menu item.
1. It will ask a prompt to enter the OTP value. Calculate the OTP on this webpage: https://ss-otp.pages.dev/ (UI is in Chinese, just use translator. Everything is calculated within the browser.)
1. Upon a successful execution, it will give 6 digit numbers. Put the number in the OTP dialog.
1. When the OTP authentication is successful, close the SysDump menu and run SCAT.
1. OTP is time sensitive. Be quick on completing the steps if the authentication has been failed.

It is **not** recommended to root the Samsung's Exynos-based devices to get the working DM port. Depending on the how the device was rooted, DM port access may be available.

## Tested Devices
Following devices are tested by the authors and contributors:

| Device Name/Model | Processor | Baseband | Required Arguments | Rooting Required? | Note |
| --- | --- | --- | --- | --- | --- |
| Nokia 8110 4G (TA-1048) | Snapdragon 205 MSM8905 | X5 | `-t qc` | Yes | |
| Google Nexus 5 (LG-D821) | Snapdragon 800 MSM8974 | MDM9x25 | `-t qc` | Yes | |
| Google Nexus 5X (LG-H791) | Snapdragon 808 MSM8992 | X10 | `-t qc` | Yes | |
| Google Pixel 2 (G011A) | Snapdragon 835 MSM8998 | X16 | `-t qc` | Yes | Modification of system partition is also required |
| LG G Flex 2 (LG-H955) | Snapdragon 810 MSM8994 | X10 | `-t qc` | No | |
| Quectel BG96 | - | MDM9206 | `-t qc` | - | Also supports NB-IoT signaling |
| Quectel BG95 | - | MDM9205 | `-t qc` | - | |
| Quectel EC21/EC25 | - | MDM9207 | `-t qc` | - | |
| Quectel RM500Q | - | X55 | `-t qc` | - | |
| Quectel RM520N | - | X62 | `-t qc` | - | |
| Samsung Galaxy S4 LTE (GT-I9505) | Snapdragon APQ8064T | Qualcomm MDM9215 | `-t qc` | No
| Samsung Galaxy S23 (SM-S911B) | Snapdragon 8 Gen 2 | | `-t qc` | No | |
| Sierra Wireless EM7455 | - | X7 (MDM9635) | `-t qc` | - | |
| Sony Xperia X (F5122) | Snapdragon 650 MSM8956 | X8 | `-t qc` | Yes | |
| Xiaomi POCO F1 | Snapdragon 845 SDM845 | X20 | `-t qc` | Yes | |
| Xiaomi Mi Mix 3 5G | Snapdragon 855 SM8150 | X50 | `-t qc` | Yes | [#28](https://github.com/fgsect/scat/issues/28) |
| Xiaomi Mi 10T 5G | Snapdragon 865 SM8250 | X55 | `-t qc` | Yes | |
| Google Pixel 6 | Google GS101 | Exynos Modem 5123 | `-t sec` | Yes |  |
| Google Pixel 7 | Google GS201 | Exynos Modem 5300 | `-t sec` | Yes |  |
| Google Pixel 9 | Google GS401 | Exynos Modem 5400 | `-t sec` | Yes |  |
| Samsung Galaxy S III LTE (SHW-M210K) | Exynos 4412 | CMC221S | `-t sec` | No | |
| Samsung Galaxy S5 Mini (SM-G800F) | Exynos 3470 | Exynos Modem 303 | `-t sec` | No | |
| Samsung Galaxy S6 (SM-G920F) | Exynos 7420 | Exynos Modem 333 | `-t sec` | No | |
| Samsung Galaxy S6 Edge+ (SM-G928F) | Exynos 7420 | Exynos Modem 333 | `-t sec` | No | |
| Samsung Galaxy S8 (SM-G950F) | Exynos 8895 | Exynos Modem 355 | `-t sec` | No | |
| Samsung Galaxy S9 (SM-G960F) | Exynos 9810 | Exynos Modem 359 | `-t sec` |  | [#13](https://github.com/fgsect/scat/issues/13), [#35](https://github.com/fgsect/scat/issues/35) |
| Samsung Galaxy S21 (SM-G991N) | Exynos 2100 | Exynos Modem 5123 | `-t sec` | No | |
| Samsung Galaxy S22 (SM-S901B) | Exynos 2200 | Exynos Modem 5300 | `-t sec` | No | |

Note that we did not listed every Qualcomm and Exynos-based devices here.