# FSLight 1.0.2 setup and controls

FSLight requires administrator rights. Check the source of the unsigned
EXE before approving a Windows prompt. No Compatibility override is needed.
Use a permanent local folder writable only by trusted administrators.
Keep FSLight separate from TrimWheelControl. No DLL or SDK is needed
beside FSLight. Leave TrimWheelControl's own files in place.

Choose **Exit** before extracting the ZIP. Keep the same EXE path to retain
the scheduled task from 1.0.1. For an in-place 1.0.0 upgrade,
keep the same EXE path and launch 1.0.2 manually once. If startup was
enabled, FSLight checks the new task before removing the matching Run
entry. If moving folders, disable startup in the old copy before exiting
and enable it again from the new location. Update shortcuts as needed.

FSLight waits for MSFS 2024 and loads SimConnect_internal.dll from the
running Microsoft Store/Xbox or Steam installation. If detection fails,
check the dashboard message, game files and access permissions. FSLight
retries automatically. For backlight control, keep TrimWheelControl
2.1.0-Beta running in English with Flight Bus Dashboard open and the
MSFS General Aviation (GA) profile locked. Use matching privileges.

Start FSLight.exe before or after MSFS. Check hidden tray icons if needed.
FSLight keeps the SimConnect library loaded across normal simulator restarts.
Restart FSLight after updating MSFS or switching installations.
Click the tray icon to open the dashboard. Hover for status and readings.
Right-click to open the window, toggle automatic sync or exit.

## First flight

Load the FSLabs A321 CFM or IAE, with or without Sharklets, in MSFS 2024.
Enter the cockpit and wait for **Backlight sync active**. Turn **MAIN PNL
& PED INTEG LT** with the mouse. At a limit of 50, expect LED 0 at minimum,
25 halfway and 50 at maximum. Check the actual lights visually.
TrimWheelControl handles wheel movement. No calibration change is required.

Leave the native Real-time sync checkbox alone during operation. ESC holds
the last brightness. Returning to the main menu, changing to an unsupported
aircraft or closing MSFS releases control. Exit FSLight before closing
TrimWheelControl. After a forced exit, check Real-time sync manually.

## Settings

- **INTEG** shows the cockpit input. **LED** shows the value confirmed by
  TrimWheelControl. A dash means no current reading. During a pause,
  **held** identifies the last confirmed value.
- **Maximum LED** accepts 0 through 255 via the slider or number field.
  FSLight keeps the saved MaxLED from earlier versions. If it is missing or
  invalid, 1.0.2 starts at 50. **Reset to 50** saves that value.
- **Enable automatic backlight sync** applies to this session. Turning it
  off releases control and restores Real-time sync if FSLight took it over.
- **Start minimized to tray** is saved for the next launch and defaults
  to on. **Minimize to tray** hides the window while sync continues.
  **Exit** or the window close button ends the session.
- **Start with Windows** is off on a fresh install. Enabling it registers
  a task named `FSLight - <user SID>` in Task Scheduler for the signed-in
  administrator. It waits 15 seconds after sign-in for the tray to load,
  then runs only in that user's interactive session with
  highest privileges. No password is stored. Clear the checkbox to remove
  the task before uninstalling. Check both startup options to start in
  the tray. MSFS and TrimWheelControl start separately.

## Troubleshooting

If startup fails, check Task Scheduler, the EXE path and any older copy.
Use the same account for sign-in and elevation. Verify the checkbox after
upgrading. A disabled task or a different installation can block migration.

If INTEG stays fixed, resume the flight and test the virtual knob.
If LED stays fixed, check the selected profile, the LED limit, matching
privileges and that only one TrimWheelControl panel is open. If LED
changes but the wheels remain dark, check the hardware connection and power.
The executable is unsigned. Use a trusted copy for flight simulation only.
