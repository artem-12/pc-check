# PC-check 1.6 — GPU, VRAM & RAM diagnostics and a used-PC check

One file `PC-check.exe` for Windows 10/11 x64: stress tests for NVIDIA graphics cards (Pascal → Blackwell) and video memory, DDR3–DDR5 RAM tests, and a quick used-PC screen — battery, drive SMART, devices. The full-check verdict: **GOOD / NEGOTIATE / DO NOT BUY**.

Russian version: [README.ru.md](README.ru.md)

![PC-check main window](docs/hero.png)

Version history: the [Releases](https://github.com/artem-12/pc-check/releases) section. The program is not published in this repository — delivery is through payment; releases contain only change notes, size and checksums.

## Screens

| Shot | What you see |
|---|---|
| ![Main window (EN)](docs/screenshots/01-main-en.png) | ![RAM: module list (EN)](docs/screenshots/02-ram-en.png) |
| ![RAM: module list (RU)](docs/screenshots/03-ram-ru.png) | ![Main window (RU)](docs/screenshots/04-main-ru.png) |

The language is switched with the **EN/RU** button in the top-right corner — the whole interface changes instantly. The screenshots show the GPU tab: graphics card list, test settings and the log.

## Graphics cards & video memory (the "GPU & VRAM" tab)

- Automatically finds all NVIDIA cards (one or several): name, generation, VRAM size, driver version. Generations Pascal → Turing → Ampere → Ada → Hopper → Blackwell.
- A quick ~10 s test or a stress test with configurable duration and VRAM cycles; multiple cards are tested sequentially.
- GPU stress: sustained FP+INT load with monitoring of temperatures, clocks, power draw, utilization and throttling reasons.
- VRAM bandwidth (read/write, GB/s) against a built-in reference database of factory specifications (~48 models).
- VRAM integrity: multi-pass pattern write/read; faulty words are grouped into regions ("bad banks").
- Physical degradation: retired pages, ECC counters (corrected/uncorrected); "remaining lifespan" estimate (0–100).
- Reports: `gpustest_report_<date>.txt` and `gpustest_samples.csv` (monitoring samples 4 times per second).

## System memory (the "RAM (DDR4–DDR5)" and "RAM DDR3" tabs)

- Every module automatically: slot, type, size, frequency, ECC support; pick specific DIMMs with checkboxes.
- Manufacturer from SMBIOS; when unavailable — an honest heuristic by part number (G.SKILL, Kingston, Corsair, Samsung, SK hynix, Micron, Crucial, ADATA/XPG, TEAMGROUP, Patriot), marked "by part number".
- WHEA hardware memory error counter from the Windows system event log.
- Stability test: configurable allocation size and pass count; patterns — address, 0x00, 0xFF, 0x55/0xAA, random; "Deep" mode — walking bits. Errors are counted, faulty regions grouped.

## Quick used-PC screen (the "PC check" tab)

- **Battery**: wear percentage and cycle count (from the Windows registry); "ok" / "negotiate" verdict.
- **Drive (SMART)**: model, size, health, SMART predict failure, power-on hours and remaining life, cycle count — from Windows reliability counters (Storage WMI).
- **Devices**: camera, keyboard, USB, network/Wi-Fi, sound, monitor, mouse — counters with "ok" / "missing" verdicts.
- **"Full PC check"** — everything with one button; the "GOOD / NEGOTIATE / DO NOT BUY" verdict goes to the log and the status line.

## Installation and requirements

1. Unzip the archive to any folder — no installation needed.
2. Run `PC-check.exe`: the built-in engine unpacks itself into `%TEMP%\GPUTest`.
3. Tests run in the background: live log, status and a "Stop" button.

- Windows 10/11, 64-bit; an NVIDIA Pascal or newer card for the GPU tab.
- No third-party libraries: everything is built into a single executable.
- The archive contains: `PC-check.exe`, the `PC-check.ico` icon, RU and EN descriptions.
- Verify the archive: [CHECKSUMS.txt](CHECKSUMS.txt) — SHA-256 of the archive and of both files inside it.

## Honest boundaries

- The GPU "remaining lifespan" is an estimate from thermal history, throttling and driver counters — not a guarantee.
- The "by part number" manufacturer guess is a heuristic and may miss unusual part numbers.
- The "GOOD / NEGOTIATE / DO NOT BUY" verdict is a recommendation assembled from the collected statistics — the decision is yours; stress tests load the system hard, so a weak power supply is worth keeping in mind.

## License

[LICENSE.md](LICENSE.md) — MIT: use, copy and redistribute; "as is", without warranties.

## Support

Launch problems, odd test results or report questions — open an Issue: attach `gputest.log` and the program's status line; they describe every step of a test.

[Buy for 500 ₽](https://dobrofile.ru/?s=3b7ee8daa)
