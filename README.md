
# Project Title

A brief description of what this project does and who it's for

 MATEO EMUALTOR fast and strong for modest GPUs

> [!WARNING]
> **Experimental software.** Mateo Emulator is an early, in-development
> emulator. Expect incomplete features, visual glitches and varying
> performance. It is shared for testing and community feedback, not as a
> finished product.

Mateo Emulator is a Windows Nintendo Switch 2 emulator forked from
**Lichii build 457** (GPL-3.0-or-later), tuned for laptops and 2–4 GB GPUs.
It keeps Lichii's Spotlight interface, Nextendo online support and Mod Store,
and adds a low-VRAM profile and a violet/pink identity.

Not affiliated with Nintendo. No games, firmware or keys are included.

## What works today
- **Nextendo Network** — online play, friends and presence
- **Built-in Mod Store** — GameBanana mods with previews and one-click install
- **Spotlight UI** — library, in-game bar and performance card
- **Vulkan renderer** — split GPU thread, batched fences, selective downloads
- **Low-VRAM profile** — 2048-texel texture cap, 1792 MiB heap limit,
  8 GiB guest layout, shader warm-up skip
- **Per-game hacks** — opt-in profiles for Tears of the Kingdom,
  Donkey Kong Bananza and Mario Kart World

## Requirements
- Windows 10/11 x64 linux macos andoird
- Vulkan 1.3+ GPU (tested on NVIDIA MX130 2 GB)
- Firmware, keys and games dumped from your own console

## Tested on i7-8650U + MX130 (2 GB)
| Game | Result |
|---|---|
| Super Mario Bros. Wonder | 60 FPS, no issues |
| Tears of the Kingdom | 26–30 FPS, few visual glitches |
| Donkey Kong Bananza | 14–20 FPS |
| Splatoon Raiders | 60fps+Online play working |

## Known limitations
- Experimental: bugs, crashes and incomplete features are expected.
- Windows x64 only; no macOS/Linux builds.
- First shader compilation can take a while.
- Performance varies by GPU and driver.

## License
GPL-3.0-or-later. See LICENSE.txt.