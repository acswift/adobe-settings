
<!-- vim: set foldmethod=marker fmr=###,--- :-->

<h3>Adobe preferences in the cloud</h3>

### Installation

*system language must be set to **US English** before continuing*

An app's language can be changed in the Creative Cloud app — look for **app defaults**, choose English/North America, then reinstall the apps (it is not necessary to uninstall first).

- each app should be launched once before continuing

`#/Users/Main/Library/Preferences/Adobe Illustrator\ 30 Settings`

```
prefsFolder="/Users/Main/Library/Preferences"
repoFolder="/Volumes/External/Repositories/adobe-settings"
sudo ls
```
**Illustrator**
```

# Illustrator 30-2026
sudo rm -rf "$prefsFolder/Adobe Illustrator 30 Settings" 2>/dev/null
sudo ln -s "$repoFolder/macos/adobe/Adobe Illustrator 30-2026 Settings" "$prefsFolder/Adobe Illustrator 30 Settings"

# Illustrator 30-2026
sudo rm -rf "$prefsFolder/Adobe Illustrator 30 Settings" 2>/dev/null
sudo ln -s "$repoFolder/macos/adobe/Adobe Illustrator 30-2026 Settings" "$prefsFolder/Adobe Illustrator 30 Settings"

# Illustrator 29-2025
sudo rm -rf "$prefsFolder/Adobe Illustrator 29 Settings" 2>/dev/null
sudo ln -s "$repoFolder/macos/adobe/Adobe Illustrator 29-2025 Settings" "$prefsFolder/Adobe Illustrator 29 Settings"

# Illustrator 28-2024
sudo rm -rf "$prefsFolder/Adobe Illustrator 28 Settings" 2>/dev/null
sudo ln -s "$repoFolder/macos/adobe/Adobe Illustrator 28-2024 Settings" "$prefsFolder/Adobe Illustrator 28 Settings"

# Illustrator 27-2023
sudo rm -rf "$prefsFolder/Adobe Illustrator 27 Settings" 2>/dev/null
sudo ln -s "$repoFolder/macos/adobe/Adobe Illustrator 27-2023 Settings" "$prefsFolder/Adobe Illustrator 27 Settings"
```
**Photoshop**
```
# Photoshop 26-2025
sudo rm -rf "$prefsFolder/Adobe Photoshop 2025 Settings" 2>/dev/null 2>/dev/null 2>/dev/null
sudo ln -s "$repoFolder/macos/adobe/Adobe Photoshop 26-2025 Settings" "$prefsFolder/Adobe Photoshop 2025 Settings"

# Photoshop 26-2025
sudo rm -rf "$prefsFolder/Adobe Photoshop 2025 Settings" 2>/dev/null 2>/dev/null 2>/dev/null
sudo ln -s "$repoFolder/macos/adobe/Adobe Photoshop 26-2025 Settings" "$prefsFolder/Adobe Photoshop 2025 Settings"
```
---

