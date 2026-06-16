# Installation Guide

## Quick Start

1. **Download the mod** from the repository
2. **Navigate** to your S.T.A.L.K.E.R. Anomaly installation folder
3. **Extract** to `gamedata/scripts/`
4. **Launch** S.T.A.L.K.E.R. Anomaly
5. **Open MCM** (Escape > Mod Configuration > EFP Gear Transfer Tool)

## Step-by-Step Installation

### Windows

```
C:\Program Files (x86)\S.T.A.L.K.E.R. Anomaly\
├── gamedata/
│   ├── scripts/
│   │   └── item_transfer_mcm.script   <- Place here
```

1. Locate your Anomaly installation directory
2. Navigate to `gamedata/scripts/`
3. Copy `item_transfer_mcm.script` into this folder
4. Launch the game

### Linux / Mac

```
~/.steam/steamapps/common/S.T.A.L.K.E.R. Anomaly/
├── gamedata/
│   ├── scripts/
│   │   └── item_transfer_mcm.script   <- Place here
```

Same process as Windows, just with Linux/Mac paths.

## Verify Installation

1. **Launch S.T.A.L.K.E.R. Anomaly**
2. **Open the game console** by pressing `~` (tilde key)
3. **Look for this message:**
   ```
   [EFP] Script initialized successfully
   [EFP] Export path: ...
   ```
4. If you see this, **installation is successful!**

## Uninstallation

1. **Delete** `item_transfer_mcm.script` from `gamedata/scripts/`
2. **Delete** export file (optional):
   - Windows: `%APPDATA%/S.T.A.L.K.E.R. Anomaly/exported_gear.txt`
   - Linux/Mac: `~/.S.T.A.L.K.E.R. Anomaly/exported_gear.txt`
3. **Relaunch** the game

## Requirements

### Mandatory
- ✅ S.T.A.L.K.E.R. Anomaly (any recent version)
- ✅ MCM Mod (Mod Configuration Menu)

### Optional
- Anomaly mod framework (usually pre-installed)
- Any inventory/gear mods (compatible)

## Troubleshooting Installation

### Script doesn't appear in MCM?

**Solution:**
1. Verify the file is named exactly: `item_transfer_mcm.script`
2. Check it's in the correct folder: `gamedata/scripts/`
3. Restart the game completely
4. Check console for errors: `~`

### MCM Menu not working?

**Solution:**
1. Make sure MCM mod is installed
2. Open console and check for MCM errors
3. Verify your Anomaly version is up-to-date

### Path errors in console?

**Solution:**
1. The mod auto-creates directories, but if you see path errors:
   - **Windows:** Ensure `%APPDATA%` is accessible
   - **Linux/Mac:** Create `~/.S.T.A.L.K.E.R. Anomaly/` manually
2. Restart the game

## Getting Help

If you encounter issues:
1. **Check the console** (`~` key) for error messages
2. **Read the README.md** for troubleshooting section
3. **Verify MCM is working** (open any MCM menu)
4. **Check file permissions** on gamedata folder
