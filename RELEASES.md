# FSLight 1.0.2

**Windows x64** · **FSLight-1.0.2-win-x64.zip**

This first public release brings cockpit-controlled backlighting to RTRHobby
A32X trim wheels in MSFS 2024. FSLight detects all four supported FSLabs
A321 variants, follows the MAIN PNL & PED INTEG LT knob and returns control
to TrimWheelControl when you leave the flight. You can start it in the
system tray automatically when you sign in to Windows.

Download **FSLight-1.0.2-win-x64.zip** under **Assets** and verify it
against the accompanying SHA-256 file. The application is unsigned and
requires administrator rights. See the [setup guide](README-EN.md) and
[freeware terms](FREEWARE.md) before installation.

### Changes since 1.0.1

This update addresses a suspected cause of crashes while MSFS 2024 starts.
FSLight keeps the SimConnect library loaded while waiting for the simulator
and reuses it when reconnecting. Automatic startup and LED settings are unchanged.

Exit FSLight before replacing the EXE. Keep the same installation path
to retain the 1.0.1 startup task. Restart FSLight after an MSFS update
or a change of simulator installation.

## FSLight 1.0.1

**Windows x64** · **FSLight-1.0.1-win-x64.zip**

FSLight now requests administrator rights on launch. No Compatibility
override is needed. **Start with Windows** creates a Task Scheduler
entry for your user account with a 15-second sign-in delay. The tray option is independent.

To upgrade in place, exit 1.0.0, replace FSLight.exe at the same path
and launch it manually once. If automatic startup was enabled, FSLight
verifies the new task before removing the old Run entry. Check the
startup checkbox and test at the next sign-in. If moving to a different
folder, disable startup in the old copy before switching.

## FSLight 1.0.0

**Windows x64** · **FSLight-1.0.0-win-x64.zip**

This release brings automatic FSLabs A321 detection, flight-aware
backlight control, a dashboard with confirmed LED readings and optional
startup at Windows sign-in. FSLight finds SimConnect in the running
MSFS 2024 installation and can live in its own folder.

### Upgrading from 0.7 or 0.8

Disable **Start with Windows** in the old copy if available and enabled.
Choose **Exit** from its tray menu. Extract the new ZIP and start
**FSLight.exe**. Update any shortcuts and enable automatic startup in
the new copy if desired. A previous valid Maximum LED setting is retained.
The default for new users is 50.

### Compatibility

Use the English TrimWheelControl 2.1.0-Beta panel with the GA profile.
The internal simulator library may change after a simulator update.
The LED reading confirms the TrimWheelControl display. Physical brightness
must be checked visually. Steam discovery has been tested with simulated
library files. Live Steam verification is pending.
