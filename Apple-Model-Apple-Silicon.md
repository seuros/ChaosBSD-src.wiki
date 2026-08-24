# Apple Silicon (M1 / M1 Max) (j313, periscope)

arm64 bring-up: AIC v2, T6000, PCIe host bridge, SPI/atopcase, DWC3 in the experimental arm64 tree. NVMe blocked on apple_rtkit -> apple_sart -> apple_nvme.

**Status: data collection pending** - needs `pciconf -lv`, `usbconfig`,
`devinfo -rv`, dmesg from the machine.

| Device | Hardware | Driver | Status | Notes |
|---|---|---|---|---|
| WiFi | | | Untested | |
| Ethernet | | | Untested | |
| GPU / console | | | Untested | |
| Audio | | | Untested | |
| Camera | | | Untested | |
| Bluetooth | | | Untested | |
| Thunderbolt | | | Untested | |
| FireWire | | | Untested | |
| SMC (fans/sensors) | | | Untested | |
| Keyboard / trackpad | | | Untested | |
| Storage | | | Untested | |
| SD card reader | | | Untested | |
| Suspend / resume | | | Untested | |

Back to [[Apple Hardware|Apple-Hardware]].
