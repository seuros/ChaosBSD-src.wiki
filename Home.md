# ChaosBSD

**A Driver Proving Ground**

ChaosBSD tracks FreeBSD 16-CURRENT and periodically resets to it, then re-applies the ChaosBSD patch set.

This is not a distro. Think of it as a collaborative GIST for driver bring-up: fast merges, fast testing, disposable history.

---

## Why ChaosBSD Exists

**Drivers are hard.**

You need to handle the whole cycle: attach, probe, interrupts, DMA, locking, suspend, resume, detach, error recovery, stress testing. A driver isn't done when it compiles—it's done when it survives real hardware under real conditions.

FreeBSD -CURRENT accepts drivers that *behave*. That's the right policy for a production-quality OS.

But what about drivers that *work*?

- A WiFi driver that attaches but doesn't scan
- A 40GbE NIC that maxes out at 100Mb
- A GPU that handles FullHD on one HDMI but not 8K on five outputs

These represent **progress**. Real reverse engineering. Real analysis of other OS codebases. Real packet sniffing. Real hardware probing.

FreeBSD -CURRENT will never accept them. Nor should it.

**ChaosBSD will.**

---

## The Philosophy

**If it works, it gets merged.**

Not "if it's complete." Not "if it handles every edge case." If it demonstrates forward progress on a driver, it belongs here.

Other contributors can fill in the gaps:
- You got attach working? Someone else handles detach.
- Scanning works? Someone else adds WPA3.
- Basic display output? Someone else tackles multi-monitor.

**Contributions can be small.** A single fix. A single quirk. One PCI ID tested. One firmware version validated. Every bit counts.

When a driver graduates to FreeBSD, the upstream diff includes **co-authorship from everyone involved**. Your one-line quirk fix gets credited alongside the initial implementation, even if local history was reset.

This is collaborative driver development. Incremental. Messy. Real.

---

## Why Testing Matters

FreeBSD powers infrastructure, government systems, medical devices, and appliances like OPNsense. Every driver must be correct. "It works on my machine" is not acceptable.

**PCI devices** have vendor/device ID tables. Each entry represents hardware that needs testing by someone who owns it. A driver might list 50 PCI IDs—each one needs real-world validation.

**USB devices** have revisions. The same chipset from different manufacturing runs may need quirks. You cannot claim "FreeBSD supports chipset X" without testing the actual revisions in the wild.

**Firmware dependencies** are brutal. Intel NICs require exact firmware versions. The ABI changes between releases. A driver tested with firmware v1.2 may break silently with v1.3.

ChaosBSD lets contributors test their specific hardware, document what works, and expose what doesn't—before it reaches production systems.

---

## Supported Architectures

ChaosBSD targets **amd64** and **arm64**.

As this effort grows, other maintainers can take ownership of additional architectures (RISC-V and others).

This isn't ideology. It's pragmatism. Drivers must be tested on real hardware by people who know the architecture. Untested drivers are worse than no drivers.

---

## GPL and Firmware Blobs

FreeBSD will not take GPL code in base. That's the right policy for a BSD-licensed OS.

**ChaosBSD is a testing ground.**

GPL-licensed drivers can live here during bring-up to get hardware working. Once stable, they get extracted into a port (out-of-tree kernel module) before upstreaming. Working directly on a port adds friction—build system complexity, version skew, separate repositories. ChaosBSD adds chaos, not friction.

Firmware blobs are allowed for testing and will be merged, but **must** be documented:

- **Source** — where it came from
- **License** — or explicit acknowledgment of none

No unmarked binaries. Ever.

---

## What Gets Upstreamed

When a driver is **complete**—tested on hardware, stress-tested, handles the full lifecycle—it graduates to FreeBSD. GPL portions are extracted into ports first.

Success is measured by how much code we delete after upstreaming.

*(I already upstreamed WiFi driver fixes to FreeBSD mainline. This process works.)*

---

## Driver Requirements

To merge into ChaosBSD:

1. **Compiles** against FreeBSD 16-CURRENT
2. **Attaches** to real hardware
3. **Does something useful** (even if limited)
4. **Doesn't panic** under normal use

To graduate to FreeBSD:

1. Full lifecycle: attach, detach, suspend, resume
2. Tested on actual hardware (specific PCI IDs, USB revisions, firmware versions)
3. Passes stress tests
4. Feature-complete for advertised capabilities
5. Code is clean, documented, justified

---

## "There's FreeBSD -CURRENT for that"

No.

-CURRENT is for drivers that behave. Not "I found a way to attach WiFi but it doesn't scan." Not "the NIC negotiates 40Gb but transfers at 100Mb." Not "it works until you close the lid."

Those drivers have nowhere to go. They rot in personal branches. The work gets lost.

ChaosBSD is where that work lives, gets tested, and grows into something upstream-worthy.

---

## The Time Paradox

This repository periodically resets to FreeBSD 16-CURRENT, then restores the chaotic state.

This keeps cherry-picking simple. History is disposable: it may be rewritten, squashed, or vanished entirely.

**FreeBSD is upstream. Always.** ChaosBSD cherry-picks *from* FreeBSD, never the reverse.

---

## Workflow

After each reset:

- Restore our README
- Re-delete CONTRIBUTORS and any files that might trigger upstream pings
- Remove circus

When the unstable branch (default) is updated, my local Gitea instance triggers a build: it builds world, installs it, and reboots. If the build fails or the system crashes, the commit is reverted.

---

## Pages

- [[Apple Hardware|Apple-Hardware]] — models, drivers, FreeBSD wiki staging
- [[Driver Development Guide]]
- [[Hardware Compatibility]]
- [[Contributing]]
- [[FAQ]]
