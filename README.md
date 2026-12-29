<p align="center"><img src="img/en/antet.svg" width="880" alt="PulsWatt: See what your PC draws, what it costs, and what slows it down."></p>

<p align="center"><b>English</b> · <a href="README.de.md">Deutsch</a> · <a href="README.ro.md">Română</a></p>

<p align="center"><a href="https://apps.microsoft.com/detail/9PFV5342G3XX"><img src="img/en/descarca.svg" height="52" alt="Get it from the Microsoft Store"></a> <a href="https://pulswatt.pages.dev/donate"><img src="img/en/doneaza.svg" height="52" alt="Donate"></a><br><sub>Free, signed by Microsoft · Version 0.9.1 beta</sub></p>

**See what your PC draws, what it costs, and what slows it down.** PulsWatt is a free Windows app that puts power, electricity cost, temperatures, game performance, internet and PC health in one place, in plain language.

<p align="center"><a href="https://pulswatt.pages.dev/video/pulswatt-en.mp4"><img src="img/clip-en.webp" width="880" alt="PulsWatt in 48 seconds"></a><br><sub><a href="https://pulswatt.pages.dev/video/pulswatt-en.mp4">▶ PulsWatt in 48 seconds</a></sub></p>

## What it solves

| Question | Where PulsWatt answers it |
|---|---|
| What does my PC cost me each month? | History: cost per day and month, an estimate for the whole month, and how much of it is gaming. |
| Why did my game stutter last night? | Reports: every session is saved with its stutters, what limited the FPS and which program got in the way. |
| Is this temperature normal? | Home: compared with the limit of your own processor and graphics card model. |
| What changed since it last ran well? | Timeline: temperatures, games, Windows errors, driver changes and outages on one axis. |
| Is it my router or my provider? | Internet: each outage, with when it happened and where the connection broke. |
| When will my drive be full? | System: which folders grow and an estimated date. |

## Why did the game stutter?

<p align="center"><img src="img/en/sacadare.svg" width="880" alt="At 19:37 one frame took 150 ms. The report finds the pattern. Close it and play again. And you know what it cost"></p>

## Three examples

**An evening of gaming.** The PC draws 360 W on average for 1 h 47 min. At $0.18/kWh the session costs $0.116. The report shows an average of 84 FPS, a 1% low of 38, and that Blender was using 31% of the processor in the background.

**A PC left on for nothing.** 19 hours in a week with nobody at it, no game, no video and no work running. PulsWatt shows the hours and the cost, so you can decide whether to let it sleep.

**Something changed.** At idle the processor and graphics card draw 54 W instead of the usual 32 W. The Home page tells you and points to Programs, where you can see what is running.

## A look inside

### Home

Power now, split by component, the cost, and a short list of what deserves attention.

![Home](img/en/acasa.webp)

### Gaming

FPS, 1% and 0.1% low, frame times, stutters and what limits the FPS, without touching the game.

![Gaming](img/en/gaming.webp)

### Reports

After each game: what was measured, the likely cause, what to do, and how to check that it worked.

![Reports](img/en/raport.webp)

### History

Cost per day and month, power and temperatures over 24 hours, and wear over time.

![History](img/en/istoric.webp)

### Timeline

Everything that happened, on one axis. Click a moment to zoom in.

![Timeline](img/en/cronologie.webp)

### AI analysis (optional)

Reads all the measurements and explains them. You can ask questions or set an alert in your own words.

![AI analysis (optional)](img/en/ai.webp)

*Screenshots use sample data.*

Also included: a widget in three sizes with ready-made presets, alerts, a sensor recorder, a speed test, a page for your phone on the home network and a weekly report. You decide what happens to each recommendation, and anything you ignore can be brought back from the Archive. Ten themes, a short tour on first start, and English, German and Romanian.

## One app instead of many

<p align="center"><img src="img/en/programe.svg" width="880" alt="Nine kinds of tools, one window"></p>

PulsWatt covers the everyday monitoring part of these programs. It does not replace everything they do.

| Instead of opening | For | In PulsWatt | Not covered |
|---|---|---|---|
| Task Manager | what uses the PC | Programs, with watts per program (estimated) | services, users |
| HWiNFO, HWMonitor | sensors | Sensors, with minimum, average, maximum and recording | reads them through LibreHardwareMonitor |
| MSI Afterburner with RTSS | on-screen FPS and temperatures | Widget and Gaming | overclocking, fan curves, exclusive fullscreen |
| CapFrameX | frame analysis | Reports and FPS test | some expert metrics |
| CrystalDiskInfo | SSD health | System | raw S.M.A.R.T. table |
| GlassWire | traffic per program | Internet | firewall |
| WinDirStat, TreeSize | large folders | System | detailed file map |
| Event Viewer | crashes and errors | System and Timeline, explained | all other logs |
| A spreadsheet for the bill | electricity cost | History | a certified meter |

## Works with Intel, AMD and NVIDIA

FPS, stutters, programs, internet and history work the same on every PC. The rest depends on your processor and graphics card.

| Processor | AMD Ryzen | Intel Core |
|---|---|---|
| Load, in total and per program | ✓ read directly | ✓ read directly |
| Power, temperature, clock speed | ✓ with LibreHardwareMonitor | ✓ with LibreHardwareMonitor |
| Power without LibreHardwareMonitor | from Windows, if it reports it; otherwise estimated | from Windows, if it reports it; otherwise estimated |
| Tried on | a real PC | simulated |

