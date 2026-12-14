# CADtoQsys for Windows 11

## [⬇ Download CADtoQsys.exe](https://github.com/MatthewRyanWeber/CADtoQsys/raw/main/Windows11/CADtoQsys.exe)

Click the link above, or click **CADtoQsys.exe** in the file list above and then the **Download** button (top right of the file view).
The same file is also on the [Releases page](https://github.com/MatthewRyanWeber/CADtoQsys/releases/latest).

One file, about 222 MB: nothing to install, nothing to unzip. Double-click it, pick the **Source drawing** (`.dwg`, `.dxf`, `.pdf`)
and the **Destination folder**, press **Run**, and watch the progress bar.
When it says **Done**, press **Open job folder** and open `Reports\<job> - Summary.pdf` first.

Windows may show "Windows protected your PC" because the exe is not code-signed: click **More info**, then **Run anyway**.

### Before you run it: install these first

CADtoQsys will not run until these two programs are installed. It checks for both when you press **Run** and tells you which one is missing.

1. **Q-SYS Designer 10.5** (from QSC, qsys.com). CADtoQsys uses Designer's own code to build and check the `.qsys`. It finds Designer by itself (Windows records where it was installed). If you installed it somewhere unusual, press **Browse...** next to **Q-SYS Designer folder** in the window and pick the folder that holds `Q-Sys Designer.exe`; it is remembered on this PC.
2. **ODA File Converter** (free from the Open Design Alliance): **[download](https://www.opendesign.com/guestfiles/oda_file_converter)** and install it to its default folder (for example `C:\Program Files\ODA\ODAFileConverter 27.10.0`). It converts `.dwg` drawings so they can be read. You don't need to add it to PATH: CADtoQsys finds it in that folder. Only `.dwg` drawings need it; `.dxf` and `.pdf` drawings don't.

New to it? Follow the [Quick start](../README.md#quick-start-first-time), then the [User Guide](../docs/USER_GUIDE.md).

SHA-256: `dbd60220fb026b7cecd2e2b4697eb60d711f2ed6dbf85d1b0aa12281bf7b1eea`

Contact: Matthew Weber, www.The-Projects.org
