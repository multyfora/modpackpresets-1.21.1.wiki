# Modpack Presets

Modpack Presets lets pack authors define toggleable presets with mod enable/disable, config changes, game settings, and resource/data pack management — all through a JSON config file and an in-game GUI.

---

## Accessing the GUI

A **"Mod Presets"** button is added to the title screen. Click it to open the preset selection screen, then click **Select** on a preset to view its options. Each option has an **Apply** button and a **"⋯"** detail button that shows the full change list.

When an option that toggles mods is applied, a **restart prompt** appears on close (or via the **Restart Game** button).

A **Reload Config** button is available on the preset selection screen to reload the config file without restarting.

---

## Config File

`config/mod_presets.json`

The file is created automatically on first launch with an empty preset list (`{"presets": []}`). No default presets are shipped.

```json
{
  "presets": [
    {
      "name": "Performance",
      "description": "Optimize for low-end hardware",
      "options": [
        {
          "name": "Max FPS",
          "description": "Disables heavy mods and lowers settings",
          "imagePath": "max_fps.png",
          "enableMods": ["sodium", "iris"],
          "disableMods": ["shaders-core"],
          "modConfigs": {
            "sodium": {
              "performance_impact": "MAXIMUM"
            }
          },
          "gameSettings": {
            "renderDistance": "6",
            "entityShadows": "false",
            "gamma": "1.0"
          },
          "enableResourcePacks": ["clean_ui.zip"],
          "disableResourcePacks": ["fancy_pack"],
          "enableDataPacks": ["vanilla"],
          "disableDataPacks": ["trade_cycle"]
        }
      ]
    }
  ]
}
```

---

## Presets

Each entry in `"presets"` is an object with:

| Field         | Type   | Required | Description                              |
|---------------|--------|----------|------------------------------------------|
| `name`        | string | yes      | Display name shown in the GUI            |
| `description` | string | no       | Subtitle shown below the name            |
| `options`     | array  | yes      | List of toggleable options (see below)   |

```json
{
  "name": "My Preset",
  "description": "A short description",
  "options": []
}
```

---

## Options

Each entry in `"options"` is an object. All fields except `name` are optional.

| Field                  | Type   | Description                                |
|------------------------|--------|--------------------------------------------|
| `name`                 | string | Display name                               |
| `description`          | string | Shown below the option name                |
| `imagePath`            | string | Tooltip image filename (see below)         |
| `enableMods`           | array  | Mod IDs to enable (rename `.jar.disabled`) |
| `disableMods`          | array  | Mod IDs to disable (rename `.jar`)         |
| `modConfigs`           | object | Per-mod config overrides                   |
| `gameSettings`         | object | Vanilla game option overrides              |
| `enableResourcePacks`  | array  | Pack names to install and enable           |
| `disableResourcePacks` | array  | Pack names to remove                       |
| `enableDataPacks`      | array  | Data pack names to install                 |
| `disableDataPacks`     | array  | Data pack names to remove                  |

```json
{
  "name": "Low Graphics",
  "description": "Disables shadows and lowers view distance",
  "imagePath": "low_gfx.png",
  "enableMods": [],
  "disableMods": ["sodium-extra"],
  "modConfigs": {},
  "gameSettings": {
    "renderDistance": "6",
    "gamma": "1.0"
  },
  "enableResourcePacks": [],
  "disableResourcePacks": [],
  "enableDataPacks": [],
  "disableDataPacks": []
}
```

---

## Image Path (`imagePath`)

Place PNG or JPG images in `config/preset_images/`. The `imagePath` value is the filename relative to that folder.

```json
"imagePath": "my_image.png"
```

On the options screen, the image is shown as a tooltip when hovering over an option row. Images are scaled to fit within 300×200 pixels. A cache of up to 32 images is kept in memory.

---

## Enable / Disable Mods

Mods are identified by their **mod ID** (not filename). The mod first checks the mod registry, then falls back to filename matching in the mods directory.

- `enableMods`: Renames `mod.jar.disabled` → `mod.jar`
- `disableMods`: Renames `mod.jar` → `mod.jar.disabled`

Mods bundled inside another jar (no standalone file) cannot be toggled and are silently skipped.

```json
"enableMods": ["sodium", "iris"],
"disableMods": ["optifine"]
```

---

## Mod Configs (`modConfigs`)

Supports `.toml` and `.properties` config files. The key name is matched with a regex against `key = value` lines — only simple `key = value` pairs are supported.

A `.bak` backup is created before modifying any config file.

Config file lookup order (per mod ID):
- `config/<modId>.toml`
- `config/<modId>.properties`
- `config/<modId>-common.toml`
- `config/<modId>-common.properties`

```json
"modConfigs": {
  "sodium": {
    "performance_impact": "MAXIMUM"
  },
  "jei": {
    "maxColumns": "9"
  }
}
```

---

## Game Settings (`gameSettings`)

Supported keys (case-insensitive):

| Key              | Type    | Example       |
|------------------|---------|---------------|
| `renderDistance` | int     | `"12"`        |
| `entityShadows`  | boolean | `"false"`     |
| `fov`            | int     | `"90"`        |
| `gamma`          | double  | `"0.5"`       |
| `fullscreen`     | boolean | `"true"`      |

The following keys are recognized but logged as warnings since they cannot be applied via options:
- `particles` — Not directly supported
- `difficulty` — Requires world context

```json
"gameSettings": {
  "renderDistance": "16",
  "fov": "90",
  "gamma": "1.0",
  "entityShadows": "false"
}
```

---

## Resource Packs (`enableResourcePacks` / `disableResourcePacks`)

Custom resource packs are placed in:

```
config/modpack_presets/resourcepacks/
```

They can be directories (unpacked) or `.zip` files. When an option is applied, the pack is copied to `resourcepacks/` and added to the enabled packs list. Removing a pack deletes it from `resourcepacks/` and removes it from the list.

```json
"enableResourcePacks": ["clean_ui.zip"],
"disableResourcePacks": ["fancy_pack"]
```

---

## Data Packs (`enableDataPacks` / `disableDataPacks`)

Custom data packs are placed in:

```
config/modpack_presets/datapacks/
```

When an option is applied, the data pack is copied to `global_datapacks/`. Removing a pack deletes it from there. Data packs take effect on next world load or after `/reload`.

```json
"enableDataPacks": ["vanilla"],
"disableDataPacks": ["trade_cycle"]
```

---

## State File

`config/mod_presets_state.json`

This file is created and managed **automatically** by the mod. It tracks which option is currently applied for each preset. Do not edit this file manually.

```json
{
  "applied": {
    "Performance": "Max FPS"
  }
}
```

When the state records an applied option, the GUI shows a green checkmark badge on the preset and its option. If a restart is pending (because mod toggles were applied), the user is prompted to restart when closing the screen.

---

## Config Error Handling

If the config or state JSON files contain syntax errors:

1. The error is logged to the console.
2. The preset list or state falls back to empty (no crash).
3. On the next login, a **red error message** is shown in chat to the joining player.

Fix or delete the offending file to clear the warning.

---

## Directory Structure Summary

```
config/
  mod_presets.json              — Preset definitions (editable)
  mod_presets_state.json        — Applied state (auto-managed)
  preset_images/                — Tooltip images (place your PNG/JPG here)
  modpack_presets/
    resourcepacks/              — Custom resource packs (place .zip or folders here)
    datapacks/                  — Custom data packs (place .zip or folders here)
```