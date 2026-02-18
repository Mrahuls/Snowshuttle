# Snowshuttle (Windows EXE User Guide)

This repository provides a Windows desktop executable for running Snowshuttle data migration.

## 1) Download / Get the build

Use the packaged folder from release output:

- `Snowshuttle.exe`
- `_internal/` (required runtime files)

> Do **not** move only the `.exe`. Keep the full folder structure together.

---

## 2) Prepare runtime files

Place these files next to `Snowshuttle.exe`:

- `config.json` (user-specific runtime configuration)
- Mapping file (if your flow requires manual mapping input)

Use templates only as a starting point, then fill in your own values.

---

## 3) Launch

Double-click:

- `Snowshuttle.exe`

The app will look for `config.json` in:

1. Same folder as the `.exe`
2. Current working directory

If not found, provide it through the UI.

---

## 4) Basic run flow

1. Open app
2. Load/confirm config
3. Test connection and list source files
4. Review mapping (auto/manual)
5. Start migration
6. Monitor dashboard progress and completion summary

---

## 5) Logs

Application logs are written to writable user-side locations (for example, app folder or user profile log area depending on permissions).

---

## 6) Common issues

### App does not start
- Ensure `_internal` folder is present beside `.exe`.
- Re-extract the full release zip and run again.

### Config not loading
- Ensure file name is exactly `config.json`.
- Ensure valid JSON format.
- Ensure file is beside `.exe` or load it manually in UI.

### No files to migrate
- Verify source path/prefix and credentials in config.
- Confirm source files match expected format/extension.

---

## 7) Distribution checklist

Before sharing with users:

- [ ] Include full `Snowshuttle` folder (not only `.exe`)
- [ ] Include sample/template config separately
- [ ] Provide user-specific `config.json` instructions
- [ ] Validate on a clean Windows machine

---

## 8) Support

For issues, share:

- Screenshot of error
- Runtime `config.json` (mask secrets)
- Log output
- Build version