| Graphics card | NVIDIA GeForce | AMD Radeon | Intel Arc | In the processor |
|---|---|---|---|---|
| FPS, 1% low, stutters | ✓ read directly | ✓ read directly | ✓ read directly | ✓ read directly |
| What limits the FPS | ✓ read directly | ✓ read directly | ✓ read directly | ✓ read directly |
| Load and video memory | ✓ read directly | ✓ read directly | ✓ read directly | ✓ read directly |
| Temperature | ✓ read directly | ✓ read directly | ✓ with LibreHardwareMonitor | read directly on AMD |
| Power | ✓ read directly | ✓ with LibreHardwareMonitor | ✓ with LibreHardwareMonitor | counted with the processor |
| What limits its clock speed | ✓ read directly | – not available | – not available | – not available |
| PC latency, in games with Reflex | NVIDIA App | – not available | – not available | – not available |
| Tried on | a real PC | simulated | simulated | AMD on a real PC, Intel simulated |

- Without LibreHardwareMonitor, the power of an AMD or Intel graphics card is missing. The total and the cost are then lower than in reality, and the app says so.
- A Radeon RX 6000 or older reports only the power of its chip, so the whole card draws more than shown.
- “Simulated” means the app ran with the sensor names LibreHardwareMonitor uses for those parts, not on the parts themselves.

## Requirements

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit.
- About 170 MB on disk. The app uses 120 to 185 MB of memory in the background and 170 to 210 MB with its window open.
- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases), free and separate, for the processor temperature, the fans, the RAM temperature and the power of AMD or Intel graphics cards. Without it PulsWatt still works and tells you what is missing.
- Optional: the NVIDIA App for PC latency on NVIDIA cards, and your own key for the AI analysis.

> So far PulsWatt has run on one real PC, with an AMD Ryzen processor, its built-in Radeon graphics and an NVIDIA GeForce RTX graphics card. Intel processors, separate AMD and Intel graphics cards and laptops were only simulated. That is why this version is a beta.

## Get it

- Only from the Microsoft Store, so you always get the original app.
- Microsoft signs the package, so Windows knows where it comes from.
- The Store also installs the updates.

From a terminal, it still comes from the Store:

```powershell
winget install 9PFV5342G3XX --source msstore
```

> This repository only presents PulsWatt. The source code is not published and there are no installers here: the app comes only from the Microsoft Store.

## Setup, step by step

1. Install PulsWatt from the Microsoft Store. It needs no administrator rights.
2. Download [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases) and run it as administrator.
3. In LibreHardwareMonitor choose Options, Remote Web Server, Run. Keep port 8085. Also turn on Run On Windows Startup.
4. Open PulsWatt, read the license and tick the two boxes. The card “To see everything” on Home shows what is still missing.
5. If the card asks for it, choose Allow, so that Windows lets it read FPS. Then sign out of Windows and sign in again.
6. In Settings, enter your electricity price from the bill and your power supply's wattage and rating.
7. Optional: turn on the AI analysis in Settings and add your own key.

## What data it accesses

<p align="center"><img src="img/en/flux.svg" width="880" alt="What stays on your PC, and what leaves"></p>

There is no account, no telemetry and no advertising. Measurements stay in a folder on your PC.

| Data | What for | Leaves the PC? |
|---|---|---|
| Sensors, load, frame times | power, temperatures, FPS | No |
| Running programs and their network addresses | usage per program | No |
| How much each program sends and receives | traffic; never the content | No |
| Windows error logs | crashes and their likely cause | No |
| Size of folders on your drives | what grows; file contents are not opened | No |
| Exchange rate, only if you use € or $ | from the National Bank of Romania | A plain request, without data about you |
| Speed test, only when you click | Cloudflare server | Test traffic |
| Ping, only if you enter an address | outages and delay | Ping packets to that address |
| AI analysis, off by default | measurements, names of programs, games and large folders | Yes, to the provider you choose; you can see the exact text first |
| Phone page, off by default | shows live values | Only in your home network, unencrypted |

## Good to know

- The total is an estimate. The graphics card and processor are measured; RAM, SSD, cooling and motherboard are calculated. A watt meter can calibrate it.
- It is not a certified meter, so do not use it for billing.
- The widget is not visible over games in exclusive fullscreen. Borderless and windowed work.
- It does not overclock and does not control fans.
- AI can be wrong. Numbers that are not in the measured data are flagged.

## Support PulsWatt

PulsWatt is free. If it is useful to you, a donation helps pay for the time and for testing on other hardware. It unlocks nothing: everyone gets the same app. Payment is made on our Ko-fi page, so your card details never reach us.

<p align="center"><a href="https://pulswatt.pages.dev/donate"><img src="img/en/doneaza.svg" height="52" alt="Donate"></a></p>

## Version · License

The exact version is under the app's name and in Settings, About PulsWatt. Please include it when you report a problem.

Free to use, at home or at work. To share it, send the Microsoft Store link, not the files. All rights reserved. See [license and terms](LICENSE), [privacy](PRIVACY.txt) and [third-party notices](THIRD-PARTY-NOTICES.txt).

[pulswatt.pages.dev](https://pulswatt.pages.dev/?lang=en) · [Contact](https://pulswatt.pages.dev/contact.html?lang=en) · [What's new](CHANGELOG.md)
