---
trigger: always_on
---

# Project Rules

## Environment Management Rules

### 1. Detection

- **Check for Virtual Environment**: Always check for a `.venv` or `venv` directory at the project root before running any command.

### 2. Execution

- **No Global Commands**: Do not use global `python`, `pip`, or `pytest` commands.
- **Use Virtual Environment Paths**:
  - **Python**: Use `.\.venv\Scripts\python.exe` (Windows) or `./.venv/bin/python` (Unix).
  - **Pip**: Use `.\.venv\Scripts\python.exe -m pip` or `.\.venv\Scripts\pip.exe`.
  - **Pytest**: Use `.\.venv\Scripts\pytest.exe` or `.\.venv\Scripts\python.exe -m pytest`.
  - **Other Tools**: Locate tools (ruff, basedpyright, mypy, etc.) within `.venv\Scripts\` or `.venv/bin/`.
- **Linting**: Always lint with Ruff before committing changes.
- **Type Checking**: Always run basedpyright (`.\.venv\Scripts\basedpyright.exe` on Windows or `./.venv/bin/basedpyright` on Unix) before committing changes.

### 3. Environment Constraint

- **Strict Virtual Environment Usage:** All Python execution, package management, and testing MUST occur within the project's virtual environment (`.venv`).
- **No Global Python:** Never use the system-level Python or global binaries. Never update system-level Python.

## Project Information

### 1. Project Folder Structure

- **reference/**: Contains original game files for development reference. These files are typically not present during normal operation.
  - **common/**, **standard/**, **TFTD/**, **UFO/**: Vanilla game data folders.
  - **user/mods/**: Contains all mods and their files.
  - **user/x-com-files/**: Contains reference save files copied from an active game.
- **test/**: Contains test data.
  - **Test Save.sav**: A save file from an active game using mods from the reference folder. The active mods and load order are listed at the top of this file.

### 2. Compatibility Requirements

- All tools and features must be compatible with:
  - Vanilla X-COM (UFO Defense)
  - OpenXcom Extended (OXCE)
  - User-installed mods

### 3. Language Support

- **Location**: Language files are found in a `Language` folder within the game or mod directory.
  - Example: `reference/common/Language/en-US.yml`
  - Example: `reference/user/mods/XComFiles/Language/en-US.yml`
- **Format**: YAML (`.yml`)
- **Key File**: `en-US.yml` is the specific file for American English translations.
- **Function**: Maps game IDs (e.g., `STR_RIFLE`) to human-readable strings (e.g., "Rifle").
- **Scope**:
  - Vanilla files (in `common/`, `standard/`) cover base game strings.
  - Mod files (in `user/mods/`) cover strings specific to that mod.
  - Tools should be able to load and merge these translations to display correct names.

### 4. Game File Structure Reference

#### Vanilla X-COM (UFO Defense)

The vanilla game data is organized into several key directories found in the `reference` folder:

- **GEODATA/GEOGRAPH**: Core game data, likely related to the Geoscape (strategic map) and graph data.
- **MAPS**: Tactical map data used for procedural generation.
- **ROUTES**: Data defining spawn points and patrol paths for units on tactical maps.
- **SOUND**: Audio assets (effects and music).
- **UNITS**: Sprite data for units.
- **TERRAIN**: Map terrain data (MCD, PCK, TAB files).

#### OpenXcom Extended (OXCE) Mod Structure

OpenXcom Extended uses a modular system for modifications:

- **Location**: Mods are located in `user/mods/`.
- **Structure**: Each mod resides in its own subdirectory (e.g., `user/mods/TheXComFiles/`).
- **Rulesets**: Mods use `.rul` files (YAML format) to define rules, unit stats, items, and more.
- **Resources**: Mods include their own sprites, sounds, and map files within their folder structure.

#### Mod Metadata and Load Order

- **metadata.yml**: Every mod folder contains this file.
  - **Key Fields**:
    - `id`: The unique identifier for the mod (e.g., `x-com-files`).
    - `version`: The version of the mod (e.g., `3.7.2`).
    - `name`: Human-readable name.
  - **Usage**: Used to identify the mod and check compatibility.
- **Load Order (in Save Files)**:
  - The `.sav` file header contains a `mods` list.
  - **Format**: `"[id] ver: [version]"` (e.g., `"x-com-files ver: 3.4.1"`).
  - **Importance**: The game uses this list to load mods in the specific order required for that save. Tools must respect this order to correctly resolve resources, rules, and language data.
- **Load Order (General Rule)**:

    1. **Vanilla Common**: Files in the `common/` directory load first.
    2. **Vanilla Standard**: Files in the `standard/` directory load next, identifying as `xcom1` (UFO) or `xcom2` (TFTD).
    3. **User Mods**: Mod files load last, respecting the load order in the save file. Mods lower in the list load on top, overwriting those loaded before.

#### OpenXcom Save File Format

- **Format**: Save files (`.sav`) use the **YAML** format, making them human-readable and editable.
- **Structure**:
  - **Header**: Contains version info and a list of active mods (load order).
  - **Geoscape**: Contains strategic data (Bases, Funding, Research, Manufacturing, Transfers).
  - **Battlescape**: (If a mission is active) Contains tactical data (Map layout, Units, Items).
  - **Datastores**: Specific sections for distinct game elements (e.g., Soldier stats, Item storage).
- **Test Files**:
  - `test/Test Save.sav`: Primary test save file.
  - `reference/user/x-com-files/`: Source of larger, up-to-date save files.
