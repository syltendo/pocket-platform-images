# Pocket Platform Images — by syltendo

Custom platform images for the Analogue Pocket (openFPGA), created by syltendo.

These images appear in the Pocket's core browser and in tools such as Pocket Sync,
which display the images found in `Platforms/_images/` on the SD card.

## Included platforms

| File | Platform |
|---|---|
| `n64.bin` | Nintendo 64 |
| `gradius.bin` | Gradius |
| `quarth.bin` | Quarth |
| `cdi.bin` | Philips CD-i |
| `gametank.bin` | GameTank |
| `nds.bin` | Nintendo DS |
| `pdc.bin` | Pocket Dream Console |
| `virtualboy.bin` | Virtual Boy |
| `jaguar.bin` | Atari Jaguar |
| `cps3re.bin` | Red Earth (Capcom CPS-3) |
| `cps3sf3.bin` | Street Fighter III: 3rd Strike (Capcom CPS-3) |
| `cps3multi.bin` | Capcom CPS-3 (multi-game core) |
| `stv.bin` | Sega ST-V |
| `salamander.bin` | Salamander / Life Force (Konami) |
| `taitof3.bin` | Taito F3 System |
| `atetris.bin` | Tetris (Atari) |
| `segamodel1.bin` | Sega Model 1 |
| `battletoads.bin` | Battletoads |
| `bomberman.bin` | Bomber Man (Irem) |
| `jtaliens.bin` | Aliens / Thunder Cross / Super Contra (Konami) |
| `nintendovs.bin` | Nintendo VS. System |
| `toaplan1.bin` | Toaplan Version 1 (artwork by dyreschlock) |

## Installation

Copy the `Platforms` folder to the root of your Pocket SD card, merging with the
existing folder. The `.bin` files land in `Platforms/_images/`.

Also available via pupdate's Platform Image Packs (once listed in `image_packs.json`).

## Format

521×165, the standard Analogue Pocket platform-image format
(opacity map for black artwork), created with the Platform Image Creator workflow.

## Credits

- Artwork by Syl (syltendo), except `toaplan1.bin`.
- `toaplan1.bin` (Toaplan Version 1) is the artwork of **dyreschlock**
  (pocket-platform-images, his `toaplan1_c` image), included here with credit
  to its author. Thank you!
- Graphic inspiration: the platform art of **dyreschlock**
  (pocket-platform-images) — the hardware-photo style of these images owes a lot
  to his packs. Thank you!

## License

CC BY 4.0 — see [LICENSE](LICENSE). You are free to share and adapt these images,
as long as you give appropriate credit. Exception: `toaplan1.bin` is dyreschlock's
artwork (see Credits) and is not Syl's to license; credit dyreschlock for it.

## Preview

![Overview of the 22 platform images](overview/overview.png)

The `source/` folder holds the same images as 521×165 PNGs.
