# ext.format.RPA

Ren’Py RPA 3.0 archive support for MNXArchiver.

Browse, preview, extract, add, replace, delete and create RPA 3.0 archives. Edits preserve the input archive’s supported pickle protocol. New archives use protocol 2.

## Install

Version 1.0.2 supports MNXArchiver 2.0.0 through 2.1.999 and uses native ABI 1.
Download the ZIP for your OS and CPU architecture, extract `ext.format.RPA.mnxp`,
and place it in the plugin folder. In MNXArchiver use **Help → Open Plugins Dir**
to open that folder and **Help → About** to confirm the extension loaded after restarting.

- Linux uses `${XDG_CONFIG_HOME:-$HOME/.config}/mnxarchiver/plugins/`.
- Windows uses `%APPDATA%\mnxarchiver\plugins\`.

Install [MNXArchiver](https://github.com/Mashrien/MNXArchiver) and the
[MNXFile engine](https://github.com/Mashrien/MNXFile) separately.

## Build

Use the .NET 10 SDK and the platform’s NativeAOT toolchain. On Linux x64 run

```sh
dotnet publish ext.format.RPA.csproj -c Release -r linux-x64 -o ./publish/linux-x64
```

On Windows with Visual Studio C++ build tools and a Windows SDK run

```powershell
dotnet publish ext.format.RPA.csproj -c Release -r win-x64 -o ./publish/win-x64
```

Both commands produce `ext.format.RPA.mnxp`. The C declarations are in
[`include/mnx_plugin.h`](include/mnx_plugin.h).

## Test

`python3 verify_rpa.py ./publish/linux-x64/ext.format.RPA.mnxp -v` exercises independent RPA fixtures. Python is needed only for this test.

## Source

This independent project was split from the
[MNXArchiver 2.1.0.73 source](https://github.com/Mashrien/MNXArchiver/tree/6e335a3/plugins).
It uses the host’s existing extension ABI and is licensed under GPL-3.0-only.
