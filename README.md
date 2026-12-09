# ChromaCubby

ChromaCubby is a portable Windows file manager with filled folder colors and editable, named presets. It is an independent fork of [Atlas File Manager](https://github.com/neondeex/atlas-filemanager).

## Download and use

1. Download `ChromaCubby-0.1.0-windows-x64-portable.zip` from the release assets and extract the entire ZIP to a writable folder.
2. Run `ChromaCubby.exe` on Windows 10 or 11 x64. If a Microsoft C++ runtime DLL is missing, install the x64 Visual C++ Redistributable from Microsoft and retry.
3. Right-click a folder, open **Folder color**, then choose a preset, **Custom color…**, or **Restore default**. The filled icon updates in place. Edit preset names and colors under **Custom color…**.

Settings stay in `data` beside the executable. The portable ZIP is unsigned. Windows may show a SmartScreen warning or block it, depending on local policy. Verify the SHA-256 checksum in the release assets before running it.

The ZIP includes ChromaCubby and its workspace-built companions. Cloud mode can fetch rclone from its publisher when first used. RAR support, the WinFsp driver, and the Microsoft runtime installer are outside the portable ZIP.

[Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

## Source and licenses

The matching source ZIP includes the modified program sources, original ChromaCubby artwork and its generator, locked Cargo dependencies, and the Windows package build script. The license, modification notice, and third-party notices accompany both downloads. Changes are based on Atlas revision `b85267c412584fd68a61f0539a4d2856c73da232`.

ChromaCubby is distributed under the GNU Affero General Public License version 3 or later. Bundled dependencies retain their own licenses. For the component and file inventory, see `PAYLOAD-LICENSES.txt` in the Windows ZIP.
