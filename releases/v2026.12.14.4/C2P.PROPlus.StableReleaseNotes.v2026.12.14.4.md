## Stable v2026.12.14.4 — Installation progress

The standalone installer now keeps its window responsive during installation. Progress advances as files are extracted, checked, backed up, replaced and verified. The bar reaches 100% only on success.

### Existing installations

The in-app update installs the application only. To receive the progress fix, an administrator must install the separate Windows x64 updater component once. The standard package deliberately protects updater-owned files.

1. Close PROPlus and its updater. Back up the four existing Call2Prayer.PROPlus.Updater.* files outside the application folder.
2. Download C2P.PROPlus.Updater.v2026.12.14.4.win-x64.zip from this release and verify its SHA-256.
3. Extract the executable, DLL, deps.json and runtimeconfig.json together beside Call2Prayer.PROPlus.exe, replacing the corresponding four files. This component uses the installed PROPlus runtime.
4. Reopen PROPlus and select Stable. Install the application update if offered. To revert the component, close both programs and restore all four backup files together.

Sites that already installed the Preview 2026.12.14.3 component have the same progress correction. Install the Stable component to align the updater version.

[Download the Stable updater component](https://github.com/LCA-C2PDev/C2P.PROPlus.Release.Updates/releases/download/v2026.12.14.4/C2P.PROPlus.Updater.v2026.12.14.4.win-x64.zip)

Updater SHA-256: 59B968025DCBF658AFEDA6C2061EEA6A7E06FBB6110F670817CB4743E02C47EC

Application SHA-256: AA80CCA62B893A873AC184628A9EFF282BEA7B9FB14CB1CB0955F5D5E2E27E1E
