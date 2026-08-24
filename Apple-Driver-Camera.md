# Camera (iSight / FaceTime HD)

**Upstream status: framework yes, driver not yet.** The generic video(4)
capture framework landed in FreeBSD main on 2026-08-09 (9c9428825f4c).
The USB UVC driver (uvideo) that feeds it is still ChaosBSD-only, in review.
Until it lands, stock FreeBSD users capture with webcamd from ports.

Apple built-in cameras span three generations, and they need three
completely different software paths:

```mermaid
flowchart LR
    subgraph G1["2005 to 2008"]
        FW["iSight<br/>FireWire, IIDC protocol"]
    end
    subgraph G2["2008 to 2017"]
        UVC["FaceTime HD<br/>internal USB, standard UVC"]
    end
    subgraph G3["2018 to 2020 (T2)"]
        T2["FaceTime HD behind T2<br/>USB device on apple_bce VHCI"]
    end
    FW --> P1["fwohci(4) + IIDC userland"]
    UVC --> P2["uvideo -> video(4) -> /dev/video0<br/>(or webcamd on stock FreeBSD)"]
    T2 --> P3["apple_bce VHCI enumerates it,<br/>then same UVC path"]

    style P2 fill:#1a7a3a,color:#fff
    style P1 fill:#8a6d1a,color:#fff
    style P3 fill:#8a6d1a,color:#fff
```

## Status per generation

| Generation | Hardware path | Stock FreeBSD | ChaosBSD |
|---|---|---|---|
| FireWire iSight | OHCI + IIDC/DCAM | fwohci(4) attaches; capture needs IIDC userland | same, untested |
| USB FaceTime HD | standard UVC device | webcamd (ports) | uvideo + video(4): working, /dev/video0 verified on iMac17,1 |
| T2 FaceTime HD | USB behind BCE VHCI | VHCI landed 2026-06-14; camera path untested | test target on cipher/bastion |

## The video(4) framework

The framework gives the kernel a native capture stack: video device nodes,
format negotiation, buffer queuing, and a crtc interface, so cameras do not
need a userland USB proxy. What remains for full upstream camera support:

1. uvideo lands upstream (review in progress).
2. T2 machines: confirm the camera enumerates on the apple_bce VHCI and
   that UVC transfers survive the BCE DMA path.
3. FireWire iSight: only worth documenting, the hardware is museum grade.

## Testing checklist (phase 3, per model)

- `usbconfig` shows the camera VID/PID (05ac:xxxx)
- device node appears, formats list, capture one frame
- note resolution and whether the sensor LED behaves

Back to [[Apple Hardware|Apple-Hardware]].
