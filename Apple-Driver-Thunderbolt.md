# Thunderbolt

**Upstream status: yes, in active development.** FreeBSD main has
thunderbolt(4) under `sys/dev/thunderbolt/` (NHI, firmware connection
manager, router config, ACPI PCIe bridge glue). USB4 code was imported
2025-09-27 (2ed9833791f2) and controller reset support landed after that.
The driver is young; treat everything here as moving.

Older web sources still claim FreeBSD has no Thunderbolt driver. They are
out of date, trust the tree.

## Stack

```mermaid
flowchart TD
    ACPI["tb_acpi_pcib<br/>ACPI PCIe bridge glue"] --> PCIB
    NHI["nhi(4)<br/>Native Host Interface, PCI function"] --> HCM
    HCM["hcm<br/>Host Connection Manager"] --> R["router config space<br/>read/write, enumeration"]
    R --> FW["Firmware CM<br/>(Apple Intel Macs run this mode)"]
    PCIB["PCIe tunnels"] --> DEV["Hotplugged devices"]
    FW --> PCIB

    style NHI fill:#1a4a7a,color:#fff
    style FW fill:#1a7a3a,color:#fff
```

On every Intel Mac tested so far, the controller runs the **firmware connection
manager**: the Thunderbolt firmware enumerates the fabric and the OS mostly
observes. Software CM (the Linux/Apple Silicon model) is future work.

## Controller generations on Apple hardware

| Controller | TB gen | Seen in fleet | Status |
|---|---|---|---|
| Light Ridge (8086:1513) | TB1, 4 channel | iMac12,2 (anvil) | FW CM comes up, verified |
| Cactus Ridge | TB1 | Macmini6,2 (ember) | FW CM comes up, verified |
| Falcon Ridge | TB2 | MacBookPro11,5 (voyager) | test target |
| Alpine / Titan Ridge | TB3 | T2 machines | untested |

## Hard-won operational notes

- **Load the driver at boot.** Use `nextboot` or loader.conf, never a late
  `kldload`. Loading late reads firmware status as `0xdeadbeaf` and the
  fabric looks dead. That value is an artifact of late attach, not a bricked
  controller. A reboot with boot-time load recovers it.
- A proper `device_shutdown` handler matters on Apple firmware: without it,
  a reboot can hang at the Apple logo for around 7 minutes waiting on the
  controller. With it, reboots take under 90 seconds.
- Host-to-host **XDomain** networking has been demonstrated on the firmware
  CM in ChaosBSD testing (anvil to ember cable). Upstream XDomain state
  needs verification before claiming it on the FreeBSD wiki.

## History

Scott Long laid out the design space at
[BSDCan 2020](https://papers.freebsd.org/2020/bsdcan/long-thunderbolt_on_freebsd/):
security modes, bandwidth management, and the dependency on solid PCIe
hotplug. That talk is still the best background read.

Back to [[Apple Hardware|Apple-Hardware]].
