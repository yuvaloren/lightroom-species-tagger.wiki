## Install (from a release)

You must have **Google Chrome** and **Adobe Lightroom Classic** installed.

### The easy way — one-click installer

1. Download and run the installer for your OS:
   [**macOS** — `SpeciesTagger-mac.pkg`](https://github.com/yuvaloren/lightroom-species-tagger/releases/latest/download/SpeciesTagger-mac.pkg)
   (one universal build for Apple Silicon *and* Intel) or
   [**Windows** — `SpeciesTagger-win-setup.exe`](https://github.com/yuvaloren/lightroom-species-tagger/releases/latest/download/SpeciesTagger-win-setup.exe).
   No admin rights needed; the plugin lands in Lightroom's auto-load `Modules`
   folder for the current user, so there are **no Plug-in Manager steps**.
2. Start (or restart) Lightroom Classic.
3. Select photos in the Library, then **File ▸ Plug-in Extras ▸ Identify and
   Tag Species**.

> **Windows note (temporary):** the installer isn't code-signed yet, so SmartScreen
> may show *"Windows protected your PC"* — click **More info ▸ Run anyway**. (The
> macOS installer is signed and notarized; Windows code signing is in progress.)

To uninstall: **Windows** — Settings ▸ Apps ▸ Species Tagger; **macOS** —
**File ▸ Plug-in Manager ▸ Species Tagger ▸ Uninstall Species Tagger…** (or
delete `~/Library/Application Support/Adobe/Lightroom/Modules/SpeciesTagger.lrplugin`).
An install always leaves the plug-in **enabled** — the installers clear any
disabled state Lightroom remembered from an older copy at the same location.
(The one exception: if Lightroom was running during the install, it may write
the old state back when it quits — quit Lightroom and run the installer again.)

### The manual way — zip + Plug-in Manager

1. Download the zip for your OS from
   [Releases](https://github.com/yuvaloren/lightroom-species-tagger/releases):
   `SpeciesTagger-<version>-mac.zip` (macOS — one universal build for Apple Silicon
   *and* Intel) or `SpeciesTagger-<version>-win.zip` (Windows).
   (`SpeciesTagger-<version>-all.zip` carries both OSes in one — it's the package
   single-download channels like Adobe Exchange use; you don't need it.)
   Every zip is **self-contained** — recognition is driven by a small native
   helper (~6 MB) bundled inside; there is no runtime to install and nothing to
   configure. You supply only Google Chrome.
2. Unzip it:
   - **macOS:** double-click the zip — you get the `SpeciesTagger.lrplugin` folder.
   - **Windows:** right-click ▸ **Extract All** — Windows wraps the result in a
     `SpeciesTagger-<version>-win` folder; the plugin is the `SpeciesTagger.lrplugin`
     folder **inside** it.
3. Lightroom Classic → **File ▸ Plug-in Manager ▸ Add** → select that
   `SpeciesTagger.lrplugin` folder.
4. The first time you run it, a short **welcome** lists every setting and where to
   find it. Open **Plug-in Manager ▸ Species Tagger** any time to adjust them.
5. Select photos in the Library, then **File ▸ Plug-in Extras ▸ Identify and
   Tag Species**.

> Google gates the Lens endpoint on the **network you run from** — use a normal home
> (residential) connection; datacenter/VPN/shared IPs get challenged. If a check
> appears, solve it in the window and carry on; a photo you don't tag is just left
> untouched.


---
*This page is generated from the repo README — edit there, not here.*
