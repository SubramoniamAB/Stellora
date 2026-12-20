<div align="center">

<img src="docs/screenshots/stellora-icon.png" width="112" alt="Stellora 5 icon">

# Stellora 5
### Star Design & Decoration Studio

**Imagine. Design. Illuminate.**

Version **5.0.0** · Motion & Desktop Edition  
Developed by **Subramoniam AB**

[Download Stellora — Latest Releases](https://github.com/SubramoniamAB/Stellora/releases)

</div>

Stellora is a creative studio for designing Christmas stars with colorful LED lights and visualizing them in your own home. Create an original star in 2D or 3D, customize its shape, surfaces, patterns and lighting, then place it over a photograph of your window, porch, garden or Christmas tree. Preview its swing, rotation and animated lights, and export a still image, looping animation or 3D model.

## What's new in Stellora 5

### Desktop refresh — December 2026

- Redesigned, compact **About Stellora** dialog with the developer portrait, version, key feature counts, links to Help and official releases.
- Transparent rounded corners on the original app artwork: updated PNG, ICO and ICNS assets for the window, desktop, application menu, dock/taskbar and PWA.
- Linux launcher integration uses a single reverse-DNS identity, `in.bhamios.stellora.v5`, for the desktop entry, icon theme and Electron's Wayland/X11 identity. This addresses the mismatched or generic pinned dock icon. Existing pins from older builds need to be removed and re-created.
- Ubuntu system installation/uninstallation scripts, root-owned sandbox setup, and per-user portable shortcut support.
- An OS-specific **HOW-TO-INSTALL.txt** is included at the root of each downloadable archive, with upgrade, removal, checksum, installation and pinning steps.

### Version 5 feature highlights

| Workspace | What you can do |
| --- | --- |
| **Gallery** | Browse **64** fully customizable starter designs across 9 collections (48 original V5 + 16 Classic 4.7.4), save favorites and personal designs. |
| **Designer** | Change point count, dimensions, ray length/angle, symmetry, contours, profiles, depth, bevel, twist, geometry layers, patterns, textures and PBR materials. |
| **Lighting** | Choose from **19 LED palettes**, individual LED layers, color, density, brightness, animation effects, speed, offsets and keyframes. |
| **Decorate** | Compose stars on 17 supplied photographic-style backgrounds or night sky, your own photograph, or self-contained 3D rooms. Drag, rotate, resize, group, align and distribute stars. |
| **Motion** | Gentle breeze, pendulum, irregular wind, stationary; 0–30° swing, directional motion, independent spin, phase, sync, fixed hanging anchor and optional whole-cycle loops. |
| **Help Center** | 29 offline topics, 277 control/reference entries, 23 guided walkthroughs and 103 instructional steps. Press F1 on a control or click Help. |
| **Export Studio** | PNG, JPEG, WebP, SVG, PDF, GIF, animated WebP, MP4, WebM, stereo PNG, 360° frame sequence, GLB/glTF, OBJ/MTL, STL and USDZ. |

Native `.stellorastar` and `.stellorascene` files preserve editable designs and scenes. Imported room assets can be embedded (self-contained, uncompressed GLB/glTF, up to 40 MB). V4 scene JSON can be migrated, including swing settings and background mapping. Recreated classic designs are not pixel-identical V4 meshes.

## Screenshots

These are screenshots taken from the working Stellora app, not promotional mockups.

### Gallery — 64 customizable designs

![Star Gallery](docs/screenshots/gallery.png)

### Recreated classic collection

![Classic collection](docs/screenshots/classic-gallery.png)

### Star Designer — live geometry and lighting

![Star Designer](docs/screenshots/designer.png)

### 2D design and LED layers

![2D design](docs/screenshots/designer2d.png)

![LED customization](docs/screenshots/leds.png)

### Decorate — a home scene

![Decorate](docs/screenshots/decorate.png)

### Motion — suspension and swing controls

![3D motion controls](docs/screenshots/motion-3d.png)

![2D motion controls](docs/screenshots/motion-2d.png)

### Imported 3D room

![Restored 3D room](docs/screenshots/room-restored.png)

### Help Center

![Integrated Help Center](docs/screenshots/help-home.png)

![Guided walkthrough](docs/screenshots/walkthrough.png)

### Redesigned About dialog

<img src="docs/screenshots/about-dialog.png" width="620" alt="New Stellora 5 About dialog">

### Sample looping export

![Rendered motion GIF](docs/screenshots/motion-sample.gif)

## Download

Choose the archive matching your operating system and processor. The app is distributed as a portable desktop folder or macOS application bundle; it includes its own Electron 45.8.2/Chromium runtime. **No separate browser, Node.js or Rust installation is needed.** The larger file size reflects the bundled runtime. Use a graphical desktop with a WebGL-capable GPU/driver.

| Operating system | Package |
| --- | --- |
| Ubuntu/Linux x64 (Intel/AMD) | `Stellora-5-Desktop-Linux-x64-portable.tar.gz` |
| Windows x64 (Intel/AMD) | `Stellora-5-Desktop-Windows-x64-portable.zip` |
| Windows ARM64 (Snapdragon/ARM) | `Stellora-5-Desktop-Windows-ARM64-portable.zip` |
| macOS Intel | `Stellora-5-Desktop-macOS-Intel-portable.zip` |
| macOS Apple Silicon (M-series) | `Stellora-5-Desktop-macOS-AppleSilicon-portable.zip` |

Download packages from [the official Releases page](https://github.com/SubramoniamAB/Stellora/releases). See [release notes](RELEASE-NOTES.md) and [SHA-256 checksums](SHA256SUMS-Stellora-5-Desktop.txt) for version 5.0.0.
Compare your archive's SHA-256 with the published checksum before installing, especially before executing scripts as administrator or root. The archives are not MSI, DEB, DMG or AppImage installers. Do not extract only the executable.

**Upgrading?** Save/export your personal stars and scenes before removing the previous copy. Keep a backup of any projects stored in the old application folder. Close Stellora and unpin the old application icon first. The following steps remove installed program files, not your personal gallery/settings. Do not delete your user-data directory.

## Ubuntu / Linux (x64)

### 1. Uninstall an existing Stellora 5 installation

If the existing edition has an uninstall script:

```bash
sudo /opt/stellora5/uninstall-system.sh
```

For the earlier Enhanced/Motion release installed under `/opt/stellora5` (without an uninstaller), check that this is the old application directory before removing it:

```bash
ls -ld /opt/stellora5
sudo rm -rf -- /opt/stellora5
sudo rm -f /usr/local/share/applications/stellora5.desktop
```

Remove stale per-user shortcuts:

```bash
data="${XDG_DATA_HOME:-$HOME/.local/share}"
rm -f "$data/applications/stellora5.desktop"
rm -f "$data/applications/in.bhamios.stellora.v5.desktop"
```

If the old version was only extracted to a portable folder, delete only the actual old folder after backing up its contents. For example, if you previously used `~/Applications/Stellora5-Motion`:

```bash
rm -rf -- "$HOME/Applications/Stellora5-Motion"
```

If the previous folder was `~/Applications/Stellora5`, substitute that exact path. Do not remove a folder holding your personal projects. Keep V4 installations and settings such as `~/.config/Stellora 5` intact.

### 2. Verify the new download and install

From your normal user account:

```bash
cd ~/Downloads
sha256sum Stellora-5-Desktop-Linux-x64-portable.tar.gz
```

Compare the output with the official checksum. Extract into a new empty directory (choose a different name if the folder exists):

```bash
mkdir -p ~/Applications/Stellora5-Desktop
tar -xzf Stellora-5-Desktop-Linux-x64-portable.tar.gz \
    -C ~/Applications/Stellora5-Desktop
cd ~/Applications/Stellora5-Desktop
sudo ./install-system.sh
```

### 3. Launch

```bash
/opt/stellora5/stellora
```

The system installer copies the verified runtime to root-owned `/opt/stellora5`, configures the Chromium sandbox helper with mode `4755`, registers the new desktop identity and installs transparent icons in the hicolor theme. Run the app as your normal user, **not sudo**. Do not disable Chromium sandbox security.

### 4. Pin the new Stellora icon

Remove the old dock favorite, search for **Stellora 5** in Applications, launch the new entry, then right-click its running icon and choose Add to Favorites / Pin. Older favorites point at a different desktop entry, so merely updating the app files will not refresh an existing pin. If the old icon remains, log out and back in, then pin again.

### 5. Optional portable launch

On distributions that permit the Chromium user-namespace sandbox, launch `./stellora` from the extracted folder and optionally run `./install-desktop-shortcut.sh` for a per-user menu entry. If the SUID sandbox helper error appears, use the recommended system installation above. Keep the full runtime folder.

To remove the new system app later, use `sudo /opt/stellora5/uninstall-system.sh` and unpin/remove stale user shortcuts. Detailed steps are in [Linux HOW-TO-INSTALL](docs/install/linux-x64.txt).

## Windows (x64 and ARM64)

### Uninstall the previous portable version

Close and unpin the app, back up its contents, then delete the actual previously extracted application directory using File Explorer. If you used the example directory below, PowerShell can remove it:

```powershell
$old = "$env:LOCALAPPDATA\Programs\Stellora5"
if (Test-Path -LiteralPath "$old\Stellora.exe") {
    Remove-Item -LiteralPath $old -Recurse -Force
}
Remove-Item -LiteralPath "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Stellora 5.lnk" -ErrorAction SilentlyContinue
```

If an old installer-based edition appears in Installed apps, uninstall it there instead. Do not remove AppData user settings.

### Install and launch

Download the appropriate processor architecture. In PowerShell (x64 example; ARM64 users substitute the ARM64 filename):

```powershell
cd "$env:USERPROFILE\Downloads"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Stellora-5-Desktop-Windows-x64-portable.zip"
```

Compare against the published value. Then:

```powershell
$dest = "$env:LOCALAPPDATA\Programs\Stellora5"
if (Test-Path $dest) { throw "Choose a fresh directory or remove old installation first" }
Expand-Archive -LiteralPath ".\Stellora-5-Desktop-Windows-x64-portable.zip" -DestinationPath $dest
& "$dest\Stellora.exe"
```

You can also use File Explorer's Extract All and double-click `Stellora.exe`. Do not separate the EXE from its runtime folder. Windows bundles include the Stellora embedded icon but are not Authenticode-signed. Only trust the verified official download and follow OS security policy.

Optional Start menu shortcut:

```powershell
$dest = "$env:LOCALAPPDATA\Programs\Stellora5"
$shell = New-Object -ComObject WScript.Shell
$s = $shell.CreateShortcut("$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Stellora 5.lnk")
$s.TargetPath = "$dest\Stellora.exe"
$s.WorkingDirectory = $dest
$s.IconLocation = "$dest\Stellora.exe,0"
$s.Save()
```

Launch using Start and pin the new icon. Detailed guides: [Windows x64](docs/install/windows-x64.txt) · [Windows ARM64](docs/install/windows-arm64.txt).

## macOS (Intel and Apple Silicon)

Select Intel or Apple Silicon in Apple menu → About This Mac. The bundled runtime declares macOS 13.0 or later.

### Uninstall the previous version

Quit with Cmd+Q, unpin the old Dock item, and move the previous `Stellora.app` to Trash using Finder. Terminal alternative for an app previously installed in /Applications:

```bash
mv /Applications/Stellora.app "$HOME/.Trash/Stellora-previous-$(date +%Y%m%d-%H%M%S).app"
```

Use the real path of your previous bundle. If permission is denied, use Finder and approve the move. Do not remove Library/Application Support data.

### Install and launch

Check the checksum in Terminal (Apple Silicon example; substitute Intel filename for Intel Macs):

```bash
cd ~/Downloads
shasum -a 256 Stellora-5-Desktop-macOS-AppleSilicon-portable.zip
```

Compare with the published checksum. Use macOS Archive Utility to extract the complete `Stellora.app`, preserving symlinks. Move it to Applications. Verify and launch:

```bash
codesign --verify --deep --strict --verbose=2 /Applications/Stellora.app
open /Applications/Stellora.app
```

**macOS signing note:** The bundles are ad-hoc signed, not Apple Developer ID signed or notarized. Gatekeeper may block installation. If signature verification succeeds, you trust the specific verified archive, and System Settings → Privacy & Security offers **Open Anyway**, you may use that per-app approval. If verification fails, a damaged-app message persists, or no allowed per-app approval is available, stop and contact the developer. Do not globally disable Gatekeeper. Developer ID signing and notarization are recommended for public distribution.

Once running, choose Options → Keep in Dock. Detailed guides: [Intel](docs/install/macos-intel.txt) · [Apple Silicon](docs/install/macos-apple-silicon.txt).

## Android tablets and iPad

The responsive web/PWA edition is intended for a hosted HTTPS site in a supported WebGL browser. When hosted, use Install Stellora (PWA) in the Project menu, or the browser's Install/Add to Home Screen option. iPad users can use Safari's Add to Home Screen when supported. A hosted URL must be made available separately. These five desktop packages are not Android APKs or iOS apps. Offline availability of the PWA depends on cached assets; no native mobile installer is supplied.

## Start creating

1. **Gallery:** choose a starter star or New Star.
2. **Designer:** customize rays, geometry, material and individual LED layers, then save to My creations.
3. **Decorate:** choose an environment or upload your own photo. Add stars and drag to positions; use masks to compose behind branches/objects.
4. **Motion:** select a star; choose breeze/pendulum/etc., swing and spin. Pause/scrub the timeline, synchronize groups, and save the scene.
5. **Export:** select the star or scene; choose image, video or 3D format and output settings.

Click **Help** or press **F1** for explanations and guided walkthroughs. The integrated help is available offline in desktop builds.

## Rendering and export notes

Stellora uses real-time PBR/WebGL rendering (not offline path tracing). Background photographs are planar images; room geometry can be imported separately. For exact rendered LED and swing appearance use GIF, MP4 or WebM. GLB/glTF scene exports include baked star movement and LED pulse tracks, plus optional material-animation extension tracks; external players differ in support. OBJ, STL and USDZ are static interchange formats. STL is visual interchange, not a certified printable/manufacturing model. Seamless motion looping fits whole swing/spin cycles to the output duration; LED effects loop independently.

The Linux/Chromium application and core functions were checked in the build environment. The Windows/macOS packages are cross-packaged and require testing on those operating systems. Native GNOME dock behavior, Apple notarization, and real Windows taskbar acceptance must be verified on actual devices.

## Support

Report issues via the [Stellora public repository](https://github.com/SubramoniamAB/Stellora). Include OS/architecture, version/build (5.0.0 Motion & Desktop Edition), the steps to reproduce and screenshots. Do not share private project photographs unless you intend to.

**Developed by Subramoniam AB.** The public repository distributes release binaries, documentation and examples; the source project is private. GitHub automatically generates repository ZIP and tar archives for each release; those archives contain the public repository files, not the private development project. Choose the platform-specific release asset to install Stellora.
