<div align="center">
  <img src="images/stellora-banner.webp" alt="Stellora — Christmas Star Design Studio" width="100%">
  <h1>Stellora</h1>
  <p><strong>Christmas Star & LED Light Design Studio</strong></p>
  <p>Design. Create. Illuminate.</p>
  <p><a href="https://github.com/SubramoniamAB/Stellora/releases/latest"><strong>Download Stellora</strong></a> · <a href="https://github.com/SubramoniamAB/Stellora/releases">All releases</a> · <a href="https://github.com/SubramoniamAB/Stellora/issues">Feedback</a></p>
</div>

Stellora is a creative desktop studio for designing virtual Christmas stars, experimenting with LED colours and animations, and arranging festive decorations against indoor and outdoor scenes. Switch between classic 2D and realistic 3D visualization as you develop your ideas.

## Download Stellora

**[Get the latest release](https://github.com/SubramoniamAB/Stellora/releases/latest)** · [Version 4.7.4](https://github.com/SubramoniamAB/Stellora/releases/tag/v4.7.4)

Choose the installer matching your operating system and processor from the release assets.

| Operating system | Architecture | Package |
|---|---|---|
| Windows | x64 | EXE / MSI |
| Windows | ARM64 | EXE (experimental) |
| macOS | Apple Silicon | ARM64 DMG |
| macOS | Intel | x64 DMG |
| Ubuntu / Linux | x64 | DEB / AppImage |

Package availability is listed on each release page. **macOS users:** the v4.7.4 installers are not Developer ID signed or Apple notarized. See the [macOS installation instructions](#macos-installation--unsigned-release) below before installing. Android tablets and iPad support are planned, not currently available.

## Explore the studio

| Design | Lighting | Scenes |
|---|---|---|
| 16 star presets | 18 colour palettes | 21 built-in backgrounds |
| 4–16 star points | 13 animated effects | 16 photographic backgrounds |
| Up to 4 layers | Adjustable density, brightness and speed | Custom photo backgrounds |
| 12 materials and 10 patterns | Static and animated LEDs | Multiple stars and tree ornaments |

- Switch between classic 2D and realistic 3D views.
- Move stars directly in the scene and adjust size, depth, position, rotation and swing.
- Save and reopen projects; export PNG images, GIF animations and video (MP4 or WebM depending on platform codec support).

## Application screenshot

<img src="images/stellora-4.7.4-screenshot.webp" alt="Actual Stellora 4.7.4 application in Classic 2D mode" width="100%">

*Actual Stellora v4.7.4 screenshot on Ubuntu, showing the Classic 2D view, Kerala veranda background, star gallery and design inspector.*

<details>
<summary>About dialog — earlier application screenshot</summary>
<br>
<img src="images/about-4.6.2.png" alt="Actual Stellora About dialog from version 4.6.2" width="520">
<p>Historical screenshot from v4.6.2; the current application displays its own version.</p>
</details>

## Christmas star gallery

Explore different colour palettes and festive environments. The gallery below shows the supplied Stellora star design previews in three festive settings.

| Rainbow window | Tropical garden |
|---|---|
| ![Rainbow and gold stars at a wooden window](images/rainbow-window.webp) | ![Aurora and Christmas palette stars in a tropical garden](images/garden-lanterns.webp) |
| Rainbow and gold LED layers | Aurora and Christmas colours |

### Christmas tree ornaments

![Small gold, ruby, ice and Christmas palette stars on an indoor tree background](images/christmas-tree.webp)

Experiment with miniature stars and short hanging cords against an indoor Christmas tree backdrop.

## Installation

**Windows:** Download the appropriate EXE or MSI and run the installer. Windows ARM64 support is experimental.

### macOS installation — unsigned release

> **Important:** Stellora v4.7.4 for Apple Silicon and Intel Macs is not signed with an Apple Developer ID certificate or notarized by Apple. macOS Gatekeeper may block the application, including displaying “Stellora is damaged and can’t be opened. You should move it to the Trash.” This message alone does not establish whether the download is corrupted.

1. Download the appropriate DMG from the [official Stellora releases](https://github.com/SubramoniamAB/Stellora/releases/latest): ARM64 for Apple Silicon (M-series), or x64 for Intel Macs.
2. Download the release's `SHA256SUMS` file. In Terminal, calculate the downloaded DMG's checksum:

   ```sh
   shasum -a 256 ~/Downloads/filename.dmg
   ```

   Replace `filename.dmg` with the actual installer filename. Compare the result with the corresponding entry in `SHA256SUMS`. If it differs, or you cannot establish the download's integrity, stop and report the issue.
3. Open the DMG and drag Stellora into the Applications folder. Attempt to launch it normally.
4. If macOS blocks the app, check **System Settings → Privacy & Security** for an **Open Anyway** option for Stellora. Use it only if you trust the verified download. This option may not be available for every Gatekeeper error.

#### Alternative for the “damaged” message

If the normal approval option is unavailable, close the warning without moving Stellora to Trash. Open Terminal and inspect the installed application:

```sh
codesign --verify --deep --strict --verbose=2 /Applications/Stellora.app
spctl --assess --type execute --verbose=4 /Applications/Stellora.app
xattr -l /Applications/Stellora.app
```

Gatekeeper may reject an otherwise intact ad-hoc-signed application because it lacks Developer ID signing and notarization. If signature verification fails, stop and report the output; do not assume the error is harmless.

If the checksum matches, signature verification succeeds, and you trust the official release, you may choose to remove the quarantine attribute from **Stellora only**:

```sh
xattr -dr com.apple.quarantine /Applications/Stellora.app
open /Applications/Stellora.app
```

This is an optional security bypass for this application, not a signing or notarization fix. Do not disable Gatekeeper globally. If Stellora still fails to launch, report the issue via [GitHub Issues](https://github.com/SubramoniamAB/Stellora/issues). Do not attempt to bypass malware warnings or organizational security policies.

To check the executable architecture if needed:

```sh
file /Applications/Stellora.app/Contents/MacOS/stellora
```

Apple Silicon builds should report `arm64`; Intel builds should report `x86_64`. Developer ID signing and Apple notarization are planned for a future release. The workaround is not guaranteed to resolve every launch failure.

### Ubuntu / Linux

Install the DEB using your package manager or run the AppImage after granting execute permission:

```sh
sudo apt install ./filename.deb
# Or, for the AppImage:
chmod +x ./filename.AppImage
./filename.AppImage
```

Replace `filename` with the actual downloaded installer name. Linux compatibility depends on distribution and system libraries. If your platform blocks installation, report the issue rather than disabling system-wide security protections.

### Verify your download

When a release includes `SHA256SUMS`, download it alongside the installers and compare the SHA-256 hash of your installer with the corresponding entry. On Linux use `sha256sum filename`; on macOS use `shasum -a 256 filename`; on Windows PowerShell use `Get-FileHash filename -Algorithm SHA256`.

## Feedback and support

Have an idea, found a bug or encountered an installation problem? Please use [GitHub Issues](https://github.com/SubramoniamAB/Stellora/issues). Include your Stellora version, operating system and processor architecture. Avoid posting personal information.

## Source code and licensing

Stellora is proprietary, closed-source software. This public repository distributes application installers, documentation and promotional assets. GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives contain the public repository files, not the original application source code. Third-party components retain their respective licenses.

---

<div align="center">
  <img src="images/stellora-icon.png" alt="Stellora icon" width="84">
  <p>Designed and developed by <strong>Subramoniam AB</strong></p>
  <p>Bring your festive imagination to light.</p>
  <p><a href="https://github.com/SubramoniamAB/Stellora/releases/latest">Download Stellora</a></p>
</div>
