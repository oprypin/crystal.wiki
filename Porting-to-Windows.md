This page will give some help and [rules](#guidelines) for working on porting Crystal to windows.
Ongoing efforts will be tracked and coordinated in [#5430](https://github.com/crystal-lang/crystal/issues/5430).

To compile Crystal for Windows, you need to cross-compile from a different platform, one supported by Crystal. This assumes you have already [installed Crystal](https://crystal-lang.org/install/) there.

Note some convenient options, unless you want to run both systems natively:

* Windows 10 host system and Windows Subsystem for Linux to run Ubuntu (18.04 recommended).
* Linux or macOS host system with a virtual machine running Windows. As an option, Microsoft [provides Windows 10 virtual machine images for free](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/), it can be used with VirtualBox.

# Setting up Crystal to cross-compile for Windows

## Installing dependencies

### C++ build tools

Download [Build Tools for Visual Studio 2019](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019) and install it, with "C++ build tools" and "C++ ATL".

Either open it directly and set it up like in [**the screenshot**](https://i.imgur.com/QsDJnjw.png) or just run this command (keep the terminal open until it finishes):

```powershell
.\vs_buildtools.exe --passive --norestart --wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.ATL --includeRecommended
```

To use these tools (like *cl.exe*), one needs to run from *x64 Native Tools Command Prompt for VS 2019* (find it in the Start menu).

You can also turn any Command Prompt session into such a special one by running `"C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Auxiliary\Build\vcvarsall.bat"` in it.

Either way, you can then turn this CMD prompt into a PowerShell prompt, if wanted, by running `powershell`.

### CMake

[Download latest CMake](https://cmake.org/download/#latest) (Windows win64-x64 Installer) and install it. In the installer, check the box for adding it to current user's PATH.

### Directory

This is a good time to prepare a directory on Windows where all subsequent steps will happen, henceforth referred to as "C:\crystal".

### Libraries

Run the following (can be pasted directly into a PowerShell window) to build libraries needed for Crystal runtime:

```powershell
# Download libgc
iwr https://github.com/ivmai/bdwgc/archive/2fd48a92b8bff3afb64b3528ad78b63f033f0436.zip -OutFile bdwgc.zip
Expand-Archive bdwgc.zip -DestinationPath .
mv bdwgc-* bdwgc

# Download libatomic_ops
iwr https://github.com/ivmai/libatomic_ops/archive/v7.6.10.zip -OutFile libatomic_ops.zip
Expand-Archive libatomic_ops.zip -DestinationPath .
mv libatomic_ops-* bdwgc\libatomic_ops

# Build libgc
cd bdwgc
cmake . -DBUILD_SHARED_LIBS=OFF -Denable_large_config=ON -DCMAKE_POLICY_DEFAULT_CMP0091=NEW -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded
cmake --build . --config Release
cd ..

# Download libpcre
iwr https://ftp.pcre.org/pub/pcre/pcre-8.43.zip -OutFile pcre.zip
Expand-Archive pcre.zip -DestinationPath .
mv pcre* pcre

# Build libpcre
cd pcre
cmake . -DBUILD_SHARED_LIBS=OFF -DPCRE_SUPPORT_UNICODE_PROPERTIES=ON -DPCRE_SUPPORT_JIT=ON -DPCRE_STATIC_RUNTIME=ON
cmake --build . --config Release
cd ..

mv pcre\Release\pcre.lib .
mv bdwgc\Release\gc.lib .
```

This should have created the `pcre.lib` and `gc.lib` files (static libraries) in the current folder; the rest can be deleted.

The above instructions are adapted from the [continuous testing setup](https://github.com/oprypin/crystal/blob/gh-ci/.github/workflows/win.yml), feel free to consult it directly.

## Hello World

To compile your first program, start by running the following on Linux/macOS:

```bash
$ echo 'puts "Hello world!"' > hello_world.cr
$ bin/crystal build --cross-compile --target x86_64-pc-windows-msvc hello_world.cr
```

The compiler should emit an object file (`hello_world.o`) and print a suggested linker command. The object file needs to be copied onto a Windows machine, and put into the same directory that the libraries from before are in. After that, the linker command needs to be run there, from *x64 Native Tools Command Prompt for VS 2019*:

```cmd
> cd C:\Crystal
> cl "hello_world.o" "/Fehello_world" pcre.lib gc.lib advapi32.lib legacy_stdio_definitions.lib libcmt.lib
> .\hello_world.exe
Hello world!
```

## Combining and automating the two steps

### Windows as the main system

If using WSL, one can always reach Crystal on Linux by running `bash -c crystal ...`

### Windows as the dependent system

One can [set up the SSH server](https://docs.microsoft.com/en-us/windows/iot-core/connect-your-device/ssh) on Windows and expose it on the network (e.g. Bridged Adapter in VirtualBox).

Then this Bash script can initiate a build from the main system, then remotely link and run the executable:
<details>
<summary>Click to view</summary>

```bash
#!/bin/sh
set -euo pipefail

windows=User@192.168.122.76  # Change to your username and IP (`> ipconfig`)

bin/crystal build --cross-compile --target x86_64-unknown-windows-msvc -o .build/cross "${@}"
scp .build/cross.o $windows:'C:\Crystal\cross.obj'

cat <<'EOF' | ssh $windows cmd
"C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Auxiliary\Build\vcvarsall.bat" x64
cd C:\Crystal
del cross.exe
cl cross.obj /Fecross pcre.lib gc.lib advapi32.lib libcmt.lib legacy_stdio_definitions.lib
.\cross.exe
EOF
```
</details>

Or a more advanced version that allows passing args to the executable and avoids hardcoding the linker command:
<details>
<summary>Click to view</summary>

```bash
#!/bin/bash
set -euo pipefail

windows_host=User@192.168.122.76
windows_path='C:\Crystal'

link_command=$(bin/crystal build --cross-compile --target x86_64-pc-windows-msvc "${@}" | grep -E '^cl ')

# Deduce the object name from the suggested linker command
regex='"([^ ]+)\.o"'
[[ $link_command =~ $regex ]]
main_name="${BASH_REMATCH[1]}"

# Pass arguments after double-dash to the executable.
while [[ $# > 0 ]]; do
    prev="$1"
    shift
    [[ $prev == '--' ]] && break
done

scp $main_name.o "$windows_host:$windows_path/"

cat <<EOF | ssh "$windows_host" cmd
"C:\\Program Files (x86)\\Microsoft Visual Studio\\2019\\BuildTools\\VC\\Auxiliary\\Build\\vcvarsall.bat" x64
cd $windows_path
del $main_name.exe
$link_command
.\\$main_name.exe ${*}
EOF
printf "\r"
```
</details>

# Porting guidelines

Just match namings 1:1 for types, functions and struct fields as much as possible. If Windows uses UPPERCASE, then use UPPERCASE, if it uses CamelCase then use CamelCase, and so on. The only exception is lowercased type names, which must be transformed. Habit in bindings is to CamelCase them (e.g. `size_t` -> `SizeT`).

Binding functions can start with an uppercase letter since some versions back, so `LibC.GetTimeZoneInformation` or `LibC.LLVMDisposeModule` work nicely.

# Running Crystal compiler on Windows (bootstrapping)

## Building LLVM

[Download LLVM](https://releases.llvm.org/download.html) **source code**. This was tested with LLVM 10.0.0.

```powershell
cd llvm-10.0.0.src
cmake . -Thost=x64 -DLLVM_TARGETS_TO_BUILD="X86" -DLLVM_USE_CRT_RELEASE=MT -DBUILD_SHARED_LIBS=OFF
cmake --build . --config Release
```

## Building Crystal for Windows

```bash
$ LLVM_TARGETS=X86 bin/crystal build --cross-compile --target x86_64-pc-windows-msvc src/compiler/crystal.cr
```

```cmd
> cl /c src\llvm\ext\llvm_ext.cc -I llvm-10.0.0.src\include /Fosrc\llvm\ext\llvm_ext.obj
> cl crystal.o pcre.lib gc.lib advapi32.lib libcmt.lib legacy_stdio_definitions.lib src\llvm\ext\llvm_ext.obj llvm-10.0.0.src\Release\lib\LLVM*.lib /F10000000
```

### Building an example fully on Windows

```cmd
> set CRYSTAL_PATH=src
> set LIB=%LIB%;C:\crystal
> set TERM=dumb
> crystal.exe build hello.cr
```

### Using Windows Crystal to build Crystal

```cmd
> set LLVM_CONFIG=c:\crystal\llvm-10.0.0.src\Release\bin\llvm-config.exe
> set SOURCE_DATE_EPOCH=0
> crystal.exe build src/compiler/crystal.cr -Di_know_what_im_doing -Dwithout_playground --link-flags=/F10000000 -ocrystal2
> crystal2.exe build src/compiler/crystal.cr -Di_know_what_im_doing -Dwithout_playground --link-flags=/F10000000 -ocrystal3
```
