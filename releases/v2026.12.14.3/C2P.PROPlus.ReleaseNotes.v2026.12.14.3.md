## PROPlus 2026.12.14.3 Preview — installation progress test

The application ZIP is a version-only update. Ordinary packages exclude the standalone updater. The separate Windows x64 updater now runs installation work off the UI thread and reports progress as files are processed.

### Development PC test from 2026.12.14.2

1. Close PROPlus and its updater. Back up the four Call2Prayer.PROPlus.Updater.* files from the application installation folder to a separate folder.
2. Download C2P.PROPlus.Updater.v2026.12.14.3.win-x64.zip and verify its SHA-256. Extract the four files into the application folder beside Call2Prayer.PROPlus.exe, replacing their previous versions. This component depends on the installed app runtime.
3. Reopen PROPlus, select Preview, download and install 2026.12.14.3. Watch the small installation window during extraction, backup, replacement and verification. Confirm restart and the installed version.
4. If the component needs to be reverted, close both programs and restore the four backed-up updater files together.

Updater component SHA-256: 0C1349110A65C9A9379B1D20543A06790F6389E358AC7053FDA985FB49786A7B

Application ZIP SHA-256: 806D74EFFD940B38C8E0BC75791546DC00A097D8DF3C92D8E86295E52A6AE5CF
