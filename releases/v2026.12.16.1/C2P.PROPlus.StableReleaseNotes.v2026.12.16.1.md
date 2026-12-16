## Stable v2026.12.16.1 — Activation recovery

On installations with the activation helper and a saved pending package, PROPlus offers the technician another chance to finish activation at startup. An already registered key skips the prompt. The updater does not install the activation helper.

Startup also schedules a second cleanup pass for temporary activation files. Routine license renewals still use the replacement LICENSE.c2pl file.

The application update preserves the installed updater. To refresh the updater separately, close PROPlus and its updater, verify C2P.PROPlus.Updater.v2026.12.16.1.win-x64.zip against the validation report and extract its four files into the application directory.

### Revised download

**Settings → About → Learn more** now opens [Call2Prayer](https://call2prayer.ae/en/). The version is unchanged. Sites already running 2026.12.16.1 will not receive a new version notification for this correction.
