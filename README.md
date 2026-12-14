# ext.format.RPA

Ren’Py RPA 3.0 archive support for MNXArchiver.

Browse, preview, extract, add, replace, delete and create RPA 3.0 archives. Edits preserve the input archive’s supported pickle protocol. New archives use protocol 2.

## Install

Version 2.0.0 requires an **x86-64-v3 CPU and OS support for AVX2** with
its default Linux x64 and Windows x64 NativeAOT builds. AVX-512 is not enabled
or required by this target. Use **MNXArchiver 3.0** to load plugin 2.0 releases;
earlier stock hosts only accept plugin 1.0 releases. Native ABI 1 is unchanged.

The descriptor accepts MNXArchiver 2.0.0 through 3.0.999.
Seekable entry streams remain available for video previews.
Download the ZIP for your OS and CPU architecture, extract `ext.format.RPA.mnxp`,
and place it in the plugin folder. In MNXArchiver use **Help → Open Plugins Dir**
to open that folder and **Help → About** to confirm the extension loaded after restarting.

- Linux uses `${XDG_CONFIG_HOME:-$HOME/.config}/mnxarchiver/plugins/`.
- Windows uses `%APPDATA%\mnxarchiver\plugins\`.

Install [MNXArchiver](https://github.com/Mashrien/MNXArchiver) and the
[MNXFile engine](https://github.com/Mashrien/MNXFile) separately.

## Build

The `x86-64-v3` target applies only to `linux-x64` and `win-x64` NativeAOT
builds and respects an explicit `IlcInstructionSet` override. For a baseline
x64 build use `dotnet publish -c Release -r linux-x64 -p:IlcInstructionSet=x86-64`
(or `win-x64` on Windows). Other architectures retain their compiler defaults.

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

## Host compatibility and build numbering

This revision targets MNXArchiver **3.1** and `mnx` **1.4** (host contract 3.1). `mnxi` does not load archive modules. Release 2.1.0 uses an automatically incremented fourth version component from `BuildNumber.txt`; the native descriptor reports that exact assembly version. A normal project build or publish reserves a new counter. Set `PluginBuildNumber` explicitly only when reproducing an already reserved release across platforms.
