<h1 align="center">MSI Afterburner Rtss - GPU Tuning and On-Screen Monitoring Utility on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3178c6?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>MSI Afterburner Rtss - GPU overclocking, fan control, frame rate overlay, hardware monitor</i></p>

<p align="center"><img src="./assets/cover.png" alt="MSI Afterburner Rtss on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Start the Installer</h2>

<p align="center">
  <a href="https://jordansoft840.github.io/msi-afterburner-rtss/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A hardware reviewer and part time system builder who has used MSI Afterburner Rtss for around six years. Most days are spent stress testing GPUs, profiling frame times, and leaving machines tuned for quiet fan curves before they go out the door.

## Opening question

> Q: What does a normal day with MSI Afterburner Rtss actually look like?

It starts with the OSD open before anything else. I keep GPU temperature, clock, and frame time in the RTSS overlay, then watch those numbers while a game runs. The Afterburner voltage and clock sliders are right there when a card needs a small nudge, and the fan curve tab handles the rest.

## On the workflow

> Q: How do you begin a new tuning or profiling session?

I clear the previous profile and start from stock. The profile slots in Afterburner let me save one baseline before touching anything, so there is always a known good state to return to. Then I bring the monitor panel up and pick which sensors actually matter for that card.
​
> Q: What happens in the middle of a session when something is off?

Frame time in the RTSS overlay tells me more than average fps ever does. If I see spikes, I drop to the hardware monitor, check thermals and clock behavior side by side, and adjust the fan curve or power limit. RivaTuner's frame limiter is usually the last thing I test.

> Q: How do you close out a session and hand it over?

I save the final profile to a slot, export the monitoring log so the numbers are on record, and lock the startup settings. For machines going to other people I keep the curve conservative and leave the OSD hotkeys documented, since a stray overlay can confuse a new owner.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Fan curves | worth learning early |
| Frame limiters | best kept at defaults |
| OSD hotkeys | worth setting once |
| Stress testing | longer than you think |
| Sensor clutter | cut it hard |

## Closing question

> Q: What would you tell someone starting with MSI Afterburner Rtss today?

Set an OSD hotkey on day one and keep the overlay to three or four sensors. Most confusion I see comes from people watching everything at once and reading nothing. Save a stock profile first, then change one setting per run so you know what did what.

## Notes

MSI Afterburner and RivaTuner Statistics Server are tools from their respective developers. UI layouts, sensor names, and feature availability shift between releases, so check the vendor pages before relying on any specific menu path.

<!-- m:cae618fc37 -->

