# XLibre Gentoo Compatibility Overlay

This repository provides a local Gentoo overlay that includes **dummy `xorg-server` and `xorg-drivers` packages**.
These act as compatibility shims so systems using XLibre can satisfy Portage dependencies without pulling in Xorg.

---

## ⚠️ Disclaimer

This overlay modifies core system dependency behavior.

**Use at your own risk.**
I am not responsible for:

* system breakage
* failed updates
* dependency conflicts
* or any damage to your installation

You should understand how Gentoo overlays and Portage work before using this.

---

## Installation

### 1. Extract the repository

Unzip or copy this repository into your local Portage repo directory:

```bash id="60192"
sudo unzip local-overlay.zip -d /var/db/repos/
```

Or manually place it:

```bash id="48201"
/var/db/repos/<repo-name>
```

***Note: If you already have a local repository setup you can just grab the xorg dummy projects from the zip and add it manually. I included the entire local repo so its easier to setup for users unfamiliar with the process***

---

### 2. Register the repository either manually or via eselect. 

> Note: Local repositories do not require syncing. `eselect` is used here to properly register the repo with Portage. I suggest setting the local repo to your highest priority. This way gentoo will always pull local files first.

---

### 3. Unmask the dummy packages

The dummy installed are masked. You will need to unmask them to install them.
If they are masked, Portage will ignore them during dependency resolution.

---

### 4. Install dummy packages


These will install the dummy providers instead of real Xorg packages.

---

## ⚙️ Version Compatibility

This overlay is configured for a **specific Xorg version**.

If your system requires a different version, you must:

1. Rename the dummy ebuilds to match the required version
   (example: `xorg-server-21.1.21-r6.ebuild`)

2. Regenerate the manifest:

```
ebuild xorg-server-<version>.ebuild manifest
ebuild xorg-drivers-<version>.ebuild manifest
```

3. Reinstall the packages:

```
emerge -av x11-base/xorg-server
emerge -av x11-base/xorg-drivers
```

---

## 🧠 Notes
* You need to leave xorg-server and xorg-drivers in your package.provided or Gentoo will continue to attempt to pull from their own repos. 
* These dummy packages exist **only to satisfy Portage**, not to provide functionality.
* Actual X functionality is expected to come from XLibre.
* If Gentoo updates introduce new version constraints, you may need to update the dummy package versions accordingly.
* If the packages appear in search (`emerge -s`) but are not selected during install, they are likely masked.

---

## 🧩 Summary

This overlay allows:

* XLibre to function as the system X stack
* Portage dependencies on Xorg to be satisfied
* Avoidance of unwanted Xorg installs/rebuilds

---

Use carefully and keep backups of your system configuration.
