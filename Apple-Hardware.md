# Apple Hardware on FreeBSD / ChaosBSD

Staging area for the FreeBSD wiki (`wiki.freebsd.org/Laptops/Apple_MacBook`
and future sibling pages). See [[Apple Hardware Plan|Apple-Hardware-Plan]]
for scope, phases, and upstream-porting rules.

Status vocabulary everywhere: **Working / Partial / Broken / Untested / N-A**.

Anything marked **ChaosBSD-only** (kwx WiFi, tb Thunderbolt, apple_bce, kgx…)
does NOT go to the FreeBSD wiki until it lands upstream.

## Models

| Model | Codename | OS state | Page |
|---|---|---|---|
| MacBookPro3,1 | falcon | GENERIC_APPLE | [[Apple-Model-MacBookPro3-1]] |
| MacBookPro9,2 | sextant | GENERIC_APPLE | [[Apple-Model-MacBookPro9-2]] |
| MacBookPro11,1 | skylark | FreeBSD | [[Apple-Model-MacBookPro11-1]] |
| MacBookPro11,5 | voyager | GENERIC_APPLE | [[Apple-Model-MacBookPro11-5]] |
| MacBookPro14,2 (T1) | t1bullshit | FreeBSD | [[Apple-Model-MacBookPro14-2]] |
| MacBook Pro 16,2 (T2) | cipher | GENERIC_APPLE | [[Apple-Model-MacBookPro16-2]] |
| Macmini5,1 | cacodemon | ChaosBSD primary | [[Apple-Model-Macmini5-1]] |
| Macmini6,2 | ember | GENERIC_APPLE | [[Apple-Model-Macmini6-2]] |
| Mac mini 7,1 | flint | GENERIC_APPLE | [[Apple-Model-Macmini7-1]] |
| Mac mini 8,1 (T2) | bastion | GENERIC_APPLE | [[Apple-Model-Macmini8-1]] |
| iMac12,2 | anvil | FreeBSD + DragonFly | [[Apple-Model-iMac12-2]] |
| iMac14,3 | mirage | DragonFly | [[Apple-Model-iMac14-3]] |
| iMac17,1 5K | crucible | GENERIC_APPLE | [[Apple-Model-iMac17-1]] |
| M1 / M1 Max | j313, periscope | arm64 bring-up | [[Apple-Model-Apple-Silicon]] |

## Drivers and Subsystems

| Subsystem | Upstream? | Page |
|---|---|---|
| WiFi | Partial — bwn/ath only; kwx NOT upstream | [[Apple-Driver-WiFi]] |
| Thunderbolt | No — ChaosBSD only | [[Apple-Driver-Thunderbolt]] |
| FireWire | Yes | [[Apple-Driver-FireWire]] |
| Camera (iSight / FaceTime HD) | Mostly | [[Apple-Driver-Camera]] |
| SMC (fans, sensors) | Yes | [[Apple-Driver-SMC]] |
| ACPI (backlight, WoL, RTC) | Partial | [[Apple-Driver-ACPI]] |
| T2 security chip | No — ChaosBSD only | [[Apple-Driver-T2]] |
| Keyboard / trackpad | Yes | [[Apple-Driver-Input]] |
| GPU / console | Via drm-kmod ports | [[Apple-Driver-GPU]] |
| Storage (AHCI, NVMe, SD) | Partial | [[Apple-Driver-Storage]] |
| Ethernet | Yes | [[Apple-Driver-Ethernet]] |
| Audio | Partial | [[Apple-Driver-Audio]] |
| Bluetooth | Partial | [[Apple-Driver-Bluetooth]] |
| Boot / EFI | Config only | [[Apple-Driver-Boot-EFI]] |
| Suspend / resume | Status page | [[Apple-Driver-Suspend-Resume]] |
