# FSLight

[![Version 1.0.2](https://img.shields.io/badge/version-1.0.2-087f6b)](RELEASES.md)
![Windows x64](https://img.shields.io/badge/Windows-x64-0969da)
[![Freeware for personal use](https://img.shields.io/badge/freeware-personal_use-526173)](FREEWARE.md)

FSLight makes the backlight on RTRHobby A32X motorized trim wheels follow
the **MAIN PNL & PED INTEG LT** knob in the FSLabs A321 for Microsoft
Flight Simulator 2024. TrimWheelControl continues to handle wheel movement.

[![Download FSLight 1.0.2 for Windows x64 (ZIP)](https://img.shields.io/badge/Download_FSLight_1.0.2-Windows_x64_ZIP-087f6b?style=for-the-badge)](https://github.com/mishaikin/FSLight/releases/download/v1.0.2/FSLight-1.0.2-win-x64.zip)

[SHA-256 checksum](https://github.com/mishaikin/FSLight/releases/download/v1.0.2/FSLight-1.0.2-win-x64.zip.sha256) · [English instructions](README-EN.md) · [Инструкции на български](README-BG.md)

![Active sync on the FSLabs A321-SL IAE with INTEG 106 and LED 8 of 20 confirmed by TrimWheelControl](images/active.png)

<details>
<summary>What happens when you pause or leave a flight?</summary>

| Flight paused | Waiting for flight |
| --- | --- |
| ![Paused with LED held at 8](images/paused.png) | ![Waiting with TrimWheelControl released](images/waiting.png) |
| FSLight holds the last brightness until you resume. | Back in the main menu, FSLight releases control even if the aircraft name is still visible. |

</details>

## Get started

1. Open [Releases](https://github.com/mishaikin/FSLight/releases/tag/v1.0.2) and download **FSLight-1.0.2-win-x64.zip** under
   **Assets**. GitHub's automatic source archives contain documentation only.
2. Extract the ZIP to a permanent folder writable only by trusted administrators.
   Keep the original TrimWheelControl
   installation intact. No additional DLL, SDK or firmware change is required.
3. Use TrimWheelControl 2.1.0-Beta in English with **Flight Bus Dashboard**
   open and **MSFS General Aviation (GA)** manually locked.
4. Run **FSLight.exe**. It requires administrator rights. Check the source
   of the unsigned EXE before approving any Windows prompt. Click its tray icon.
   Start a flight and turn the cockpit knob to check the backlight.

## What it does

- Detects the FSLabs A321 CFM and IAE, with or without Sharklets.
- Waits for MSFS, reconnects after restart and holds brightness during an ESC pause.
- Returns control to TrimWheelControl when you leave a flight. If FSLight
  disabled Real-time sync, it attempts to restore the previous setting.
- Remembers your brightness limit and tray preference. Starting at Windows
  sign-in is optional and uses Task Scheduler with highest privileges.

The simulator must expose a compatible SimConnect_internal.dll. Detection
supports Microsoft Store/Xbox and Steam layouts. Live Steam testing is pending.
Other aircraft and TrimWheelControl versions are unverified.

## Distribution

The application is unsigned. Use the official release asset and compare its
SHA-256 with the published checksum. The source code is private.
See [Freeware terms](FREEWARE.md) and [Release notes](RELEASES.md).

Independent community software for desktop simulation only. No affiliation
with or endorsement by Microsoft, Flight Sim Labs, Airbus or RTRHobby.
