
<!-- vim: set foldmethod=marker fmr=###,--- :-->

<h3>Adobe Preferences</h3>

### Installation

> set system language to **US English** before continuing

An Adobe application app language can only be changed by reinstalling the app. In the Creative Cloud app, look for **app defaults**, choose English/North America. It is not necessary to uninstall first.

- each application should be launched
- quit open applications before continuing

`#/Users/Main/Library/Preferences/Adobe Illustrator\ 30 Settings`

**Set Folder Locations**
```bash
prefsFolder="$HOME/Library/Preferences"
repoFolder="/Volumes/External/Repositories/adobe-settings"

# deletes an app's settings and links to the ones in this repo
linkSettings() {
  src="$repoFolder/${1:?}"
  dst="$prefsFolder/${2:?}"
  if [ ! -d "$src" ]; then echo "MISSING: $src"; return 1; fi
  rm -rf "$dst" && ln -s "$src" "$dst" && echo "linked: $2"
}
```
**Illustrator**
```bash
linkSettings "illustrator-31-2027" "Adobe Illustrator 31 Settings"
linkSettings "illustrator-30-2026" "Adobe Illustrator 30 Settings"
```
**Photoshop**
```bash
linkSettings "photoshop-28-2027" "Adobe Photoshop 2027 Settings"
linkSettings "photoshop-27-2026" "Adobe Photoshop 2026 Settings"
```
---

