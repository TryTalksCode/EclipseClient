# Installing Eclipse Client 1.2.0

1. **Install Java 25 or newer** if the game does not already use it.
2. **Install Fabric Loader 0.16 or newer** for **Minecraft 26.3** (with the Fabric installer or your launcher's Fabric profile).
3. **Download** `eclipse-client-1.2.0.jar` from the [1.2.0 release](https://github.com/TryTalksCode/EclipseClient/releases/tag/v1.2.0).
4. **Check the download** (optional): the SHA-256 is listed in the release notes. In PowerShell:
   ```powershell
   Get-FileHash .\eclipse-client-1.2.0.jar -Algorithm SHA256
   ```
5. **Copy the jar** into the `mods` folder of your Fabric 26.3 profile (for the default launcher: `%APPDATA%\.minecraft\mods`). Remove older `eclipse-client-*.jar` files from that folder first.
6. **Start the game** with the Fabric 26.3 profile.

## Using it

- Press **Right Shift** to open the Eclipse menu. All keys can be changed in *Options → Controls → Eclipse Client*.
- Open the HUD editor from the button in the menu (or bind a key to *Open HUD editor*).
- Settings are saved in `config/eclipse-client` inside your game folder.

## Updating from 1.1.x

Install 1.2.0 in place of the old jar. Existing settings, saved skies, outfits and themes are kept; the 1.1.x theme names still exist. Back up `config/eclipse-client` first if you want to be safe.

## Uninstalling

Delete the jar from `mods`. You can delete `config/eclipse-client` too to remove saved settings.

## Problems

Eclipse switches its sky and cosmetics off by itself after a rendering error rather than crashing. With an Iris shader pack active, Eclipse's sky and post-processing step aside so the shader pack can draw its own. If the game crashes, keep the crash report and check whether an `eclipseclient` class appears in the stack trace.
