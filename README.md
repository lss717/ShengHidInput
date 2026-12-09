# ShengHidInput

sheng touch input through IOHIDDevice.

used by the sheng touch path.

Build and interface details: [documentation](https://unixnu.com/drivers/sheng-hid-input). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).

The legacy builder is limited to arm64 iOS 17 / IOHIDFamily 2031.120.4.
For arm64e source-interface compilation, use UniXNU's
`scripts/build-sheng-source-drivers.py`. It selects `IOHIDDevice.h`, uses the
report-type enum and omits the legacy virtual-table edge-event patch.
The generated report distinguishes compilation from family linking and device
qualification; HID startup and edge gestures remain pending.
See the [migration procedure](https://unixnu.com/porting/migration#source-drivers).

The touch producer reads the RMI4 F12 Control8 maxima and publishes them beside
the raw finger set; the HID layer normalizes against those live maxima instead
of assuming another controller's 30480x20320 range. `cheeseburger-touch-transform`
is a bit mask (`1=invert X`, `2=invert Y`, `4=swap axes`). The default is `3`,
matching the OP5 Windows INF (`InvertXAxis=1`, `InvertYAxis=1`, `SwapAxes=0`);
the S3320/S3508 manufacturer branch in the shipped Android driver is documented
and can be overridden if the panel revision differs. The bounded `TOUCH19`
event-6 row records the latest raw pair, transformed pair and active mask.
