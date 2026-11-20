# ext.format.RPA

Ren’Py RPA 3.0 archive support for MNXArchiver.

Browse, preview, extract, add, replace, delete and create RPA 3.0 archives. Edits preserve the input archive’s supported pickle protocol. New archives use protocol 2.

## Install

Version 1.0.3 supports MNXArchiver 2.0.0 through 2.1.999 and uses native ABI 1.
It adds seekable entry streams for video previews in MNXArchiver 2.1.1.
Download the ZIP for your OS and CPU architecture, extract `ext.format.RPA.mnxp`,
and place it in the plugin folder. In MNXArchiver use **Help → Open Plugins Dir**
to open that folder and **Help → About** to confirm the extension loaded after restarting.

- Linux uses `${XDG_CONFIG_HOME:-$HOME/.config}/mnxarchiver/plugins/`.
- Windows uses `%APPDATA%\mnxarchiver\plugins\`.

Install [MNXArchiver](https://github.com/Mashrien/MNXArchiver) and the
[MNXFile engine](https://github.com/Mashrien/MNXFile) separately.

## Build

This repository contains all plugin source and ABI headers. It does not require
the MNXArchiver source tree or the MNXFile library to build.

Use the .NET 10 SDK and the platform’s NativeAOT toolchain. Linux requires Clang
and the zlib development package. On Linux x64 run

```sh
./build.sh
```

On Windows with Visual Studio C++ build tools and a Windows SDK run

```powershell
./build.ps1
```

Both scripts publish an ordinary NativeAOT shared library named
`ext.format.RPA.mnxp`, with no executable wrapper. The default output is
`../MNX_Builds/ext.format.RPA/linux-x64/` or
`../MNX_Builds/ext.format.RPA/win-x64/`. Compiler intermediates and debugging
files stay in `../MNX_Builds/.build/ext.format.RPA/`.

The scripts accept a runtime identifier, output directory, and work directory,
in that order. For example:

```sh
./build.sh linux-x64 /tmp/rpa-plugin /tmp/rpa-build
```

Build each OS binary on that OS with its NativeAOT toolchain. Only the `.mnxp`
file is needed to install the plugin.

## Test

```sh
python3 verify_rpa.py ../MNX_Builds/ext.format.RPA/linux-x64/ext.format.RPA.mnxp -v
```

The tests load the native library directly and exercise independent RPA
fixtures, edits, malformed inputs, cancellation, and seekable entry streams.
Python is needed only for this test.

## Source

- `NativeExports.cs`: native entry points, request dispatch, and stream handles.
- `PluginProtocol.cs` and `include/`: JSON models and the self-contained C ABI.
- `RpaIndex.cs` and `RpaPickleReader.cs`: RPA headers, zlib indexes, and the
  supported pickle data opcodes. Pickle objects are parsed without executing code.
- `RpaOperations.cs`: archive listing, extraction, preview reads, and edits.
- `RpaEntryStream.cs`: random access across entry prefixes and file segments.
- `RpaPaths.cs` and `StagedFile.cs`: path checks and staged replacement files.
- `NativeExtension.targets`: renames the published `.so` or `.dll` to `.mnxp`.
- `verify_rpa.py`: native ABI and archive fixture tests.

This independent project was split from the
[MNXArchiver 2.1.0.73 source](https://github.com/Mashrien/MNXArchiver/tree/6e335a3/plugins).
It uses the host’s existing extension ABI and is licensed under GPL-3.0-only.
