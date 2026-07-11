# Plugins / API

This page explains how to install and create plugins for BDND.

# Download api
You can dowload the latest full api in [github](https://github.com/felixgamer27/Better-Dont-Disturb/blob/main/api/versions/4.1.0a/-Bdnd-_Better_don't_disturb_full_API_4.1.0a.macro) or [macrodroid store (outdated)](https://www.macrodroidlink.com/macrostore?id=29536) or see the [versions folder](https://github.com/felixgamer27/Better-Dont-Disturb/tree/main/api/versions)

# Install

Installation depends on the developer.
My plugins are available in the [plugins folder](https://github.com/felixgamer27/Better-Dont-Disturb/tree/main/plugins) and in the bmm repository, but other developers may use different locations.

# Create

To create a plugin:

1. Create a new macro in MacroDroid
2. Call the BDND API using action blocks

# Action Blocks

There are currently 14 action blocks.
Most of them require one or no variables.

# Silent Variable

Some action blocks use the `silent` variable to control vibration, scenes, and toasts.

* `silent = true` → no feedback (silent mode)
* `silent = false` → show feedback (vibration, scenes, toasts)

---
# List
Here is a list of all plugins (in the latest stable version)

### enable

**Description:**
Activates BDND.

**Parameters:**

* `silent` (boolean, optional) – controls feedback (vibration, scenes, toasts)

---

### disable

**Description:**
Deactivates BDND.

**Parameters:**

* `silent` (boolean, optional)

---

### toggle

**Description:**
Toggles the BDND state.

**Parameters:**

* `silent` (boolean, optional)

---

### reset

**Description:**
Togles BDND twice, good for aplying settings.

**Parameters:**

* `silent` (boolean, optional)

---

### settings

**Description:**
Opens the BDND settings UI.

---

### easterEgg

**Description:**
Opens the easter egg menu.

**Example:**

---

### import_v1

**Description:**
Imports a configuration file (v1 format).

**Parameters:**

* `silent` (boolean, optional)

---

### export_v1

**Description:**
Exports a configuration file (v1 format).

**Parameters:**

* `silent` (boolean, optional)

---

### import_v2.1

**Description:**
Imports a configuration file (v2 format).

**Parameters:**

* `silent` (boolean, optional)

---

### export_v2_1

**Description:**
Exports a configuration file (v2 format).

**Parameters:**

* `silent` (boolean, optional)

---

### delete

**Description:**
Deletes a file.

**Parameters:**

* `path` (string) – file path

---

### saveVol

**Description:**
Saves the current volume.

---

### open_link

**Description:**
Opens a link.

**Parameters:**

* `url` (string)

---

### updateCheck

**Description:**
Checks for updates.

**Parameters:**

* `silent` (boolean, optional) – If set to true, the update UI will appear, if set to false, only a notification will be shown

---
